<p align="center"><img src="zenit.png" width="128" alt="Zenit"></p>

<h1 align="center">Zenit – Kalender</h1>
<p align="center">Lokaler, verschlüsselter Kalender mit automatischem Planer für Windows.<br>Ein Produkt von <a href="https://sphere-interactive.com">Sphere Interactive</a>.</p>

---

Dieses Repository enthält nur die veröffentlichten Versionen. Zenit holt sich hier seine Updates.

## Herunterladen

Unter **[Releases](../../releases/latest)** (Windows 10/11):

| Datei | Was |
|---|---|
| `Zenit-Setup-x64.exe` | **Installer – empfohlen** für die meisten PCs (Intel/AMD) |
| `Zenit-x64.exe` | Portable Version, ohne Installation |
| `Zenit-Setup-arm64.exe` / `Zenit-arm64.exe` | dasselbe für Windows auf ARM (z.B. Snapdragon) |
| `Zenit-<Version>-x64.zip` / `-arm64.zip` | portable EXE als ZIP |

**Installer:** Doppelklick, fertig – ohne Adminrechte, nur für deinen Windows-Benutzer, mit Startmenü- und Desktop-Verknüpfung. Deinstallieren über Einstellungen → Apps → Zenit (deine Daten bleiben dabei erhalten). Updates installiert Zenit selbst; geht dabei etwas schief, wird der alte Stand automatisch wiederhergestellt.

**Portable:** `Zenit-x64.exe` irgendwo hinlegen und starten. Liegt sie in einem eigenen Ordner (z.B. auf einem USB-Stick), kommen die Daten in `Zenit-Daten` daneben. Auf dem Desktop, in Downloads, Dokumente oder in einem Sync-Ordner (Synology Drive, OneDrive …) legt Zenit keine Dateien ab, sondern nutzt `%LOCALAPPDATA%\Zenit`.

Die installierte Version speichert immer in `%LOCALAPPDATA%\Zenit`. Von der portablen Version wechseln: Liegen deine Daten in `%LOCALAPPDATA%\Zenit`, übernimmt der Installer sie direkt. Liegen sie in einem Ordner `Zenit-Daten` neben der EXE: dort Einstellungen → Daten & Sicherung → «Sicherung speichern», danach in der installierten Version «Wiederherstellen».

**SmartScreen:** Beim ersten Start des Downloads kann Windows «Der Computer wurde durch Windows geschützt» anzeigen, weil Zenit nicht mit einem gekauften Zertifikat signiert ist → «Weitere Informationen» → «Trotzdem ausführen». Danach kommt die Warnung nicht wieder, und automatische Updates laufen ohne Warnung.

## Funktionen

- Tag, 3 Tage, Woche, Monat, Agenda · Drag & Drop · Kalenderwochen · Schweizer Feiertage
- Google Kalender, Outlook / Microsoft 365, iCloud, CalDAV (Synology, Nextcloud …), .ics-Abos
- Planer: Aufgaben mit Frist und Priorität, Gewohnheiten, Fokuszeit, Puffer und Reisezeit – automatisch in freie Zeit verteilt
- Schnellerfassung: «Sitzung morgen 9 Uhr 1h @Büro»

## Sicherheit

- Alle Daten verschlüsselt (AES-256-GCM, Schlüssel per scrypt aus deinem Passwort), optional an das Windows-Konto gebunden
- Keine Konten, keine Cloud von uns, keine Telemetrie – Verbindungen nur direkt zu Google, Microsoft, Apple, deinen eigenen Servern und GitHub (Updates)
- Jede Version enthält `zenit-update.json` (Version, Grösse, SHA-256 der EXEs und Installer) und `zenit-update.json.sig` (Ed25519-Signatur). Zenit installiert ein Update nur, wenn die Signatur zum eingebauten Schlüssel passt, die Version neuer ist und die heruntergeladene Datei exakt dem Manifest entspricht.

Öffentlicher Schlüssel (Ed25519):
```
MCowBQYDK2VwAyEA/+ssOUkLFf+i9ki6uAj78PSehu8U5o12uFM/Qb5lTS4=
```

[Datenschutzerklärung](https://sphere-interactive.com/zenit/datenschutz) · [Zenit-Seite](https://sphere-interactive.com/zenit)

© 2026 Sphere Interactive
