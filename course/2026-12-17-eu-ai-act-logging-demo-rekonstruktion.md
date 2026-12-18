# EU AI Act – Demo „Logging vorher / nachher" (Rekonstruktion)

> **Hinweis:** Das ist eine **Rekonstruktion**, nicht das Original. Im PDF des Vortrags
> „Logging, Monitoring und Auditing: Was der EU AI Act wirklich verlangt" (Marc Strohbach, x1F,
> IT-Tage 2026) sind die Demo-Folien 16/17 leer. Die Demo lief vermutlich live.
> Grundlage sind das Szenario von Folie 15, die Referenzarchitektur von Folie 32 und die
> Microsoft-Learn-Doku (Quellen unten). **Alle Beispielwerte sind fiktiv.** Die Antwort des
> Modells ist erfunden.

## Szenario (Folie 15)

- Fiktive Kreditprüfung per KI → **Hochrisiko-KI** (Anhang III Nr. 5 b: Kreditwürdigkeitsprüfung natürlicher Personen)
- Prompt an das Modell:
  > Antrag K-1003: 23 Jahre, Auszubildender, Nettoeinkommen 950 Euro, Dispo voll ausgeschöpft, Wunschkredit 8000 Euro über 60 Monate.
- **Leitfrage:** Lässt sich die Bewertung von Antrag K-1003 im Log nachvollziehen?

```
Vorher:   Anwendung ──────────────────────────────► Azure OpenAI / Foundry
                                                        │ Diagnoselogs
                                                        ▼
                                                  Log Analytics (AzureDiagnostics)

Nachher:  Anwendung ──► API Management (AI Gateway) ──► Azure OpenAI / Foundry
                              │ LLM-Logs (Prompt, Antwort, Modell, Tokens)
                              ▼
                        Log Analytics (ApiManagementGatewayLlmLog)
```

---

## Demo 1a: Logging vorher – nur klassische Diagnoselogs

**Setup:** Die Anwendung ruft das Modell direkt auf. An der Modell-Ressource ist eine Diagnoseeinstellung mit den Kategorien `Audit`, `RequestResponse` und `AllMetrics` gesetzt, Ziel ist ein Log Analytics Workspace. Cognitive Services schreibt dabei in die Sammeltabelle `AzureDiagnostics`.

**Abfrage:**

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.COGNITIVESERVICES"
| where Category == "RequestResponse"
| where TimeGenerated > ago(1d)
| project TimeGenerated, OperationName, DurationMs, ResultSignature, CallerIPAddress, properties_s
| order by TimeGenerated desc
```

**Ergebnis (illustrativ):**

| TimeGenerated | OperationName | DurationMs | ResultSignature | CallerIPAddress | properties_s |
|---|---|---|---|---|---|
| 2026-12-08 17:12:04 | *(Chat-Completion-Operation)* | 1840 | 200 | 10.1.2.\*\*\* | *(Metadaten: API, Deployment, Größen …)* |

**Und jetzt die Leitfrage:**

```kusto
AzureDiagnostics
| where TimeGenerated > ago(1d)
| search "K-1003"
```

→ **0 Treffer.** Man sieht, *dass* um 17:12 ein Request erfolgreich war (200, 1,8 s). Man sieht aber nicht, *welcher* Antrag bewertet wurde, *was* das Modell geantwortet hat und *warum*.

**Fazit vorher:** Das ist klassisches IT-Logging (Folie 14): Läuft der Service, wer hat wann welche API aufgerufen. Folie 32 sagt dazu: *„Ohne Gateway: nur Diagnoselogs der Modell-Ressource – ohne Prompt und Antwort."* Die Bewertung von K-1003 ist **nicht nachvollziehbar**. Das reicht nicht für Art. 12 (Input → Output, Modellversion).

---

## Demo 1b: Logging nachher – AI Gateway mit LLM-Logging

**Setup** (laut Microsoft-Learn-Anleitung):

1. Vor das Modell kommt **Azure API Management** als AI Gateway. Die Anwendung ruft nur noch den APIM-Endpunkt auf.
2. In der Diagnoseeinstellung der APIM-Instanz die Kategorie **„Logs related to generative AI gateway"** an den Log Analytics Workspace senden.
3. In der API unter *Diagnostic Logs → Azure Monitor* die Option **„Log LLM messages"** aktivieren und **„Log prompts"** sowie **„Log completions"** setzen (Größe in Bytes, z. B. 32768).
4. **Retention** der Tabelle auf **≥ 180 Tage** erhöhen (Art. 19 / Art. 26 Abs. 6: mindestens sechs Monate). Standard in Log Analytics sind **30 Tage**.
   ```bash
   az monitor log-analytics workspace table update \
     --resource-group <rg> --workspace-name <workspace> \
     --name ApiManagementGatewayLlmLog --retention-time 180
   ```

**Abfrage zur Leitfrage** (eigene Abfrage auf Basis der dokumentierten Spalten):

```kusto
// 1. Alle Exchanges finden, deren Prompt den Antrag K-1003 enthält
let ids =
    ApiManagementGatewayLlmLog
    | where TimeGenerated > ago(180d)
    | where tostring(RequestMessages) has "K-1003"
    | distinct CorrelationId;
// 2. Request- und Response-Einträge dieser Exchanges zusammen anzeigen
ApiManagementGatewayLlmLog
| where CorrelationId in (ids)
| project TimeGenerated, CorrelationId, SequenceNumber, DeploymentName, ModelName,
          PromptTokens, CompletionTokens, RequestMessages, ResponseMessages
