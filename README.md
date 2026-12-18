# Mail-Editor für Thunderbird – Downloads

Hier liegen die fertigen Versionen des Thunderbird-Add-ins **Mail-Editor** und die Datei, über die sich das Add-in automatisch aktualisiert.

**Voraussetzung:** Thunderbird 153 oder neuer.

## Installieren

1. Im Ordner [`releases/`](releases/) die neueste `.xpi` anklicken und mit «Download raw file» herunterladen.
2. In Thunderbird: Menü ☰ → *Add-ons und Themes* → Zahnrad ⚙ → **Add-on aus Datei installieren …** → die heruntergeladene Datei wählen.
3. Die Installation bestätigen.

Neue Versionen holt sich Thunderbird danach selbst (*Add-ons und Themes* → Zahnrad → *Automatische Aktualisierung von Add-ons*).

## Datenschutz

Das Add-in arbeitet vollständig auf deinem Computer. Es sendet keine Mailinhalte, Adressen oder Nutzungsdaten. Nur Thunderbird selbst ruft für die Aktualisierung die Datei `updates.json` in diesem Repository ab.

## Inhalt

| Datei | Zweck |
|---|---|
| `releases/thunderbird-mail-addin-<version>.xpi` | Das Add-in, eine Datei pro Version |
| `updates.json` | Versionsliste für die automatische Aktualisierung, wird beim Veröffentlichen automatisch geschrieben |
