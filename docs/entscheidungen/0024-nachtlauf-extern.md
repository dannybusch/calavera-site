# 0024 – Pünktlicher Nachtlauf per „Nachtwecker“ statt GitHubs Zeitplan

Stand: 07.12.2026 · Status: gilt

## Kontext
„Bauen und veröffentlichen“ sollte nachts laufen (Archiv nach Clubschluss, ab 1.12. neue Adventstür um 00:07 Uhr).
Die Auswertung aller Läufe seit dem 27.10. (öffentliche GitHub-API, 7.12.) zeigt: Jeder geplante Lauf war grün,
aber GitHub startete ihn fast nie zur geplanten Zeit – statt 05:17 Uhr meist zwischen 10:49 und 15:52 Uhr,
manchmal gar nicht. Nachts lief es nur am 3. und 4.12. Der Planungskalender ist genauso verspätet
(z. B. 14:28 statt 05:23 Uhr); dort fällt es nur nicht auf. Deshalb half auch das „Huckepack“ über
`workflow_run` (5.12.) nicht. Workflow, Environment (keine Schutzregeln) und Build (mit `--now 03:07`
geprüft) sind in Ordnung. GitHub sagt selbst, dass geplante Läufe bei Last verzögert oder verworfen werden.

Ein externer Cron-Dienst hätte das gelöst, Danny will aber keinen weiteren Dienst (7.12.).

## Entscheidung
- Neuer Workflow `nachtwecker.yml`: dreimal täglich geplant. Der erste, der (verspätet) ankommt, wartet bis
  00:07 Uhr Bremer Zeit und startet dann `deploy.yml` per `workflow_dispatch` mit `dry_run=false` –
  solche Starts führt GitHub sofort aus. Wartezeit über 5 h 30 → Übergabe an einen neuen Lauf (6-h-Grenze).
  Ankunft zwischen 00:07 und 06:07 Uhr → sofort veröffentlichen.
- Kein Token, kein Fremddienst: der eingebaute `GITHUB_TOKEN` (mit `actions: write`) darf `workflow_dispatch`
  auslösen. Öffentliches Repo → Wartezeit kostet nichts.
- Die GitHub-Zeitpläne in `deploy.yml` und das Huckepack bleiben als Reserve. Doppelte Läufe kosten nichts,
  weil `hochladen.py` nur Geändertes hochlädt.

## Folgen
- Pünktlich, solange mindestens ein Wecker-Lauf vor Mitternacht ankommt (bisher kamen alle geplanten Läufe
  spätestens nach ~10 h). Kommt keiner, holt der erste nach 00:07 Uhr ankommende es nach.
- In Actions steht fast immer ein laufender „Nachtwecker“ – gewollt.
- Würde das Repo privat, kostet das Warten Actions-Minuten – dann neu bewerten.
