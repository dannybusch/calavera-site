# Rausgegangen-API (v2) – Referenz

Abschrift der offiziellen Doku-Seite <https://api.zentrale.rausgegangen.de/v2/> (von Danny am 29.11.2026 eingefügt),
für `rausgegangen.py`. Bei Abweichungen gilt die Online-Fassung. Zugang/Token: siehe README, Abschnitt rausgegangen.de.

**Was wir daraus nutzen:** `state` einer Show für Absagen = `canceled` (ein „l“); `picture` nur zusammen mit
`picture_credits` (sonst HTTP 400 „If picture is provided, picture_credits is mandatory“ – steht nicht in der Doku,
kam als Fehler am 29.11.); PATCH an die Sammel-Adresse mit `mapping_id`.

---

## Allgemein

Mithilfe der Rausgegangen API können Veranstalter:innen ihre Events automatisiert auf der Rausgegangen Plattform
veröffentlichen und verwalten. Erreichbar unter `https://api.zentrale.rausgegangen.de`. RESTful mit GET, POST, PUT,
PATCH und DELETE; alle Daten als JSON. Die Version hängt vom API-Key ab; neueste semantische Version: 3.0.0.

### Authentifizierung

Für die Nutzung ist ein API-Token nötig. Es wird als GET-Parameter `api_key` angehängt. Zugang und Token über den
Rausgegangen-Ansprechpartner oder zentrale@rausgegangen.de. Ein Token ist immer an ein Team geknüpft; neu angelegte
Objekte werden diesem Team zugewiesen; das Token berechtigt zum Bearbeiten aller Objekte des Teams (Owner im Backend).

```
https://api.zentrale.rausgegangen.de/v2/events/?api_key=<your-api-token>
```

### Implementierungs- und Testphase

