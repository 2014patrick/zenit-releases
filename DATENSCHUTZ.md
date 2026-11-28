# Datenschutzerklärung – Zenit

Stand: 28. November 2026

Zenit ist eine Kalender-App für Windows von Sphere Interactive (Patrick Thommen, Schweiz). Diese Erklärung beschreibt, welche Daten Zenit verarbeitet.

## Kurz gesagt

- Zenit läuft vollständig auf deinem eigenen Computer. Es gibt keinen Server von Sphere Interactive, kein Benutzerkonto bei uns, keine Werbung, keine Analyse und keine Telemetrie.
- Deine Kalenderdaten werden nur zwischen deinem Computer und dem Kalenderdienst übertragen, den du selbst verbindest (z. B. Google, Microsoft, Apple iCloud oder ein CalDAV-Server).
- Sphere Interactive erhält, sieht und speichert keine deiner Daten.

## Welche Daten Zenit verarbeitet

**Kalenderdaten:** Termine, Kalenderlisten, Erinnerungen, Aufgaben und Gewohnheiten des Planers. Sie werden lokal in einem verschlüsselten Tresor gespeichert (AES-256-GCM, Schlüssel aus deinem Passwort abgeleitet, optional zusätzlich durch Windows geschützt).

**Anmeldedaten verbundener Konten:** Bei Google und Microsoft meldest du dich im Browser direkt beim Anbieter an. Zenit sieht dein Passwort nie, sondern erhält vom Anbieter nur Zugriffstoken, die ebenfalls verschlüsselt im lokalen Tresor liegen. Bei iCloud und CalDAV wird das von dir eingegebene App-Passwort verschlüsselt im lokalen Tresor gespeichert.

**E-Mail-Adresse des verbundenen Kontos:** Zenit liest sie nur, um das Konto in der App zu benennen.

## Google-Kalender

Wenn du ein Google-Konto verbindest, fordert Zenit Zugriff auf deine Google-Kalender an (Bereich `https://www.googleapis.com/auth/calendar`) sowie deine E-Mail-Adresse (`openid email`). Zenit nutzt diesen Zugriff ausschliesslich, um deine Kalender und Termine in der App anzuzeigen und Termine, die du in Zenit anlegst, änderst oder löschst, in deinem Google-Kalender zu speichern. Der Planer kann auf deinen Wunsch geplante Blöcke in einen von dir gewählten Kalender schreiben.

Zenit's use and transfer of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

Daten aus Google-Diensten werden nicht an Dritte weitergegeben, nicht für Werbung verwendet, nicht verkauft und nicht zum Trainieren von KI-Modellen genutzt. Niemand bei Sphere Interactive kann sie lesen, weil sie deinen Computer nur in Richtung Google verlassen.

## Microsoft und Apple

Für Outlook/Microsoft 365 fordert Zenit die Berechtigungen `Calendars.ReadWrite`, `offline_access`, `openid`, `profile` und `email` an, für iCloud verwendet Zenit das Kalenderprotokoll CalDAV mit einem App-spezifischen Passwort. Die Verwendung ist dieselbe wie bei Google: nur Anzeigen und Bearbeiten deiner eigenen Kalender in der App.

## Updates

Zenit fragt regelmässig bei GitHub (github.com) nach, ob eine neue Version vorhanden ist, und lädt sie von dort. Dabei werden keine persönlichen Daten übermittelt; GitHub sieht wie bei jedem Webseitenaufruf deine IP-Adresse.

## Löschen

Du kannst ein verbundenes Konto jederzeit in Zenit unter Einstellungen → Konten entfernen. Zenit widerruft dann den Zugriff beim Anbieter (soweit dieser das erlaubt) und löscht alle Token und zwischengespeicherten Termine dieses Kontos. Den Zugriff kannst du auch direkt beim Anbieter widerrufen, bei Google unter https://myaccount.google.com/permissions. Wenn du den Datenordner von Zenit löschst (`Zenit-Daten` neben der App bzw. `%LOCALAPPDATA%\Zenit`), sind alle lokalen Daten entfernt.

## Kontakt

Sphere Interactive, Patrick Thommen, Schweiz
E-Mail: patrickthommen58@gmail.com
