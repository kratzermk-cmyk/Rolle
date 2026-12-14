# Kraftplan Rolle

Radraum zum Steuern des Wahoo Kickr per Bluetooth (Web Bluetooth, z. B. in Bluefy auf dem iPad).
Enthält nur die Wattprogramme der Rolleneinheiten, keine persönlichen Daten.

## Gemeinsam fahren (Multiplayer)

Bei jeder Einheit gibt es „Mit Freunden fahren“. Das legt einen Raum an, Freunde kommen per Link (`?raum=CODE`) oder Raum-Code dazu.
Jeder fährt dieselben Abschnitte in % seiner eigenen FTP; verglichen wird in W/kg. Der Gastgeber startet, pausiert und überspringt für alle.
Video-Telefonie (WebRTC, jeder mit jedem, bis ca. 4 Personen) und Anfeuern laufen direkt in der Seite.

- Verbindung: Firebase Realtime Database (kostenloser Spark-Tarif), anonyme Anmeldung. Zugangsdaten stehen in `MP_FIREBASE` in `index.html`.
- Regeln: `database.rules.json` in der Firebase-Konsole unter Realtime Database → Regeln einfügen.
- Name, FTP und Gewicht bleiben im Gerät. In der Datenbank landen nur Name, W/kg, % FTP und Kadenz, und nur solange der Raum offen ist.
- Testen ohne Firebase: `?mptest=1` anhängen, zwei Tabs im selben Browser öffnen.
