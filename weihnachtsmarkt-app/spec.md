# Weihnachtsmarkt-App – Spezifikation

## Überblick

Eine browserbasierte Single Page Application (SPA) für Besucher eines Weihnachtsmarkts. Die App informiert über Stände, Events und aktuelle Angebote.

---

## Zielgruppe

- **Besucher des Weihnachtsmarkts**
- Primäre Nutzung auf mobilen Geräten (Smartphone, Tablet)

---

## Kernfunktionen

### 1. Interaktiver Plan
- Visuelle Karte des Weihnachtsmarkt-Geländes
- Markierte Standorte der einzelnen Stände
- Legende mit Stand-Kategorien (Getränke, Essen, Kunsthandwerk, etc.)
- Klick auf Stand zeigt Details (Name, Beschreibung, Kategorie)

**Akzeptanzkriterium:**
> Ein Besucher kann auf der Karte einen Stand anklicken und erhält innerhalb von 1 Sekunde eine Detailansicht mit Name, Kategorie und Beschreibung des Standes. Die Position aller Stände ist korrekt und übersichtlich dargestellt.

### 2. Event-Kalender
- Übersicht aller Events (Live-Musik, Vorführungen, Kinderprogramm)
- Darstellung nach Datum/Uhrzeit
- Filter nach Event-Typ
- Detailansicht mit Beschreibung und Ort

**Akzeptanzkriterium:**
> Ein Besucher kann alle Events chronologisch sortiert einsehen, nach Event-Typ filtern (z.B. nur "Musik" oder nur "Kinderprogramm") und erhält zu jedem Event mindestens Titel, Datum, Uhrzeit, Ort und eine Kurzbeschreibung angezeigt.

### 3. Angebote & Specials
- Tägliche Angebote und Highlights
- Zeitlich begrenzte Aktionen
- Visuell hervorgehobene Deals

**Akzeptanzkriterium:**
> Ein Besucher sieht auf der Angebotsseite alle aktuellen Angebote, die am aktuellen Tag gültig sind. Abgelaufene Angebote werden automatisch ausgeblendet. Jedes Angebot zeigt den reduzierten Preis/Nutzen, den regulären Preis (durchgestrichen) und die Gültigkeitsdauer.

---

## Technische Anforderungen

### Technologie-Stack
- **HTML5** – Struktur
- **CSS3** – Styling (flexbox/grid, responsive)
- **Vanilla JavaScript** – Logik, Routing, Datenmanagement
- **Kein schweres Framework** – Leichtgewichtig und schnell

### Architektur
- Single Page Application (SPA)
- Client-side Routing (Hash-basiert oder History API)
- Daten als JSON-Dateien (leicht zu pflegen)
- Modulare Komponentenstruktur

### Design
- Weihnachtliches Theme (Rot, Gold, Grün, Dunkelblau)
- Responsive Layout (Mobile First)
- Klare Typografie, gute Lesbarkeit
- Festliche UI-Elemente (Schnee, Icons)

### Browser-Support
- Moderne Browser (Chrome, Firefox, Safari, Edge)
- Mobile und Desktop

---

## Datenstruktur (JSON)

```json
// staende.json
{
  "id": "stand-01",
  "name": "Glühwein Hütte",
  "kategorie": "Getränke",
  "position": { "x": 50, "y": 30 },
  "beschreibung": "Traditioneller Glühwein und Punsch",
  "bild": "path/to/image.jpg"
}

// events.json
{
  "id": "event-01",
  "titel": "Bläsergruppe",
  "datum": "2026-12-20",
  "uhrzeit": "18:00",
  "ort": "Hauptbühne",
  "beschreibung": "Festliche Weihnachtslieder"
}

// angebote.json
{
  "id": "angebot-01",
  "standId": "stand-01",
  "titel": "2 für 1 Glühwein",
  "beschreibung": "Nur heute!",
  "gueltigBis": "2026-12-24"
}
```

---

## Seitenstruktur

```
/ (Home)          → Begrüßung, Highlights
/plan             → Interaktiver Marktplan
/events           → Event-Kalender
/angebote         → Aktuelle Angebote
/staende/:id      → Stand-Detailansicht
```

---

## Lieferumfang

```
weihnachtsmarkt-app/
├── index.html
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   ├── router.js
│   └── components/
│       ├── plan.js
│       ├── events.js
│       └── angebote.js
├── data/
│   ├── staende.json
│   ├── events.json
│   └── angebote.json
└── assets/
    ├── images/
    └── icons/
```

---

## Offene Fragen

- [ ] Gibt es ein konkretes Weihnachtsmarkt-Gelände (echte Daten oder fiktiv)?
- [ ] Sollen echte Event-Daten verwendet werden?
- [ ] Wird ein Backend benötigt oder reichen statische JSON-Dateien?
- [ ] Soll die App gehostet werden (GitHub Pages, Netlify, etc.)?

---

## Nächste Schritte

1. Spezifikation abnehmen
2. Grundgerüst erstellen (HTML/CSS/JS)
3. Datenstruktur anlegen
4. Komponenten implementieren
5. Design verfeinern
6. Testen und Deploy