Keine eigene Testumgebung. Getestet wird gegen das Produktivsystem – dabei `published: false` setzen, um eine
versehentliche Veröffentlichung zu vermeiden. Angelegte Events sind in der ZENTRALE (https://zentrale.events/)
aufrufbar, dort gibt es einen Vorschau-Link; die `preview_url` kommt auch in der POST-Antwort des Show-Endpunkts.
Technischer Support: dev-support@rausgegangen.de.

## Datenmodell – Übersicht

Drei Datentypen: **Events** (Veranstaltungen), **Shows** (Termine), **Locations** (Orte).
Ein Event hat mindestens eine Show; jede Show gehört zu einer Location.

- **Event:** Veranstaltung mit Titel, Preisen, Beschreibung, Kategorie (genau eine) und bis zu 12 freien Tags.
  Kann an einem oder mehreren Tagen stattfinden (Konzert, Theaterstück, Ausstellung, Wochenendfestival …).
- **Show:** ein einzelner Termin eines Events (Start, Ende, Ort, Ticket-URL). Meist eine Show pro Event; mehrere
  Shows nur bei inhaltlich gleichen Terminen (Spielzeit, Ausstellung, Tour mit gleichem Titelbild).
  **Wichtig:** verschiedene Events mit verschiedenen Künstler:innen (z. B. Festival-Konzerte) als **mehrere Events**,
  nicht als ein Event mit mehreren Shows.
- **Location:** Veranstaltungsort (Club, Konzerthalle, Café …). Shows sollen auch Locations zugewiesen werden, die
  andere pflegen; vorher über `/locations/search` (Titel, Stadt) suchen, um Duplikate zu vermeiden.

## Event

```json
{
    "id": "41e18f3d-0439-44c9-be2a-3a9ae3197c47",
    "title": "My Event",
    "slug": "my-event-1",
    "picture": "https://s3.eu-central-1.amazonaws.com/rausgegangen/myevent.jpg",
    "picture_credits": "Copyright des Bilds",
    "category": "konzerte-und-musik",
    "tags": ["elektro", "dj"],
    "organizer_description": "<p>Die Beschreibung meines Events</p>",
    "price": "12.00",
    "min_price": null,
    "max_price": null,
    "price_description": "",
    "video_url": "",
    "published": false,
    "publish_at": "2023-12-30T23:00:00+01:00",
    "mapping_id": "external-mapping-id-for-event",
    "shows": [ { "…": "siehe Show" } ]
}
```

| Feld | Beschreibung |
|---|---|
| `id` | Rausgegangen-ID (UUID), vom System vergeben; zum Updaten/Patchen |
| `title` | Titel; ohne `slug` wird der Slug daraus erzeugt |
| `slug` | optional; URL des Events, global eindeutig (sonst Fehler) |
| `picture` | optional; Titelbild als abrufbare URL, ideal 16:9 |
| `picture_credits` | optional; Bildnachweis, max. 120 Zeichen (in der Praxis Pflicht, sobald `picture` mitgeht) |
| `category` | Pflicht, einer von: `aktiv-und-kreativ`, `ausstellung`, `feste-und-festival`, `film`, `food-und-drinks`, `gesprochenes`, `kinder-und-familien`, `konzerte-und-musik`, `markt`, `party`, `shows-und-performances`, `sport`, `theater` |
| `tags` | optional; Liste, max. 12 |
| `organizer_description` | Beschreibung, HTML erlaubt: `<p> <h3> <h4> <h5> <strong> <u> <i> <s> <a> <ul> <ol> <sup> <sub>` |
| `price` / `min_price` / `max_price` | optional; Dezimalwert als String, z. B. `"12.50"` |
| `price_description` | optional; Freitext zum Preis |
| `video_url` | optional; YouTube/Vimeo |
| `published` | optional, Standard `false`; gelistet oder verborgen |
| `publish_at` | optional; Veröffentlichungszeitpunkt, ISO 8601 mit Zeitzone |
| `mapping_id` | optional; beliebiger String zur Zuordnung aus einem externen System, nutzbar wie die ID zum Updaten/Patchen. Werden `id` und `mapping_id` beide mitgegeben, hat `id` Vorrang (so lässt sich die `mapping_id` ändern) |
| `shows` | read-only; kommt nur bei GET mit, nicht bei POST/PUT/PATCH |

## Show

```json
{
    "id": "1d688012-daf0-4721-a89a-58e924694253",
    "start_date": "2023-12-30T20:00:00+01:00",
    "end_date": "2023-12-30T23:00:00+01:00",
    "location": "1a4b1aa8-cb3d-ab24-al3b-58e924692851",
    "public_url": "https://rausgegangen.de/link-zur-show",
    "preview_url": "https://rausgegangen.de/preview-link-zur-show",
    "ticket_url": "https://link-zum-ticketing-optional.de/tickets",
    "state": "takes_place",
    "corona_restrictions": "3G",
    "event": "f535a4b8-8edb-4641-a3ac-307f95a9ffee",
    "mapping_id": "external-mapping-id-for-show"
}
```

| Feld | Beschreibung |
|---|---|
| `id` | Rausgegangen-ID (UUID), vom System vergeben |
| `start_date` | Beginn, ISO 8601 mit Zeitzone |
| `end_date` | optional; Ende, ISO 8601 mit Zeitzone |
| `location` | UUID der Location |
| `public_url` | Link auf rausgegangen.de (vom System) |
| `preview_url` | Vorschau-Link, auch wenn das Event nicht veröffentlicht ist (vom System) |
| `ticket_url` | optional; Ticketverkauf |
| `state` | optional, Standard `takes_place`. Mögliche Werte: **`takes_place`**, **`canceled`**, **`sold_out`** |
| `corona_restrictions` | optional, veraltet: `none`, `restricted_to_3g`, `restricted_to_3gplus`, `restricted_to_2g`, `restricted_to_2gplus`, `restricted_to_2gplusplus`, `mask_required` |
| `event` | UUID des zugehörigen Events |
| `mapping_id` | optional; wie beim Event |

## Location

```json
{
    "id": "084c3e8c-a7c8-45f8-bc68-700bf2357f5b",
    "title": "Odonien",
    "slug": "odonien",
    "picture": null,
    "picture_credits": "Copyright des Bilds",
    "category": "club",
    "content": "<p>Beschreibung meiner Location</p>",
    "address_city": "Köln",
    "address_street": "Hornstraße 85",
    "address_zipcode": "50823",
    "address_country": "Deutschland",
    "address_additional_infos": null,
    "directions": "Wegbeschreibung zur Location",
    "lat": 50.9549037,
    "lng": 6.93950169999994,
    "facebook_url": null,
    "instagram_url": null,
    "youtube_url": null,
    "soundcloud_url": null,
    "website_url": null,
    "public_phone": null,
    "public_email": null,
    "published": false,
    "opening_hours_description": null,
    "corona_restrictions": null,
    "mapping_id": "external-mapping-id-for-location"
}
```

Felder wie beim Event (`id`, `title`, `slug`, `picture`, `picture_credits`, `published`, `mapping_id`), dazu:
`category` (einer von `bar`, `club`, `cafe`, `restaurant`, `venue`, `concert`, `theater`, `cinema`, `gallery`,
`museum`, `workspace`, `showroom`, `openair`, `publicspace`, `misc`, `zirkus`, `sports`, `market`, `store`),
`address_country`, `address_zipcode`, `address_street`, `address_city`, optional `address_additional_infos`,
`directions`, `lat`, `lng`, `facebook_url`, `instagram_url`, `youtube_url`, `soundcloud_url`, `website_url`,
`public_phone`, `public_email`, `opening_hours_description`, `corona_restrictions` (veraltet, Werte wie bei Show).
Unveröffentlichte Locations: Adresse erscheint trotzdem an der Show, aber ohne eigene Seite.

## Endpunkte

Für alle Datenmodell-Endpunkte gilt:

- **GET:** Liste aller Objekte des Teams.
- **PUT/POST:** Ohne (bekannte) `id`/`mapping_id` wird ein neues Objekt angelegt. Ist die `id` oder `mapping_id`
  schon vorhanden (und gehört dem Team), wird das Objekt **vollständig überschrieben**. Empfohlen: ID vom System
  vergeben lassen und eigene Zuordnung über `mapping_id`.
- **PATCH:** `id` oder `mapping_id` eines vorhandenen Objekts mitgeben; nur die mitgelieferten Felder werden geändert.
- **DELETE:** `id` oder `mapping_id` mitgeben; das Objekt wird, wenn möglich, gelöscht.

| Endpunkt | Besonderheiten |
|---|---|
| `/v2/events/` | wie oben |
| `/v2/shows/` | POST/PUT optional mit `?duplicate_handling=reject_if_duplicate` → Fehler, wenn ein Duplikat vorliegt (Standard: aus) |
| `/v2/locations/` | wie oben |
| `/v2/locations/search` | GET, Parameter (alle optional, UND-verknüpft): `q` (Titel), `address_city` (exakt, Groß/Klein relevant), `address_zipcode`, `address_street`, `lng`+`lat` (Radius). Max. 20 Treffer pro Seite, nach Relevanz |

## Webhooks

Optional ein Purchase-Webhook für Ticketkäufe (über den Rausgegangen-Ansprechpartner einrichten; POST an eine eigene
URL mit Käufen, Tickets und `custom_data`). Für das Calavera derzeit nicht genutzt.
