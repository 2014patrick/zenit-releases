<p align="center"><img src="zenit.png" width="128" alt="Zenit"></p>

<h1 align="center">Zenit – Kalender</h1>
<p align="center">Lokaler, verschlüsselter Kalender mit automatischem Planer für Windows.<br>Ein Produkt von <a href="https://sphere-interactive.com">Sphere Interactive</a>.</p>

---

Dieses Repository enthält nur die veröffentlichten Versionen. Zenit holt sich hier seine Updates.

## Herunterladen

Unter **[Releases](../../releases/latest)**:

| Datei | Für |
|---|---|
| `Zenit-<Version>-x64.zip` | die meisten Windows-PCs (Intel/AMD) |
| `Zenit-<Version>-arm64.zip` | Windows auf ARM (z.B. Snapdragon) |

ZIP entpacken, `Zenit-x64.exe` in einen eigenen Ordner legen und starten – keine Installation nötig (Windows 10/11).
Die Daten liegen im Ordner `Zenit-Daten` neben der EXE, bzw. in `%LOCALAPPDATA%\Zenit`, wenn die EXE in einem Sync-Ordner (Synology Drive, OneDrive …) liegt.

**SmartScreen:** Beim allerersten Start kann Windows «Der Computer wurde durch Windows geschützt» anzeigen, weil die EXE nicht mit einem gekauften Zertifikat signiert ist → «Weitere Informationen» → «Trotzdem ausführen». Zenit entfernt danach die Download-Markierung von sich selbst; die Warnung kommt nicht wieder, und automatische Updates laufen ohne Warnung. (Tipp: vor dem Entpacken Rechtsklick aufs ZIP → Eigenschaften → «Zulassen».)

## Funktionen

- Tag, 3 Tage, Woche, Monat, Agenda · Drag & Drop · Kalenderwochen · Schweizer Feiertage
- Google Kalender, Outlook / Microsoft 365, iCloud, CalDAV (Synology, Nextcloud …), .ics-Abos
- Planer: Aufgaben mit Frist und Priorität, Gewohnheiten, Fokuszeit, Puffer und Reisezeit – automatisch in freie Zeit verteilt
- Schnellerfassung: «Sitzung morgen 9 Uhr 1h @Büro»

## Sicherheit

- Alle Daten verschlüsselt (AES-256-GCM, Schlüssel per scrypt aus deinem Passwort), optional an das Windows-Konto gebunden
- Keine Konten, keine Cloud von uns, keine Telemetrie – Verbindungen nur direkt zu Google, Microsoft, Apple, deinen eigenen Servern und GitHub (Updates)
- Jede Version enthält `zenit-update.json` (Version, Grösse, SHA-256 der EXEs) und `zenit-update.json.sig` (Ed25519-Signatur). Zenit installiert ein Update nur, wenn die Signatur zum eingebauten Schlüssel passt, die Version neuer ist und die EXE exakt dem Manifest entspricht.

Öffentlicher Schlüssel (Ed25519):
```
MCowBQYDK2VwAyEA/+ssOUkLFf+i9ki6uAj78PSehu8U5o12uFM/Qb5lTS4=
```

[Datenschutzerklärung](https://sphere-interactive.com/zenit/datenschutz) · [Zenit-Seite](https://sphere-interactive.com/zenit)

© 2026 Sphere Interactive
