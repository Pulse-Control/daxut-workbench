# Changelog

Release notes are maintained in German. / Die Versionshinweise werden auf Deutsch gepflegt.

## 0.71.10 – 08.12.2026

- **Verbindung testen** und der Verbindungsaufbau scheiterten im Thick-Modus (Oracle Instant Client) zeitweise mit `NJS-500`, obwohl die Verbindung funktionierte. Ursache war die Prüfung der Transportverschlüsselung nach der Anmeldung: Ihr Zeitlimit von 1,5 Sekunden konnte bei langsamer Verbindung ablaufen und die Sitzung unbrauchbar machen. Die Prüfung hat jetzt 10 Sekunden Zeit. Unterbricht sie die Sitzung trotzdem, baut die Workbench die Verbindung einmal neu auf und zeigt den Transport als „Verschlüsselung nicht bestätigt“ an. Mit eingeschalteter Verschlüsselungspflicht bleibt es beim Fehler.

## 0.71.9 – 04.12.2026

- Versionshinweise beginnen mit der ersten Veröffentlichung im Visual Studio Marketplace.

## 0.71.8 – 03.12.2026

- Erste Veröffentlichung im Visual Studio Marketplace.
