# 0023 – Abgesagte Veranstaltungen (`cancelled: true`)

Stand: 29.11.2026 · Status: gilt

## Kontext
Am 29.11. fiel das Honeycafé krankheitsbedingt aus. Bis dahin ging das nur über den Titel („[Ausgefallen] …“),
einen Tag und den Teaser – die Startseite zeigte trotzdem den Countdown „Beginn in …“, Google und Kalender
hielten den Termin für normal.

## Entscheidung
- Feld `cancelled: true` (oder `cancelled: "Grund"`, auch `abgesagt:`, Grund auch als `absage_grund:`) in der Event-Datei.
- Der Termin **bleibt sichtbar**, klar gekennzeichnet (Danny: „Es soll sichtbar sein, dass der Termin da war, aber ausfällt.“):
  Chip/Stempel „Abgesagt“, gedämpfter Flyer, keine Effekte, nie die große Kachel; Startseiten-Übernahme am Tag
  „Fällt heute aus“ statt Countdown; Veranstaltungsseite mit Absage-Hinweis, ohne Kalender-Knopf und Stream-Karte.
- Maschinenlesbar: schema.org `EventCancelled`, ICS `STATUS:CANCELLED` (+ `SEQUENCE:1`), `llms.txt` „ABGESAGT“.
- Nicht mehr bewerben: Wochenbild, Pressemitteilung, Reels, „Weitere Termine“ lassen Abgesagtes weg;
  rausgegangen bekommt den Status „abgesagt“ (Wert unbelegt, siehe README) statt eines Löschens.

## Folgen
- Titel und Tags bleiben sauber; die Absage ist ein Schalter, der überall gleich wirkt.
- Offen: optionale Insta-Story-Vorlage „Fällt heute aus“ in `reels.py`; richtigen `state`-Wert bei rausgegangen bestätigen.
