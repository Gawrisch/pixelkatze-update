# pixelkatze-update

Firmware-Dateien für die Pixelkatze (M5Stack Basic Core). Die Katze holt sie sich selbst: **Setup → Update**.

- `version.txt` – neueste Version: Nummer, Name, Größe und Prüfsumme
- `pixelkatze-<Nummer>.bin` – die Firmware dazu

**Diese Dateien nicht per USB aufspielen**, sie gehören nur in die Update-Funktion der Katze. Per USB startet das Gerät
danach möglicherweise nicht mehr.

`version.txt` nicht von Hand ändern: Passt sie nicht zur Datei, lehnt die Katze das Update ab.