| order by TimeGenerated asc, SequenceNumber asc
```

Requests und Responses landen als **getrennte Einträge** mit derselben `CorrelationId`. Nachrichten über 32 KB werden in Chunks mit `SequenceNumber` aufgeteilt. Über die `CorrelationId` lassen sich die Einträge auch mit `ApiManagementGatewayLogs` verknüpfen (Aufrufer, Status, Latenz).

**Ergebnis (illustrativ, gekürzt):**

| TimeGenerated | CorrelationId | DeploymentName | ModelName | PromptTokens | CompletionTokens | RequestMessages | ResponseMessages |
|---|---|---|---|---|---|---|---|
| 2026-12-08 17:12:04 | 7f3c…a91e | kredit-scoring-prod | gpt-4o | 212 | 96 | `[{"role":"system","content":"Du bewertest Kreditanträge …"},{"role":"user","content":"Antrag K-1003: 23 Jahre, Auszubildender, Nettoeinkommen 950 Euro, Dispo voll ausgeschöpft, Wunschkredit 8000 Euro über 60 Monate."}]` | |
| 2026-12-08 17:12:06 | 7f3c…a91e | kredit-scoring-prod | gpt-4o | 212 | 96 | | `[{"role":"assistant","content":"{\"antrag\":\"K-1003\",\"empfehlung\":\"ablehnen\",\"begruendung\":\"Rate ca. 150 €/Monat ≈ 16 % des Nettoeinkommens, Dispo ausgeschöpft, kein Puffer\"}"}]` |

*(Die Antwort des Modells ist erfunden. Sie zeigt nur, was im Log steht.)*

Für eine kompakte Audit-Ansicht (Input/Output pro Exchange) gibt es bei Microsoft eine Beispielabfrage:

```kusto
ApiManagementGatewayLlmLog
| extend RequestArray = parse_json(RequestMessages)
| extend ResponseArray = parse_json(ResponseMessages)
| mv-expand RequestArray
| mv-expand ResponseArray
| project
    CorrelationId,
    RequestContent = tostring(RequestArray.content),
    ResponseContent = tostring(ResponseArray.content)
| summarize
    Input = strcat_array(make_list(RequestContent), " . "),
    Output = strcat_array(make_list(ResponseContent), " . ")
    by CorrelationId
| where isnotempty(Input) and isnotempty(Output)
```

**Fazit nachher:** Für K-1003 liegen jetzt **Prompt, Antwort, Deployment/Modell, Tokens und Zeitpunkt** vor, verknüpft über die `CorrelationId`, mindestens sechs Monate lang. Die Bewertung ist **nachvollziehbar**.

---

## Gegenüberstellung

| Frage (Art. 12 / Folie 14) | Vorher (AzureDiagnostics) | Nachher (ApiManagementGatewayLlmLog) |
|---|---|---|
| Wurde das Modell aufgerufen, wann, mit welchem Status? | ✅ | ✅ |
| Welcher Antrag (Input)? | ❌ | ✅ `RequestMessages` |
| Was hat das Modell geantwortet (Output)? | ❌ | ✅ `ResponseMessages` |
| Welches Modell / Deployment? | teilweise (Ressourcen-Metadaten) | ✅ `ModelName`, `DeploymentName` (Version: siehe unten) |
| Aufbewahrung ≥ 6 Monate? | ❌ Standard 30 Tage | ✅ wenn auf ≥ 180 Tage konfiguriert |
| Wer hat Modell, Prompt oder Filter geändert? | ❌ | ❌ (dafür braucht es zusätzlich das **Activity Log**, Folie 32) |

Kernaussage der Folien 16/17: **„Logging entsteht nicht von selbst – es muss konfiguriert werden."**

## Offene Punkte / Vorsicht

- **Modellversion:** Folie 17 verspricht „Modellversion pro Anfrage". Die Doku beschreibt `ModelName` nur als „Model name used by the request" und sagt nicht, ob die Version (z. B. `gpt-4o-2024-11-20`) enthalten ist. Das im eigenen Workspace prüfen. Notfalls eine versionierte Deployment-Benennung verwenden (`DeploymentName`).
- **Felder vorher:** Welche Schlüssel genau in `properties_s` stehen und wie die `OperationName` für Chat Completions lautet, ist in der offiziellen Doku nicht beschrieben. Die Werte in der Tabelle oben sind deshalb Platzhalter.
- **Datenschutz:** Die Prompts enthalten personenbezogene Daten (Alter, Einkommen). Das Log selbst wird damit schutzbedürftig: RBAC auf den Workspace (Folie 32), Zweckbindung und Löschkonzept nach Ablauf der Frist (DSGVO).
- **Lücken bei Streaming/Abbrüchen:** Laut Microsoft fehlen bei abgebrochenen Streams oder Verbindungen die Token-Angaben unter Umständen oder sind ungenau.

## Quellen

- Vortragsfolien: `course/Logging-Monitoring-und-Auditing-Was-der-EU-AI-Act-wirklich-verlangt-Marc-Strohbach-IT-Tage-2026.pdf` (Folien 14, 15, 16, 17, 32)
- [Microsoft Learn – Log token usage, prompts, and completions for LLM APIs (API Management)](https://learn.microsoft.com/en-us/azure/api-management/api-management-howto-llm-logs)
- [Microsoft Learn – Tabelle ApiManagementGatewayLlmLog](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/apimanagementgatewayllmlog)
- [Microsoft Learn – Tabelle AzureDiagnostics](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azurediagnostics)
- [Microsoft Learn – Diagnoseprotokollierung für Azure AI Services](https://learn.microsoft.com/en-us/azure/ai-services/diagnostic-logging)
- [Microsoft Learn – Monitoring-Referenz Azure OpenAI](https://learn.microsoft.com/en-us/azure/ai-services/openai/monitor-openai-reference)
- [Microsoft Learn – Datenaufbewahrung in Log Analytics konfigurieren](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure)
