# Daxut Workbench

**English** · [Deutsch](#deutsch)

Daxut Workbench brings SQL and PL/SQL development and everyday DBA work for Oracle Database into Visual Studio Code: connections, a SQL editor with result grids, an object explorer, a PL/SQL debugger and profiler, session monitoring and diagnostics, all inside the editor.

![SQL window with a query on SALES.ORDERS and the result grid below, sorted by amount descending with an active STATUS column filter](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/en/sql-window.png)

> The user interface is available in English and German. Daxut Workbench follows the display language of VS Code; the setting `daxutWorkbench.language` selects a language explicitly.

## Features

**Connections**

- Connection profiles with secure password storage, connection colors, TNS aliases, thin and thick driver mode, Amazon RDS for Oracle.
- The transport status (TCPS, Oracle Net encryption or unencrypted) is shown for every connection; the setting `daxutWorkbench.requireEncryptedTransport` allows encrypted connections only.
- Reconnect after a lost connection and **Connection Diagnostics** with a local record of disconnects.

![Connection Diagnostics for a recorded connection interruption (ORA-03113) with Oracle alert-log correlation and findings](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/en/connection-diagnostics.png)

**SQL editor and results**

- Run statements and scripts, inline result previews, bind and substitution variables with input dialogs, code completion, SQL formatting, templates and a local, encrypted SQL history.
- Result grids with sorting, column filters, movable and resizable columns, large results with paged fetching, copy, print and export to CSV and Excel.
- Edit table data with a review of pending changes before commit; explain plan and runtime plan.

**Object explorer**

- Browse schemas and objects, search by name, view DDL and dependencies, jump to definitions and usages from the editor.

![Object explorer showing packages and tables of the SALES schema next to the program window with the ORDER_API package body](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/en/object-explorer.png)

**PL/SQL**

- Compile with error list, PL/SQL test runner, debugger with breakpoints and watches, profiler and DBMS_OUTPUT buffer.

![PL/SQL profiler with a saved profiling run: program units and most time-consuming lines in milliseconds](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/en/plsql-profiler.png)

**Compare**

- Compare objects, schemas and table data.

**Monitoring and DBA**

- Blocking sessions and long-running SQL, top sessions, long operations, session explorer, invalid objects, SQL optimization and DBA tools for storage, statistics, permissions, backups, Data Guard and the alert log.

!["Blocking & long SQL" window showing two lock chains of waiting sessions; the SQL preview shows the blocked UPDATE statement of the selected waiting session](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/en/blocking.png)

![Session explorer listing database user sessions; the detail page shows the running SQL of the selected session](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/en/session-explorer.png)

**Import and settings**

- Import data from CSV and Excel files in an isolated process.
- Back up and transfer the workbench settings as a file, encrypted with a password if you want.

## Getting started

1. Install the extension and run **Daxut: Add Connection** from the Command Palette.
2. Connect and open **Daxut: New SQL Window**.
3. Enter SQL and run it with **F8** or **Ctrl+Enter**. **F9** shows an inline preview of the current query, **F5** the explain plan.

The complete manual is available in [English](https://github.com/Pulse-Control/daxut-workbench/blob/main/docs/manual.md) and [German](https://github.com/Pulse-Control/daxut-workbench/blob/main/docs/handbuch.md).

## Requirements

- Visual Studio Code 1.96 or newer on the desktop (macOS, Windows or Linux).
- Access to an Oracle Database. The thin driver mode needs no Oracle Client; the thick mode needs an installed Oracle Client.

## Security and privacy

- Database passwords are stored only in the secret storage of VS Code. The local workbench state, including SQL drafts and history, is encrypted.
- Daxut Workbench connects directly to the databases you configure. It does not send your data to the publisher or to any other third party.
- Settings exports never contain database passwords.
- The permissions of the database user remain the security boundary on the server.

## License

Daxut Workbench is free to use, for private and for commercial purposes. Copying, modifying and redistributing the software or its source code is not permitted. The full terms are in the license file shipped with the extension.

Oracle is a registered trademark of Oracle and/or its affiliates. Daxut Workbench is an independent project and is not affiliated with or endorsed by Oracle.

## Support

Questions, bug reports and feature requests: [github.com/Pulse-Control/daxut-workbench/issues](https://github.com/Pulse-Control/daxut-workbench/issues)

## Legal notice

Information according to § 5 DDG (Germany):

Ralf Sommer<br>
c/o POSTFLEX PFX-854-949<br>
Emsdettener Straße 10<br>
48268 Greven<br>
Germany

E-mail: pulsecontrol.support@gmail.com

---

## Deutsch

Daxut Workbench bringt SQL- und PL/SQL-Entwicklung sowie die tägliche DBA-Arbeit für Oracle Database in Visual Studio Code: Verbindungen, SQL-Editor mit Ergebnistabellen, Objekt-Explorer, PL/SQL-Debugger und -Profiler, Sitzungsüberwachung und Diagnose, alles direkt im Editor.

![SQL-Fenster mit Abfrage auf SALES.ORDERS, darunter die Ergebnistabelle absteigend nach Betrag sortiert und mit aktivem Spaltenfilter auf STATUS](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/sql-window.png)

> Die Oberfläche gibt es auf Deutsch und Englisch. Daxut Workbench folgt der Anzeigesprache von VS Code; die Einstellung `daxutWorkbench.language` wählt eine Sprache ausdrücklich.

### Funktionen

**Verbindungen**

- Verbindungsprofile mit sicherer Kennwortspeicherung, Verbindungsfarben, TNS-Aliasen, Thin- und Thick-Modus, Amazon RDS for Oracle.
- Der Transportstatus (TCPS, Oracle-Net-Verschlüsselung oder unverschlüsselt) wird für jede Verbindung angezeigt; die Einstellung `daxutWorkbench.requireEncryptedTransport` lässt nur verschlüsselte Verbindungen zu.
- Neu verbinden nach einem Verbindungsabbruch und **Connection Diagnostics** mit lokaler Aufzeichnung der Abbrüche.

![Verbindungsdiagnose zu einem aufgezeichneten Verbindungsabbruch (ORA-03113) mit Abgleich des Oracle-Alert-Logs und Feststellungen](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/connection-diagnostics.png)

**SQL-Editor und Ergebnisse**

- Anweisungen und Skripte ausführen, Ergebnisvorschau im Editor, Bind- und Substitutionsvariablen mit Eingabedialogen, Vervollständigung, SQL-Formatierung, Vorlagen und ein lokaler, verschlüsselter SQL-Verlauf.
- Ergebnistabellen mit Sortierung, Spaltenfiltern, verschieb- und verstellbaren Spalten, großen Ergebnissen mit seitenweisem Abruf, Kopieren, Drucken und Export nach CSV und Excel.
- Tabellendaten bearbeiten, mit Prüfung der offenen Änderungen vor dem Commit; Ausführungsplan und Laufzeitplan.

**Objekt-Explorer**

- Schemas und Objekte durchsuchen, Namenssuche, DDL und Abhängigkeiten anzeigen, aus dem Editor zu Definitionen und Verwendungen springen.

![Objekt-Explorer mit Packages und Tabellen des Schemas SALES neben dem Programmfenster mit dem Package-Body ORDER_API](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/object-explorer.png)

**PL/SQL**

- Kompilieren mit Fehlerliste, PL/SQL-Test, Debugger mit Haltepunkten und Überwachungen, Profiler und DBMS_OUTPUT-Puffer.

![PL/SQL-Profiler mit einem gespeicherten Messlauf: Programmeinheiten und zeitintensivste Zeilen in Millisekunden](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/plsql-profiler.png)

**Vergleich**

- Objekte, Schemas und Tabellendaten vergleichen.

**Monitoring und DBA**

- Blockierungen und lange SQL, Top Sessions, Long Ops, Sitzungs-Explorer, ungültige Objekte, SQL-Optimierung und DBA-Werkzeuge für Speicher, Statistiken, Berechtigungen, Sicherungen, Data Guard und das Alert-Log.

![Fenster „Blockierungen & lange SQL“ mit zwei Sperrketten wartender Sitzungen; für die ausgewählte wartende Sitzung zeigt die SQL-Vorschau die blockierte UPDATE-Anweisung](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/blocking.png)

![Sitzungs-Explorer mit Benutzersitzungen der Datenbank; für die ausgewählte Sitzung zeigt die Detailseite das laufende SQL](https://raw.githubusercontent.com/Pulse-Control/daxut-workbench/main/docs/screenshots/session-explorer.png)

**Import und Einstellungen**

- Daten aus CSV- und Excel-Dateien in einem abgeschirmten Prozess importieren.
- Die Workbench-Einstellungen als Datei sichern und übertragen, auf Wunsch mit Kennwort verschlüsselt.

### Erste Schritte

1. Erweiterung installieren und in der Befehlspalette **Daxut: Verbindung hinzufügen** ausführen.
2. Verbinden und **Daxut: Neues SQL-Fenster** öffnen.
3. SQL eingeben und mit **F8** oder **Strg+Enter** ausführen. **F9** zeigt eine Vorschau der aktuellen Abfrage im Editor, **F5** den Ausführungsplan.

Das vollständige Handbuch gibt es auf [Deutsch](https://github.com/Pulse-Control/daxut-workbench/blob/main/docs/handbuch.md) und [Englisch](https://github.com/Pulse-Control/daxut-workbench/blob/main/docs/manual.md).

### Voraussetzungen

- Visual Studio Code 1.96 oder neuer auf dem Desktop (macOS, Windows oder Linux).
- Zugang zu einer Oracle Database. Der Thin-Modus benötigt keinen Oracle Client, der Thick-Modus einen installierten Oracle Client.

### Sicherheit und Datenschutz

- Datenbankkennwörter liegen ausschließlich im Kennwortspeicher von VS Code. Der lokale Workbench-Zustand einschließlich SQL-Entwürfen und Verlauf wird verschlüsselt gespeichert.
- Daxut Workbench verbindet sich direkt mit den konfigurierten Datenbanken. Es werden keine Daten an den Herausgeber oder an Dritte gesendet.
- Exporte der Einstellungen enthalten nie Datenbankkennwörter.
- Die Berechtigungen des Datenbankbenutzers bleiben die Sicherheitsgrenze auf dem Server.

### Lizenz

Daxut Workbench darf kostenlos genutzt werden, privat und geschäftlich. Das Kopieren, Ändern und Weitergeben der Software oder ihres Quellcodes ist nicht gestattet. Die vollständigen Bedingungen stehen in der mitgelieferten Lizenzdatei.

Oracle ist eine eingetragene Marke von Oracle und/oder verbundenen Unternehmen. Daxut Workbench ist ein unabhängiges Projekt und steht in keiner Verbindung zu Oracle.

### Hilfe und Fehlermeldungen

Fragen, Fehlermeldungen und Wünsche: [github.com/Pulse-Control/daxut-workbench/issues](https://github.com/Pulse-Control/daxut-workbench/issues)

### Impressum

Angaben gemäß § 5 DDG:

Ralf Sommer<br>
c/o POSTFLEX PFX-854-949<br>
Emsdettener Straße 10<br>
48268 Greven

E-Mail: pulsecontrol.support@gmail.com
