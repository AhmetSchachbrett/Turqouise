# Beratungs-Archiv – Spracherfassung

Eine Windows-taugliche Mini-App zum Archivieren von Bildungsberatungen **per Spracheingabe**.
Sie besteht aus **einer einzigen Datei** (`index.html`) – keine Installation nötig.

## So startest du die App

1. Ordner `beratungs-app` herunterladen (grüner **Code**-Button → **Download ZIP** → entpacken).
2. Doppelklick auf `index.html` – sie öffnet sich in Microsoft Edge oder Google Chrome.
3. Beim ersten Mal nach dem Mikrofon fragt der Browser → **Zulassen** klicken.

> Am besten in Edge über *… → Apps → Diese Website als App installieren* als feste App anheften – dann verhält sie sich wie ein normales Windows-Programm mit eigenem Fenster und Symbol.

## Bedienung

**Aufnehmen:** Auf **🎤 Aufnahme starten** klicken und einfach frei sprechen, z. B.:

> „Name Anna Müller, E-Mail anna punkt mueller at web punkt de, Thema BAföG, Folgeberatung nein, telefonisch, Datum heute“

Die App erkennt die Felder und sortiert sie automatisch in die Tabelle:

| Feld | Erkennung |
|---|---|
| **Datum** | „heute“, „gestern“, „vorgestern“, „3.5.2024“, „zwanzigster Januar“ … |
| **Name** | „Name …“, „heißt …“ |
| **E-Mail** | „at/ät“ → @, „punkt“ → ., „bindestrich“ → –, „unterstrich“ → _ |
| **Thema** | „Thema …“, „es ging um …“ |
| **Beratungsart** | telefonisch / vor Ort / Video (auch „Zoom“, „online“, „persönlich“) |
| **Folgeberatung** | „Folgeberatung ja/nein“, „Folgetermin“, „Erstberatung“ |

**Sprechbefehle:**
- „**speichern**“ oder „**fertig**“ → Eintrag wird in die Tabelle übernommen
- „**abbrechen**“ oder „**verwerfen**“ → Eingabe wird weggeworfen

**Bearbeiten:** Stift-Symbol (✏️) in der Tabellenzeile → Felder per Sprache (kleine 🎙️-Buttons) oder Tastatur korrigieren → speichern.
**Löschen:** Papierkorb-Symbol (🗑) in der Zeile.

## Excel-Export & Backup

- **⬇️ Excel-Export (CSV)** – erzeugt eine Datei, die sich direkt in Excel öffnen lässt (Spalten: Datum, Name, E-Mail, Thema, Beratungsart, Folgeberatung).
- **⬇️ Backup (JSON)** / **⬆️ Backup laden** – komplette Datensicherung inklusive Wiederherstellung, z. B. für den Umzug auf einen anderen PC.

## Wichtig zu wissen

- **Die Daten bleiben zu 100 % auf deinem PC.** Sie werden im Speicher des Browsers (localStorage) gehalten – nichts wird hochgeladen. Mache trotzdem regelmäßig ein JSON-Backup oder einen CSV-Export.
- **Niemals Datendateien (CSV/JSON mit echten Namen/E-Mails) in dieses öffentliche Git-Repository laden** – nur die App selbst gehört hierher.
- Die **Spracherkennung** läuft über den Browser (Microsoft/Google) und braucht dafür eine Internetverbindung; die Tabelle selbst funktioniert auch offline.
- Funktioniert am besten in **Microsoft Edge** oder **Google Chrome** (deutsche Spracherkennung eingebaut).
