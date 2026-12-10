# Daxut Workbench – Handbuch

Daxut Workbench bringt SQL- und PL/SQL-Werkzeuge für Oracle Database direkt in VS Code: Verbindungsverwaltung, SQL-Editor mit Ergebnisraster, Objekt-Explorer, PL/SQL-Test, Debugger und Profiler, Vergleiche sowie Monitoring- und DBA-Berichte. Dieses Handbuch beschreibt die Bedienung nach Themen. Befehle der Befehlspalette beginnen mit **Daxut:**.

## Inhalt

- [Erste Schritte](#erste-schritte)
- [Verbindungen](#verbindungen)
- [SQL-Editor](#sql-editor)
- [Ergebnisse](#ergebnisse)
- [Transaktionen](#transaktionen)
- [Objekt-Explorer](#objekt-explorer)
- [PL/SQL](#plsql)
- [Vergleich](#vergleich)
- [Monitoring und DBA](#monitoring-und-dba)
- [Datenimport](#datenimport)
- [Einstellungen sichern und übertragen](#einstellungen-sichern-und-übertragen)
- [Wichtige Einstellungen](#wichtige-einstellungen)
- [Tastaturübersicht](#tastaturübersicht)
- [Sicherheit und Datenschutz](#sicherheit-und-datenschutz)
- [Fehlerbehebung](#fehlerbehebung)

## Erste Schritte

### Voraussetzungen

- VS Code ab Version 1.96 und Oracle Database ab Version 12.2.
- Standardmäßig wird der Thin-Modus von node-oracledb verwendet; ein Oracle Instant Client ist nicht erforderlich.
- Datenbankzugriff ist in nicht vertrauenswürdigen Workspaces deaktiviert.

### Erste Verbindung

1. In der Aktivitätsleiste **Daxut Workbench** öffnen.
2. Über **+** den Verbindungsdialog öffnen. Anzeigename, Verbindungstyp, Benutzer und Passwort eintragen; optional **Verbindung testen**, dann **Speichern**.
3. **Daxut: Verbinden / aktive Verbindung wählen** und anschließend **Daxut: Neues SQL-Fenster** ausführen.

```sql
SELECT employee_id, last_name
FROM demo.employees
WHERE department_id = :department_id;

BEGIN
  DBMS_OUTPUT.PUT_LINE('Hallo aus der Datenbank');
END;
/
```

### Sprache

Über den Sprachknopf im Objekt-Explorer, **Daxut: Sprache auswählen …** oder die Einstellung `daxutWorkbench.language` (`auto`, `de`, `en`) stehen **Automatisch / Deutsch / English** zur Verfügung. Automatisch verwendet bei deutscher VS-Code-Oberfläche Deutsch, sonst Englisch. Eine manuelle Auswahl gilt nach einem Fenster-Reload für alle Workbench-Ansichten und Dialoge. Native VS-Code-Titel folgen der VS-Code-Sprache. Objektnamen, eigener SQL-Text und Oracle-Meldungen werden nicht übersetzt.

### Aufbau: ein Verbindungstab mit Unterfenstern

Alle Fenster einer Verbindung gehören zu **einem VS-Code-Tab** mit dem Verbindungsnamen. Darin liegen Unter-Tabs für SQL-Fenster, Objektquelltexte, Datenansichten, Berichte und Werkzeuge. Wiederholtes Öffnen aktiviert den vorhandenen Tab.

```text
VS-Code-Tabs:   [Entwicklung]                [Test]
Unter-Tabs:     [SQL 1] [SQL 2] [Paket]      [SQL 1] [Daten]
                SQL-Editor                   SQL-Editor
                zugehörige Ergebnisse        zugehörige Ergebnisse
```

- Das Datenbanksymbol vor dem Tabnamen trägt die **Verbindungsfarbe**. Ein vorangestelltes **◉** kennzeichnet offene Datenbankänderungen der Verbindung (z. B. **◉ Entwicklung**); ein Punkt **●** am Unter-Tab kennzeichnet ungespeicherten Quelltext.
- Die **Aktionsleiste** über den Unter-Tabs enthält Verbindungsname und -status, **Commit** und **Rollback** sowie Ausführen, Alles ausführen, Kompilieren, Speichern, Formatieren und Plan für das aktive Fenster. **… / Aktionen für dieses Unterfenster** (auch per Rechtsklick auf die Leiste) öffnet weitere passende Aktionen.
- **Neues Fenster** öffnet ein Menü mit **SQL-Fenster**, **SQL-Konsole**, **Programmfenster**, **Sitzungs-Explorer**, **Ungültige Objekte**, **Blockierungen & lange SQL**, **Connection Diagnostics** und **SQL Traces · gesamte Verbindung**.
- Werkzeuge wie PL/SQL-Profiler, SQL-Optimierung, PL/SQL Test, Laufzeitpläne, Import, Abhängigkeiten und DBA-Übersicht öffnen sich als Unterfenster ihrer Verbindung und behalten beim Wechsel Eingaben und Ergebnisse.
- SQL-, Programm- und Konsolenentwürfe werden lokal gesichert und beim erneuten Öffnen der Verbindung wiederhergestellt. Nach einem Fenster-Reload werden alte Workbench-Tabs geschlossen; Anmeldungen erfolgen erst bei Bedarf erneut.
- Über **Öffnen …** lassen sich Dateien in den Verbindungstab laden. Das **×** eines Unter-Tabs fragt bei ungespeicherten Änderungen nach.

### Laufende Vorgänge

Oberhalb des SQL-Editors zeigt die Workbench, welcher Vorgang die Sitzung gerade belegt und wie lange er läuft – bei Statements mit SQL-Fenster und Startzeile. Auch Hintergrundabfragen (etwa der Aufbau des Objektindex) und Aufrufe in der Kompilierungssitzung sind erkennbar.

Der Fortschrittshinweis unten rechts bietet bei laufenden Ausführungen, Vorschauen und Kompilierungen **Abbrechen**. Die Schaltfläche bezieht sich genau auf die angezeigte Ausführung, auch nach einem Wechsel des Unterfensters.

Dauert ein Aufruf länger als 15 Sekunden (`daxutWorkbench.waitPromptSeconds`, `0` schaltet aus), erscheint ein Dialog mit **Weiter warten** und **Abbrechen**. Eine Monitoring-Sitzung zeigt dabei Wartezustand, einen bekannten Blockierer und – sofern Oracle sie meldet – Long-Ops-Fortschritt mit Restzeitschätzung. Der Hinweis ist keine Deadlock-Diagnose; einen echten Deadlock meldet Oracle als ORA-00060. **Abbrechen** unterbricht den Aufruf, rollt frühere Änderungen aber nicht zurück.

## Verbindungen

### Verbindungsdialog

**Verbindung hinzufügen** und **Verbindung bearbeiten** öffnen dasselbe Formular im Editorbereich mit Verbindungsname, Verbindungstyp, Benutzer, Passwort und den Aktionen **Verbindung testen**, **Speichern** und **Abbrechen**.

- **Verbindung testen** öffnet eine kurzlebige separate Verbindung, führt `SELECT 1 FROM DUAL` aus und schließt sie wieder. Fehler erscheinen im Formular; die Eingaben bleiben erhalten.
- Beim Bearbeiten wird das gespeicherte Passwort nicht ins Formular geladen. Ein leeres Feld behält es bei; ein neuer Wert ersetzt es beim Speichern.
- **Datenbankplattform** bietet **Automatisch erkennen**, **Oracle** und **Amazon RDS for Oracle** (relevant für das Beenden von Sitzungen, siehe [Sitzungs-Explorer](#sitzungs-explorer)).

### TNS-Aliase und tnsnames.ora

1. Verbindungstyp **TNS · Alias aus tnsnames.ora** wählen.
2. **Datei wählen …** anklicken und die vorhandene `tnsnames.ora` auswählen. Die Datei bleibt unverändert.
3. Ein Klick in **TNS-Alias** öffnet alle geladenen Aliase; Tippen filtert, Pfeiltasten und Enter wählen, Escape schließt die Liste. Freie Eingaben sind möglich. **Aliase neu laden** liest Änderungen ein.
4. Benutzer und Passwort eintragen, testen und speichern.

Gespeichert werden Alias und Oracle-Net-Verzeichnis; die Auflösung übernimmt beim Verbinden der Oracle-Treiber (einschließlich mehrzeiliger Deskriptoren und IFILE). Das Verzeichnis wird in dieser Reihenfolge bestimmt: **Verbindung → `daxutWorkbench.tnsAdmin` → `TNS_ADMIN`**. Es muss auf dem Rechner des Extension Hosts erreichbar sein.

**Thin- und Thick-Modus:** Liegt ein Instant Client im Oracle-Net-Verzeichnis oder liegt die `tnsnames.ora` in dessen Unterordner `network/admin`, wird der Client automatisch im Thick-Modus verwendet. `daxutWorkbench.clientLibDir` hat Vorrang. Im Thick-Modus gilt das Oracle-Net-Verzeichnis für das ganze VS-Code-Fenster; ein abweichendes Verzeichnis erfordert ein Neuladen. Wallet-, Proxy-, SYSDBA- und SSH-Tunnel-Konfigurationen haben noch keine eigene Oberfläche.

### Verbindungsauswahl im Objekt-Explorer

- Das **Verbindungs-Dropdown** oberhalb der Schemaauswahl zeigt alle Profile mit Status. Eine Auswahl verbindet, setzt die Hauptverbindung, aktiviert den Verbindungstab und lädt die Objekte. Geöffnete Fenster behalten ihre feste Verbindung.
- In der aufgeklappten Liste stehen je Zeile ein **Stift** (Bearbeiten) und ein **Papierkorb** (Entfernen); beide starten keinen Verbindungsversuch. So lassen sich auch fehlerhafte Profile korrigieren.
- Neben dem Dropdown liegen **Hinzufügen**, **Bearbeiten**, **Verbinden/Trennen** und **Entfernen**. Während einer laufenden Ausführung dieser Verbindung sind die Verwaltungsaktionen gesperrt.
- Verbindungen lassen sich am **Ziehgriff** per Drag-and-drop oder mit **Alt+↑ / Alt+↓** umsortieren. Die Reihenfolge wird gespeichert und in allen Verbindungsauswahlen verwendet; Sortieren verbindet oder trennt nichts.
- Beim Verbinden zeigen Explorer, Fortschrittsmeldung und Statusleiste den aktuellen Schritt.

### Verbindungsfarben und TNS-Regeln

Unter **Verbindungsfarbe** im Verbindungsdialog lässt sich eine **Eigene Farbe** wählen oder **Automatisch über TNS-Regeln** einstellen. Die Farbe erscheint am Verbindungstab, am Verbindungskopf, an der aktiven Unterfenster-Markierung, in der Verbindungsauswahl und neben der Statusanzeige.

**TNS-Farbregeln für alle Verbindungen** im selben Dialog: Regeln mit Muster und Farbe hinzufügen, mit ↑/↓ ordnen oder mit × entfernen. Regeln gelten für alle TNS-Verbindungen und werden in `daxutWorkbench.tnsColorRules` gespeichert.

- Eine eigene Verbindungsfarbe hat Vorrang; sonst gewinnt die erste passende Regel.
- Muster beziehen sich auf den vollständigen TNS-Alias: `*` beliebig viele Zeichen, `?` genau ein Zeichen, ohne Beachtung der Groß-/Kleinschreibung.
- Vorgabe: `*PROD*` Rot, `*DEV*` Blau, `*UAT*` Braun, `*QS*` Gelb. Eine leere Liste deaktiviert die Regeln; ein abschließendes `*` setzt eine Standardfarbe.
- Direkte Connect Strings erhalten nur eine ausdrücklich gewählte Farbe. Farb- und Namensänderungen trennen keine Sitzung.

```json
"daxutWorkbench.tnsColorRules": [
  { "pattern": "*PROD*", "color": "#eb0a0a" },
  { "pattern": "*DEV*", "color": "#0732df" }
]
```

### Transportverschlüsselung

Der Transportstatus erscheint im Verbindungsdialog und in den Tooltips von Verbindungsauswahl und Verbindungstab: **TLS (TCPS)** bzw. **Oracle-Net (AES / SHA-2)** bei bestätigter Verschlüsselung, **unverschlüsselt (TCP)** bei direkter Thin-TCP-Verbindung oder **Verschlüsselung nicht bestätigt**, wenn etwa Rechte für den Nachweis fehlen (das bedeutet nicht automatisch unverschlüsselt).

Im Thick-Modus fragt die Workbench für den Nachweis nach der Anmeldung die Datenbank ab und wartet darauf höchstens 10 Sekunden. Unterbricht diese Prüfung die Sitzung, etwa bei sehr langsamer Verbindung, baut die Workbench die Verbindung einmal ohne Prüfung neu auf; der Status lautet dann **Verschlüsselung nicht bestätigt**.

Mit `daxutWorkbench.requireEncryptedTransport` (Standard `false`) werden nur nachweislich verschlüsselte Verbindungen zugelassen; Thin-TCP wird bereits vor der Anmeldung abgewiesen. Die Regel gilt für neue Verbindungen einschließlich Zusatzsitzungen und Debugger. Ungültige TLS-Zertifikate und abgeschaltete Zertifikatsprüfung sind in beiden Modi Fehler.

### Sitzungen einer Verbindung

Eine Verbindung verwendet mehrere Oracle-Sitzungen mit getrennten Aufgaben:

| Sitzung | Zweck |
| --- | --- |
| SQL-Arbeitssitzung | SQL-Fenster, SQL-Konsole, Tabellenbearbeitung, PL/SQL Test und Import; teilt eine Transaktion |
| Monitoring | Sitzungs-Explorer, Blockierungen, Laufzeitpläne, DBA-Berichte, Wartehinweis (nur lesend) |
| Kompilierung | Kompilieren von Objekten, Ungültige Objekte; DDL-Commits betreffen nicht die Arbeitssitzung |
| Verwaltung | Sitzungen beenden, Trace, eigene Sitzungsaktionen |

Profiler, SQL-Optimierung und Debugger öffnen bei Bedarf eigene Sitzungen. Das Schließen des Verbindungstabs lässt die SQL-Arbeitssitzung bestehen und schließt die übrigen; **Verbindung trennen** beendet alle Sitzungen.

### Verbindungsabbruch und Neu verbinden

Bei einem Abbruch (z. B. `NJS-500`, `DPI-1080`, `ORA-03113`) wird die unbrauchbare Sitzung entfernt und das Profil als **getrennt** angezeigt. Neben der Meldung erscheint **Neu verbinden**; die Schaltfläche stellt dieselbe Verbindung wieder her und bleibt nach einem Fehlversuch nutzbar. SQL wird nicht erneut ausgeführt, Editorentwürfe bleiben erhalten. Bei offenen Änderungen erscheint ein Hinweis, den Transaktionsstand zu prüfen.

Nach einem aufgezeichneten Abbruch erscheint zusätzlich **Diagnose anzeigen**, das **Connection Diagnostics** für genau dieses Profil mit dem betreffenden Abbruch öffnet.

### Connection Diagnostics

Erreichbar über **Neues Fenster → Connection Diagnostics** oder **Daxut: Connection Diagnostics**, auch ohne aktive Sitzung.

- Ein lokales Protokoll erfasst Verbindungsaufbau, Fehlversuche, bewusstes Trennen und erkannte Abbrüche aller verwalteten Sitzungen. Gespeichert werden Zeitpunkte, Kategorie des Arbeitsschritts, Treibermodus, Datenbank-/Instanz-/Sitzungskennungen, Fehlercodes und Transaktionszustand – keine SQL-Texte, Bind-Werte, Passwörter oder rohen Treibermeldungen. Grenze: 200 Ereignisse und 20 Abbrüche über alle Verbindungen.
- Bei nutzbarer Verbindung wird der neueste Abbruch automatisch mit dem Oracle Alert Log abgeglichen (`V$DIAG_ALERT_EXT`, nur über die Monitoring-Sitzung). **Oracle-Alert-Log prüfen** startet einen manuellen Versuch. Angezeigt werden höchstens die 50 neuesten Meldungen im Zeitraum um den Abbruch.
- Der Bericht trennt Feststellungen, Vermutungen und Einschränkungen. Zeitliches Zusammentreffen beweist keine Ursache; eine leere Liste beweist keinen fehlerfreien Server.
- **Bericht exportieren …** schreibt nach Dateiauswahl einen JSON-Bericht einschließlich geladener Oracle-Meldungstexte (können sensible Details enthalten). **Lokale Einträge leeren** entfernt die Aufzeichnungen der Verbindung. Zeiten werden in UTC angezeigt.

### Sitzungskennung in V$SESSION

Workbench-Verbindungen sind in `V$SESSION` erkennbar:

| Feld | Kennung |
| --- | --- |
| `PROGRAM` (Thin-Modus) | `DaxutWorkbench` |
| `MODULE` | `Daxut Workbench / SQL`, `/ Monitoring`, `/ Compiler`, `/ Administration` sowie z. B. `/ Connection Test`, `/ PLSQL Profiler`, `/ SQL Optimization`, `/ Debug Target` |
| `ACTION` | aktueller bzw. letzter Arbeitsschritt, z. B. `SQL: SELECT`, `Grid: UPDATE`, `Import: INSERT` |

Im Thick-Modus bestimmt der Oracle Client `PROGRAM`; `MODULE` und `ACTION` bleiben zuverlässig. Die Angaben werden mit dem nächsten ohnehin nötigen Roundtrip übertragen, ohne zusätzliche SQL-Anweisungen. SQL-Inhalte, Bind-Werte und Objektnamen gehören nicht dazu; `CLIENT_IDENTIFIER` bleibt unverändert.

## SQL-Editor

### SQL-Fenster und seine Seiten

Jedes SQL-Fenster hat die Seiten **SQL-Editor**, **DBMS Output**, **Bind-Rückgaben**, **Meldungen** und **Ausführungsstatistik**. Punkt- und Anzahlhinweise kennzeichnen vorhandene Inhalte.

- **SQL-Editor:** SQL mit den zugehörigen Ergebnissen darunter. Die Trennlinie lässt sich ziehen oder mit Pfeiltasten verschieben.
- **Bind-Rückgaben:** OUT-Werte mit Anweisungsnummer und Variablenname, einschließlich impliziter Ergebnisse.
- **Meldungen:** Fehler, Warnungen und Ausführungshinweise.
- **Ausführungsstatistik:** Laufzeiten, Zeilenwerte und – mit Leserechten auf `V$SESSTAT`/`V$STATNAME` – die Oracle-Sitzungsstatistik der letzten Ausführung.

Der Editor basiert auf CodeMirror mit PL/SQL-Syntax, Undo, Suche (**Ctrl/Cmd+F**), Vervollständigung und Compilerdiagnosen. Jedes Unterfenster behält Text, Cursor, Undo-Verlauf und letzte Ergebnisse beim Wechsel; ein Ergebnis wird auch nach einem Tabwechsel seinem Ursprungsfenster zugeordnet.

### Ausführen

- **F8** oder **Ctrl+Enter** (macOS zusätzlich **Cmd+Enter**) führt die Auswahl oder die Anweisung unter dem Cursor aus; **Ctrl/Cmd+Shift+Enter** das gesamte Skript.
- SQL-Anweisungen werden mit `;` getrennt. PL/SQL-Blöcke, Routinen, Packages, Typen und `WITH FUNCTION` benötigen beim Kombinieren mit weiteren Anweisungen `/` auf einer eigenen Zeile. Kommentare, Anführungszeichen und Q-Quotes werden berücksichtigt.
- Bei einem Datenbank- oder Compilerfehler endet ein Skript; bereits ausgeführte Anweisungen bleiben wirksam.
- `SPOOL`, `@datei.sql` und weitere SQL*Plus-Kommandos werden im SQL-Fenster abgelehnt. **Daxut: SQL*Plus-Terminal öffnen** startet dafür ein lokal installiertes SQL*Plus mit `/nolog` (Anmeldung dort per `CONNECT`).
- Auto-Commit ist ausgeschaltet; siehe [Transaktionen](#transaktionen).

### Lizenzhinweis für Oracle Diagnostics Pack und Tuning Pack

Oracle Diagnostics Pack und Oracle Tuning Pack sind lizenzpflichtige Zusatzpakete der Enterprise Edition. Laut Oracle Licensing Information erfordert bereits der lesende Zugriff auf ihre Views und Pakete eine Lizenz. Die Workbench selbst fragt diese Objekte nicht ab; Sitzungs-Explorer, Ausführungspläne, SQL-Optimierung und DBA-Übersichten verwenden nur Views der Grundlizenz.

Enthält eigenes SQL solche Objekte, erscheint vor dem Ausführen ein Hinweis mit der Liste der gefundenen Objekte. Das gilt für SQL-Fenster, Skripte, Ergebnisvorschauen, SQL-Konsole, große Ergebnisse, den vollständigen Export und den Benchmark der SQL-Optimierung. Erkannt werden:

- **Diagnostics Pack:** `V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_*` (außer `DBA_HIST_SNAPSHOT`, `DBA_HIST_DATABASE_INSTANCE`, `DBA_HIST_SNAP_ERROR`, `DBA_HIST_SEG_STAT`, `DBA_HIST_SEG_STAT_OBJ`, `DBA_HIST_UNDOSTAT`), `DBA_ADDM_*`, `DBMS_WORKLOAD_REPOSITORY`, `DBMS_ADDM`, `DBMS_PERF`, `DBMS_UMF`, `DBMS_AWRHUB`, `DBMS_WORKLOAD_REPLAY.COMPARE_PERIOD_REPORT` sowie die Streams-Views `DBA_STREAMS_TP_PATH_BOTTLENECK` und `DBA_STREAMS_TP_COMPONENT_STAT`.
- **Tuning Pack:** `V$SQL_MONITOR`, `V$SQL_PLAN_MONITOR`, `DBMS_SQLTUNE` (außer den SQL-Tuning-Set-Unterprogrammen, die zur Enterprise Edition gehören), `DBMS_SQL_MONITOR`, `DBMS_AUTO_SQLTUNE`.
- **Je nach Inhalt:** `DBA_ADVISOR_*` und `DBMS_ADVISOR` sind nur für ADDM (Diagnostics) beziehungsweise SQL Tuning Advisor und SQL Access Advisor (Tuning) lizenzpflichtig.
- **Abgeleitet** (gleiche Daten oder Funktion, in der Liste nicht wörtlich genannt): `GV$`- und `V_$`-Varianten, `CDB_HIST_*`, `AWR_ROOT_*`, `AWR_PDB_*`, `AWR_CDB_*`, `WRH$_*`, `DBMS_XPLAN.DISPLAY_AWR` und der Hint `/*+ MONITOR */`.

**Trotzdem ausführen** führt die Anweisung einmal aus. **Lizenz vorhanden – für „…“ nicht mehr fragen** merkt sich die bestätigten Packs für diese Verbindung. **Daxut: Lizenzhinweise für Management Packs zurücksetzen** hebt alle Bestätigungen auf; `daxutWorkbench.managementPackWarning` schaltet den Hinweis ganz ab. Zugriffe über Synonyme, eigene Views oder dynamisches SQL erkennt die Workbench nicht; die Verantwortung für die Lizenzierung liegt beim Lizenznehmer der Datenbank.

### Editorleiste und Statement-Aktionen

Navigation und Statement-Aktionen stehen in **einer Zeile** über dem Editor: Zurück/Vorwärts, Definition/Verwendungen, Statement-Werkzeuge und **Zu Routine / Variable …**. Bei wenig Breite weichen Beschriftungen ihren Symbolen; Tooltips nennen die Tastenkürzel.

Die Statement-Aktionen beziehen sich auf das vollständige Statement an der Cursorposition: **Statement ausführen**, Ausführungsplan, **Bind-Werte bearbeiten**, Ergebnisvorschau und SQL-Vorlage; je nach Statement zusätzlich SQL-Optimierung oder PL/SQL-Profiler und Debugger. Beim Überfahren eines Statements erscheint nach kurzer Ruhepause eine schwebende Symbolleiste mit denselben Aktionen. Das Editor-Kontextmenü bietet Aktionen für Auswahl und aktuelles Statement.

### Ergebnis direkt am Statement

Neben dem unteren Ergebnisbereich lassen sich Ergebnisse direkt unter einem Statement einblenden:

- **F9** oder **Shift+Enter** (nur im internen SQL-Fenster) bzw. **Ergebnis hier** zeigen die Vorschau der SELECT-/WITH-Anweisung unter dem Cursor. Fehlt ein passendes Ergebnis, wird die Anweisung zuerst ausgeführt; geladene Vorschauen werden ohne neue Abfrage ein- und ausgeblendet.
- **Alle als Vorschau ausführen** führt alle Anweisungen des Fensters nacheinander aus und öffnet die Ergebnisse unter den jeweiligen Statements. Ein Fehler stoppt die folgenden Anweisungen.
- Eine farbige Leiste verbindet die Vorschau mit ihrem Statement; die Kopfzeile nennt den Quellbereich (z. B. **Vorschau · Z. 1–6**). Die Höhe lässt sich über den unteren Splitter mit Maus oder Pfeiltasten ändern.
- Die Vorschau bietet eine eigene Leiste mit Einzeldatensatz, Kopieren, Export, Drucken, Suche und Sortierung. Sie arbeitet nur auf dem geladenen Ausschnitt (höchstens 100 Zeilen und 50 Spalten); Bearbeitung und weitere Seiten bleiben im unteren Ergebnisbereich.
- **Statement in neuem SQL-Tab öffnen** in der Vorschau-Kopfzeile übernimmt genau dieses Statement in einen neuen SQL-Tab derselben Verbindung; der Pfeil daneben bietet andere gespeicherte Verbindungen an. Dabei wird nichts ausgeführt.
- Vorschauen bleiben beim Tabwechsel erhalten, werden aber nicht gespeichert. Änderungen an einem Statement entfernen dessen Vorschau.

**F8** zeigt nach der Ausführung das untere Ergebnis und fokussiert es; eine offene Vorschau derselben Anweisung wird dabei geschlossen.

### Ausführungsplan

**F5**, **Ctrl+Shift+E** oder der Planbutton öffnen **Ausführungsplan** mit den Reitern **Geschätzt / Tatsächlich**. Gestartet wird mit EXPLAIN PLAN, ohne das SQL auszuführen (benötigt eine verwendbare `PLAN_TABLE`). Erst „Tatsächlich“ liest vorhandene Cursor und Laufzeitstatistiken über die Monitoring-Verbindung.

Die tatsächliche Ansicht (**Daxut: Tatsächlichen Laufzeitplan anzeigen**) ordnet das Editor-Statement einem Cache-Cursor zu; bei mehreren Treffern erscheint eine Auswahl mit SQL-ID, Child und SQL-Vorschau. SQL-ID und Child lassen sich auch direkt eingeben. Angezeigt werden geschätzte und tatsächliche Zeilen, Starts, Buffer Gets, Disk Reads und `DBMS_XPLAN.DISPLAY_CURSOR` mit ALLSTATS LAST. Die LAST-Werte gehören zum gemeinsamen Child-Cursor und können aus anderen Sitzungen stammen. Bis zu zehn benannte Schnappschüsse lassen sich merken und vergleichen.

Benötigt werden Leserechte auf `V$SQL`, `V$SQL_PLAN`, `V$SQL_PLAN_STATISTICS_ALL`, für die Sitzungswahl `V$SESSION` sowie EXECUTE auf `DBMS_XPLAN`.

### Bind-Variablen

- Ein Klick auf eine unterstrichene Variable wie `:id` öffnet das gemeinsame Bind-Formular mit allen Variablen des Statements. Je Zeile: Richtung (**IN**, **OUT**, **IN OUT**), Datentyp (**Text**, **Zahl**, **Datum/Zeit**), Wert und **NULL übergeben**.
- **Übernehmen** speichert die Angaben für die nächste Ausführung; fehlen beim Ausführen noch Werte, erscheint derselbe Dialog mit **Ausführen**. Alternativ **Daxut: Bind-Variablen bearbeiten** oder das Editor-Kontextmenü.
- Typ und Richtung werden aus Spaltenmetadaten, Literalen und auflösbaren Routinenparametern vorgeschlagen und bleiben änderbar. Datum/Zeit wird als ISO 8601 eingegeben.
- Nach dem Übernehmen zeigt der Editor neben den Binds eine kompakte Vorschau wie `= 42` oder `= NULL`; ein Klick öffnet das Formular.
- In PL/SQL-Blöcken ist für optionale Parameter auflösbarer Routinen **Oracle-Standardwert verwenden** vorbelegt; der ausgeführte Block lässt das Argument dann weg.
- Bestätigte Werte bleiben während der laufenden Datenbanksitzung als Vorbelegung erhalten (auch über Tabwechsel hinweg) und enden beim Trennen oder Neuladen. Erkannte Passwort-Binds werden maskiert.
- REF CURSOR, Records, Collections und benutzerdefinierte Typen haben keinen Eingabedialog.

Bind-Variablen haben eine eigene Farbe, änderbar über `workbench.colorCustomizations` mit dem Schlüssel `daxutWorkbench.bindForeground`.

### Textersetzungen

`&name` und `&&name` werden vor der Ausführung (auch in der SQL-Konsole, beim Ausführungsplan und bei großen Ergebnissen) durch eingegebenen Text ersetzt. Ein Formular zeigt alle Namen und eine Vorschau des ersetzten SQL; **Ersetzen und weiter** bestätigt.

- Beispiel: `SELECT * FROM &schema..&tabelle WHERE id = :id`. Ein Punkt direkt nach dem Namen ist Trennzeichen; `&schema..T` ergibt `APP.T`.
- `\&name` bleibt wörtlich stehen; Kommentare werden nicht ersetzt.
- Ersetzungen sind reiner Text und werden Teil des ausgeführten SQL (auch in Trace und Verlauf). Kein DEFINE/UNDEFINE, keine rekursive Ersetzung. Gemerkte Werte enden beim Trennen oder Neuladen.

### Vervollständigung

- Vorschläge erscheinen automatisch nach kurzer Tipp-Pause, auch an sinnvollen leeren Positionen nach SELECT, FROM, JOIN, WHERE, ON und AND/OR; **Ctrl/Cmd+Leertaste** öffnet sie jederzeit.
- Gruppen: **Spalten**, **Tabellen und Views**, lokale Symbole, Routinen, SQL-Schlüsselwörter, **Vorlagen** sowie nach FROM/JOIN **Benutzer und Schemas**. Templates, lokale Deklarationen und Schlüsselwörter erscheinen sofort; Datenbankvorschläge werden nachgeladen.
- Ausgewertet wird die gesamte aktuelle Abfrage einschließlich des Textes hinter dem Cursor: FROM/JOIN-Quellen mit Aliasqualifizierung, CTEs, Inline-Views, Ausgabealiase, korrelierte Unterabfragen. Nach `SELECT * FROM …` kann der Stern durch einen Spaltennamen ersetzt werden.
- Nach einer gejointen Tabelle und nach **ON** werden vollständige Join-Bedingungen aus Fremdschlüsseln vorgeschlagen; inaktive Constraints sind als **FK inaktiv** bzw. **FK NOVALIDATE** gekennzeichnet. Ohne Fremdschlüssel erscheint die Gruppe **Join nach Spaltennamen · kein FK-Nachweis**. Nichts wird automatisch eingefügt.
- Leerzeilen, `;` und `/` auf eigener Zeile begrenzen den Vorschlagskontext.
- Spaltenmetadaten werden 30 Sekunden je Sitzung zwischengespeichert; **Objekt-Explorer aktualisieren** leert den Cache. Datenbank-Links werden nicht abgefragt.

### Navigation im Code

- **F12** bzw. **Ctrl/Cmd+Klick**: zur Definition (lokale Deklaration, Datenbankobjekt oder Schema). **Shift+F12**: Verwendungen bzw. Quelltexttreffer in `ALL_SOURCE` als filterbare Liste mit **Hinspringen**.
- **Alt+Links/Rechts**: Navigationshistorie. **Ctrl/Cmd+Shift+O** oder **Zu Routine / Variable …**: Sprung zu Funktionen, Prozeduren, Typen, Variablen und Parametern.
- Der Hover zeigt eine Infokarte mit Deklaration, Gültigkeitsbereich, Definition und bis zu vier Verwendungen mit Sprunglinks. Package-Spec und Body werden gemeinsam berücksichtigt.
- Die Definitionsnavigation baut nach dem ersten Objekt-Explorer-Refresh im Hintergrund einen Objektindex auf.
- Die lokale Analyse ist kein vollständiger semantischer Language Server; dynamisches SQL, Synonymketten und Overloads werden nicht vollständig aufgelöst.

### Formatierung und Snippets

**Formatieren** in der Aktionsleiste bzw. **Ctrl/Cmd+Shift+F** formatiert mit Projektionsfeldern untereinander, rechtsbündigen Klausel-Schlüsselwörtern, einzeiligen JOINs mit ON-Bedingung und WHERE-Prädikaten mit führendem AND/OR. Schreibweise und Einrückung: `daxutWorkbench.format.keywordCase`, `daxutWorkbench.format.tabWidth`. Für native SQL-Dateien kann Daxut Workbench als Standardformatierer für `oracle-plsql` gewählt werden. Native Snippets: `oblock`, `oproc`, `ofunc`, `opkg`, `oout`, `ocursor`.

### SQL-Vorlagen

- **Anlegen:** Über **+ Vorlage** am Statement-Ende, das Kontextmenü **Als SQL-Vorlage speichern …** oder **Daxut: Anweisung als SQL-Vorlage speichern …**. In der Ansicht **SQL-Vorlagen** lassen sich erkannte Literale in Bind-Variablen umwandeln (z. B. `status = '99'` → `status = :status`). **Bind-Auswahl neu anwenden** setzt die Aufbereitung erneut um.
- Vor dem Speichern erinnert ein Dialog daran, SQL, Kommentare und Beschreibung auf Passwörter und vertrauliche Daten zu prüfen: **Vorlage speichern** oder **Zur Vorlage zurück**.
- **Verwalten:** **Daxut: SQL-Vorlagen verwalten …** öffnet die Bibliothek mit Name, eindeutigem Kürzel, Beschreibung und SQL. Sie wird lokal im VS-Code-Profil gespeichert und gilt für alle Verbindungen.
- **Verwenden:** Am Anfang einer Anweisung das Kürzel tippen (z. B. `tpl_order_status`) oder **Ctrl+Leertaste**; alternativ **Daxut: SQL-Vorlage einfügen …**. Einfügen führt kein SQL aus.
- **Daxut: Oracle-Objektvorlage öffnen …** öffnet ein bearbeitbares SQL-Gerüst für neue Objekte.

### SQL-Verlauf

Die Ansicht **SQL-Verlauf** in der Daxut-Seitenleiste speichert ausgeführtes SQL einschließlich Literalen und der eingegebenen IN-/IN-OUT-Bind-Werte. Die Aufzeichnung ist standardmäßig eingeschaltet (`daxutWorkbench.recordHistory`, Limit `daxutWorkbench.historyLimit`, Standard 100).

- Ein Klick öffnet das SQL auf der ursprünglichen Verbindung, **ohne es auszuführen**. Gespeicherte Bind-Werte werden bei der nächsten Ausführung zur Bestätigung angeboten.
- Die Titelleiste zeigt **Aufzeichnung an**, **Aufzeichnung aus** oder **Limit 0** und bietet Pausieren/Fortsetzen, Sortierung, Suche und einen Detailschalter (Ausführungsstatus, Verbindung, Zeitpunkt, Anzahl gespeicherter Bind-Werte).
- **Daxut: SQL-Verlauf löschen** entfernt alle Einträge. Ergebniszeilen und OUT-Werte werden nicht gespeichert.
- Der Verlauf ist verschlüsselt gespeichert und vom Einstellungsexport ausgeschlossen.

### SQL-Konsole und SQL*Plus

**Neues Fenster → SQL-Konsole** oder **Daxut: Neue SQL-Konsole** öffnet ein Fenster mit den Seiten **Konsole** und **Skript**.

- **Konsole:** mehrzeilige SQL-/PLSQL-Eingabe; **F8** oder **Ctrl/Cmd+Enter** führt die gesamte Eingabe aus (**Eingabe ausführen**). Das Textprotokoll zeigt die Ausgabe; SELECT-Ergebnisse erscheinen zusätzlich im Ergebnisraster.
- **Skript:** gespeicherter Skriptentwurf; **Skript ausführen** schreibt das Protokoll in die Konsole.
- Unterstützte Client-Befehle: `PROMPT`, `REM`, `EXEC`, `/` (Wiederholen), `CLEAR SCREEN`, `SET ECHO|FEEDBACK|TIMING|SERVEROUTPUT ON|OFF`.
- Die Konsole teilt Sitzung und Commit-Prüfung mit den SQL-Fenstern. Für vollständige SQL*Plus-Kompatibilität **Daxut: SQL*Plus-Terminal öffnen** verwenden (Pfad: `daxutWorkbench.sqlplusPath`).

### DBMS_OUTPUT

Auf der Seite **DBMS Output** eines SQL-Fensters stehen Aktivierung und **Puffer: Unbegrenzt / Begrenzt**. Nur bei begrenztem Puffer erscheint **Puffergröße in Bytes** (2000 bis 1000000). Einstellungen gelten ab der nächsten Ausführung und bleiben mit dem Entwurf erhalten. Globale Vorgaben: `daxutWorkbench.dbmsOutput.enabled` und `daxutWorkbench.dbmsOutput.bufferSize` (`0` = unbegrenzt); sie gelten auch für native SQL-Dateien und neue SQL-Konsolen.

Der Puffer wird nach jeder Anweisung gelesen, auch nach einem Fehler, und zusätzlich im Ausgabekanal **Daxut · DBMS_OUTPUT** gesammelt. Oracle liefert DBMS_OUTPUT erst nach Ende des Aufrufs. In der SQL-Konsole steuert `SET SERVEROUTPUT ON|OFF` die Ausgabe.

### SQL Trace

Die Workbench zeichnet ausgeführte Anweisungen je Verbindung im Arbeitsspeicher auf (Standard 5.000 Einträge / 32 MiB; `daxutWorkbench.sqlTrace.maxEntries`, `daxutWorkbench.sqlTrace.maxMemoryMiB`).

- Im SQL-Fenster unter dem Editor den Reiter **SQL Trace** neben **Ergebnisse** wählen, oder **Daxut: SQL Trace anzeigen**. Die Liste zeigt Zeitpunkt, Status, Laufzeit, Zeilenzahl und Quelle; Details enthalten SQL-Text, Bind-Tabelle mit Ein- und Rückgabewerten und Oracle-Fehler mit Offset. **SQL kopieren** und **Trace leeren** stehen bereit.
- **SQL Traces · gesamte Verbindung** (Menü **Neues Fenster**, **Alle Traces öffnen** oder **Daxut: SQL Traces der gesamten Verbindung**) zeigt alle Fenster der Verbindung mit Textsuche, Filtern für Status, Quelle, Sitzung und Mindestlaufzeit, **Live folgen**, **Details kopieren**, **Als SQL-Fenster öffnen** (ohne Ausführung) und **Gefilterte Traces exportieren** (JSON).
- Passwort-Binds und Passwörter nach `IDENTIFIED BY` werden ausgeblendet; sonstiger SQL-Text einschließlich Literalen bleibt sichtbar. Interne Monitoring- und Metadatenabfragen werden nicht aufgezeichnet.
- **Daxut: SQL Trace löschen** leert den gesamten Puffer. Der serverseitige Oracle-Trace (`DBMS_MONITOR`) ist über den Sitzungs-Explorer erreichbar.

## Ergebnisse

### Ergebnisbereich und Seiten

Ergebnisse erscheinen unter dem SQL-Editor des ausführenden Fensters, mit Laufzeit und Zeilenzahl; Skripte können mehrere Ergebnisreiter haben. Ein Zeilenkopf links zeigt die Zeilennummer, bei bearbeitbaren Ergebnissen zusätzlich einen Stift.

Große SELECT-Ergebnisse werden seitenweise über einen offenen Cursor gelesen. Eine Seite umfasst `daxutWorkbench.maxRows` Zeilen (Standard 1000, höchstens 2.000). **Nächste Seite** liest denselben Cursor weiter, ohne die Abfrage neu auszuführen; **Weitere 200 geladene Zeilen anzeigen** erweitert nur die Darstellung. Ob alle Zeilen oder nur ein Teil geladen sind, ist sichtbar. Commit, Rollback, DDL, PL/SQL-Ausführung und Trennen entwerten offene Cursor.

**Daxut: Große SQL-Ergebnisse öffnen** öffnet eine separate Ansicht mit gekürzten langen Zellen und LOBs.

### Sortierung

Ein Klick auf den Spaltenkopf sortiert. Sind nicht alle Zeilen geladen, fragt die Workbench: **Geladene Zeilen sortieren** (lokal, alle Zeilen der Seite) oder **Gesamtes Ergebnis sortieren**. Letzteres ergänzt bzw. ersetzt das äußere `ORDER BY` im Editor-Statement und führt die Abfrage mit den bisherigen Bind-Werten erneut aus. Bei geändertem oder geschlossenem Quelltext wird abgewiesen; ohne eindeutige SQL-Zuordnung steht nur lokale Sortierung zur Verfügung. Laufende globale Sortierungen sind abbrechbar.

### Suche und Spaltenfilter

- **In geladenen Zeilen suchen …** durchsucht die geladene Seite (in Vorschauen: **In geladenen Vorschauzeilen suchen …**).
- **Abfrage eingrenzen …** öffnet ein Formular mit Spalte, Vergleich und Wert; **Abfrage ausführen** sendet die Bedingungen gebunden an Oracle (bis zu 50, mit AND verknüpft). **Bedingungen zurücksetzen** entfernt sie.
- Das **Trichtersymbol** neben jedem Spaltennamen öffnet den Spaltenfilter. Operatoren richten sich nach dem Datentyp: gleich/ungleich, IN/NOT IN, NULL-Prüfungen; bei Text zusätzlich enthält, enthält nicht, beginnt/endet mit, LIKE/NOT LIKE; bei Zahlen und Zeitwerten Vergleiche und Bereiche, bei Datum „an diesem Tag“. Filter werden mit UND verknüpft und erscheinen oberhalb der Liste.
- Umfang: **Geladene Zeilen** filtert lokal (auch Kopieren, Drucken und Export der geladenen Zeilen berücksichtigen dies); **Gesamtes Ergebnis · Oracle** führt die Abfrage mit zusätzlichen gebundenen Bedingungen ab Seite eins aus. **Ins SQL-Statement übernehmen** (standardmäßig aus) schreibt den Filter ins Editor-Statement.
- Groß-/Kleinschreibung wird berücksichtigt; LIKE verwendet `%` und `_`, Backslash maskiert. Zahlen mit Dezimalpunkt, Datumswerte im ISO-Format eingeben. In UTC angezeigte Werte werden in UTC gefiltert.

### Spalten anordnen

- **Breite:** Rand der Überschrift ziehen; Doppelklick passt an den Inhalt an; Links/Rechts am fokussierten Griff.
- **Reihenfolge:** Spaltenüberschrift per Drag-and-drop verschieben oder **Alt+Shift+Links/Rechts**. Sortierung, Bearbeitung, Kopieren und Export folgen der richtigen Spalte.
- Bei ausgeschriebenen SELECT-Projektionen wird die Reihenfolge direkt im SQL angepasst (einschließlich `ORDER BY`-/`GROUP BY`-Positionen). Bei `SELECT *` bleibt das SQL unverändert und die Anordnung wird lokal gespeichert – bei einer einzelnen Tabelle nach Tabellenname, unabhängig von Verbindung und Schema.
- Zellen sind einzeilig; lange Werte stehen im Tooltip.

### Einzeldatensatz und Zeilendetails

- **Einzeldatensatz anzeigen** zeigt einen Datensatz mit beschrifteten Werten; **← Vorheriger** / **Nächster →** blättern durch die gefilterte und sortierte geladene Liste. **Zur Tabellenansicht wechseln** kehrt zurück.
- Doppelklick auf eine Zelle oder der Stift im Zeilenkopf öffnet **Zeilendetails**; bei bearbeitbaren Tabellen lassen sich dort mehrere Felder gemeinsam mit **Änderungen übernehmen** speichern.
- Enter oder **Zelle bearbeiten …** öffnet den Zelleditor mit Kalender, mehrzeiligem CLOB-Editor und Datei-Import/-Export für BLOBs.

### Auto-Refresh

Bei geeigneten SELECT-Ergebnissen, Tabellenansichten und im Sitzungs-Explorer bietet **Auto-Refresh** **Aus**, 5, 10 oder 30 Sekunden sowie **Benutzerdefiniert** (1 bis 86.400 Sekunden). Wiederholt wird die zuletzt bestätigte Abfrage mit ihren Bind-Werten. Unsichtbare Ansichten, offene Dialoge und beschäftigte Sitzungen pausieren die Aktualisierung; Fehler stoppen sie. DML, DDL, PL/SQL-Blöcke und SELECT FOR UPDATE werden nicht wiederholt. In SELECT aufgerufene Funktionen werden erneut ausgeführt.

### Kopieren, Drucken und Export

- **Kopieren** übernimmt die sichtbaren Werte als TSV (ohne Zeilenköpfe und Aktionen), im Einzeldatensatz nur den aktuellen Datensatz.
- **Drucken** öffnet eine lokale HTML-Druckansicht im Standardbrowser.
- **Export** als CSV, TSV, HTML, XML oder JSON exportiert den geladenen Ausschnitt. CSV entschärft Formelanfänge; JSON bewahrt NULL.
- Bei seitenweise gelesenen Abfragen bieten die CSV-/JSON-Knöpfe **Alle Zeilen** und **Geladene Seite**. Der vollständige Export führt die Abfrage nach Bestätigung mit den ursprünglichen Bind-Werten erneut aus, liest in Blöcken, zeigt Fortschritt und ist abbrechbar. NUMBER-Werte bleiben exakte Dezimaltexte. Gleiches leistet **Daxut: Abfrage vollständig exportieren**.

### Tabellen bearbeiten

**Daxut: Tabellendaten anzeigen / bearbeiten** bzw. **Tabellendaten anzeigen / bearbeiten** im Objektmenü öffnet eine Datenansicht mit **Neu laden**, **Vorherige Zeilen** / weiteren Zeilen, **Abfrage eingrenzen …**, **Neue Zeile …** und **Zeile löschen**.

Eindeutige SELECT-Abfragen auf eine reguläre Tabelle bieten dieselben Aktionen direkt im SQL-Ergebnis – für `SELECT *`, `t.*` und direkte Spalten mit Aliasen, WHERE und ORDER BY, z. B. `SELECT o.id AS key, o.name FROM app.orders o WHERE o.id >= :minimum ORDER BY key`. Joins, DISTINCT, Aggregationen, Views, Synonyme und Remote-Tabellen bleiben schreibgeschützt.

- Unterstützt: CHAR/VARCHAR2/NCHAR/NVARCHAR2, NUMBER/FLOAT/BINARY_FLOAT/BINARY_DOUBLE, DATE/TIMESTAMP, RAW, CLOB/NCLOB, BLOB.
- Beim Einfügen hat jede Spalte **Standardwert**, **Wert** oder **NULL**; Standardwert lässt die Spalte aus dem INSERT weg.
- Updates prüfen ROWID und den zuvor gelesenen Wert, damit zwischenzeitliche Änderungen nicht überschrieben werden.
- Geänderte Werte sind bis Commit/Rollback farbig markiert (**Verändert – noch nicht committed**).
- Zellen mit bekannten Fremdschlüsseln zeigen nach kurzem Verweilen eine Vorschau des übergeordneten Datensatzes; **Datensatz öffnen** öffnet die verknüpfte Tabelle. **Verknüpfte Datensätze** im Zeilenmenü bündelt Eltern- und Kindtabellen.
- Änderungen bleiben bis **Commit oder Rollback** offen; danach zum Weiterbearbeiten neu laden. IOTs, externe Tabellen und Tabellen ohne nutzbare ROWID werden nicht unterstützt.

## Transaktionen

- Auto-Commit ist ausgeschaltet. **Commit** und **Rollback** in der Aktionsleiste sowie **Daxut: Commit prüfen und ausführen** und **Daxut: Rollback** wirken auf die gesamte SQL-Arbeitssitzung, einschließlich aller Fenster derselben Verbindung.
- Bei offenen Änderungen sind Commit grün und Rollback rot hervorgehoben; der Verbindungstab zeigt **◉**.
- **Commit prüfen …** öffnet vor dem Commit eine Übersicht der erfassten Änderungen: DML mit Zielobjekt, Zeilenzahl, SQL und Bind-Werten, Rasteränderungen mit Vorher-/Nachher-Wert sowie PL/SQL-Aufrufe als nicht vollständig auflösbare Vorgänge. Erst **Jetzt committen** sendet den Commit. **Rollback prüfen** funktioniert entsprechend mit **Jetzt zurückrollen**.
- Die Prüfung greift auch bei `COMMIT`/`ROLLBACK` in Skripten und der SQL-Konsole. Savepoints und `ROLLBACK TO` werden berücksichtigt.
- Vor DDL mit möglichem implizitem Commit erscheint immer **Achtung: DDL kann Änderungen committen**. Erst **DDL ausführen (impliziter Commit)** sendet die Anweisung. Oracle kann offene Änderungen bereits vor der DDL committen, auch wenn diese fehlschlägt.
- Kompilierungen laufen in einer eigenen Sitzung; deren DDL-Commits bestätigen keine offenen Änderungen der Arbeitssitzung.
- Das Änderungsprotokoll ist clientseitig (höchstens 500 Einträge, nur im Arbeitsspeicher) und kein vollständiger Serververgleich: autonome Transaktionen, interne Commits und Triggerwirkungen werden nicht vollständig erfasst.
- Beim regulären Trennen wird eine offene Transaktion nach Bestätigung zurückgerollt. Ein Neuladen des Fensters beendet Sitzungen mit Rollback – offene Transaktionen vorher bewusst abschließen.

## Objekt-Explorer

### Aufbau

**Daxut: Objekt-Explorer öffnen** blendet die Ansicht ein. Von oben nach unten: Verbindungsauswahl, Symbol- und Filterzeile, **Schema**-Auswahl und der Objektbaum.

- **Schema** öffnet eine durchsuchbare Liste mit dem angemeldeten Benutzer, **Alle sichtbaren Schemas** und den übrigen Schemas. Die Auswahl wird je Verbindung gemerkt und ändert weder Anmeldung noch `CURRENT_SCHEMA`.
- Die **Objektsuche** über dem Baum sucht Objektnamen in den Datenbankmetadaten des gewählten Schemas, auch in nicht aufgeklappten Kategorien. Doppelklick/Enter öffnet das Objekt, Pfeil rechts die Details.
- Das Filtersymbol öffnet **Namensvergleich** (Enthält / Beginnt mit / Stimmt überein), **Status**, **Quelltext enthält** und Erstellungs-/Änderungszeitraum. Der Radiergummi bzw. **Suche zurücksetzen** leert Suche und Kriterien.
- Im Baum: **Favorites** (falls vorhanden), **Recent objects**, **PL/SQL** (Functions, Procedures, Packages, Types, Triggers), Tables, Views, Materialized views, Sequences, Synonyms, Indexes, DBMS Scheduler und weitere Objektarten. Tabellen haben Unterordner für Spalten, Schlüssel, Constraints, Indizes, Trigger, Referenzen und Berechtigungen.
- Package und Package Body sowie Type und Type Body stehen unter einem gemeinsamen Knoten mit **Spezifikation** und **Implementierung**. Funktionen und Prozeduren stehen unter **Methods**, Parameter direkt unter der Routine. Private Deklarationen des Bodys werden aus dem Quelltext gelesen.
- Symbole kennzeichnen Objektarten; Fehler werden am Objektsymbol markiert. Neben den Rubriken stehen bekannte Anzahlen (bei abgeschnittenem Ergebnis z. B. `500+`; Limit `daxutWorkbench.objectLimit`).

### Aktualisierung

Aufgeklappte Knoten werden im Hintergrund geprüft, standardmäßig 60 Sekunden nach dem vorherigen Lauf (`daxutWorkbench.objectExplorer.autoRefresh`, `daxutWorkbench.objectExplorer.autoRefreshInterval`, 5 bis 86400 Sekunden). Laufende Datenbankarbeit verschiebt den Lauf; Auswahl, Scrollposition und aufgeklappte Knoten bleiben erhalten. **Refresh** bzw. **Daxut: Objekt-Explorer: Objektliste und Metadaten neu laden** liest sofort neu.

### Sortierung und Ordner

- Das **Sortiersymbol** bietet Name A–Z, Name Z–A, **Eigene Reihenfolge der Hauptrubriken** und **Standardreihenfolge**.
- Hauptrubriken lassen sich am Griff per Drag-and-drop oder mit **Alt+↑ / Alt+↓** verschieben; die Reihenfolge wird gespeichert.
- Der Ordnerbutton wechselt zwischen **Alle Ordner zuklappen** und **Alle Ordner aufklappen**.
- **Kopieren** bzw. **Ctrl/Cmd+C** kopiert den qualifizierten Objektnamen.

### Kontextmenü und Quelltext

Per Rechtsklick stehen u. a. Quelltext öffnen, **DDL öffnen**, Beschreibung, Tabellendaten, Kompilieren, Abhängigkeiten, DDL-Export, Vergleich, Aufrufvorlagen, PL/SQL Test und Favoriten zur Verfügung. Bei Packages und Types: **Beide öffnen**, **Spezifikation öffnen**, **Implementierung öffnen**.

- Objektquelltexte öffnen als bearbeitbare Unter-Tabs. **Speichern unter …** speichert den Editorinhalt lokal; **Datenbankstand exportieren …** liest die Definition erneut aus der Datenbank. Erst **Daxut: Editor kompilieren** oder die SQL-Ausführung überträgt DDL.
- Geladener Quelltext enthält den qualifizierten Schema- und Objektnamen. Compilerfehler erscheinen direkt im Editor.
- Quellen sind `ALL_SOURCE` und bei Bedarf `DBMS_METADATA.GET_DDL`. Fehlen DDL-Rechte (ORA-31603), wird eine aus Dictionary-Metadaten rekonstruierte Definition ausdrücklich als solche gekennzeichnet. Wrapped PL/SQL ist nicht lesbar.
- **Programmfenster** (**Neues Fenster → Programmfenster** oder **Daxut: Neues Programmfenster**) ist ein leerer PL/SQL-Editor zum Laden, Bearbeiten, Speichern und **Kompilieren** von Dateien.
- **Dateizeilen:** Bei geladenen Dateien zeigt eine zweite Nummernspalte rechts die Dateizeile. **Quelldatei für Zeilennummern zuordnen** verbindet einen Datenbank-Body mit einer lokalen Quelldatei, damit Fehlerzeilen der Datei zugeordnet werden können.
- **Daxut: Datenbankquelltexte durchsuchen** öffnet Treffer an der passenden Zeile.

### Abhängigkeiten

**Daxut: Abhängigkeiten über mehrere Ebenen anzeigen** öffnet einen Baum mit **Verwendet** und **Wird verwendet von**. Tiefe 1 bis 20 (Vorgabe 8), bis zu 200 Kinder je Zweig und 2.000 Knoten insgesamt. Zyklen beenden nur den betreffenden Pfad; Datenbank-Links werden nicht weiterverfolgt. Grundlage ist `ALL_DEPENDENCIES`; dynamisches SQL kann fehlen. Filter und JSON-Export beziehen sich auf die geladenen Ebenen.

### Objektfavoriten

Die Ansicht **Objektfavoriten** bietet eigene Gruppen. **Zu Favoriten hinzufügen** im Objektmenü oder **Daxut: Objekt zu Favoriten hinzufügen** legt Objekte ab; Umbenennen, Verschieben und Entfernen funktionieren auch ohne Verbindung. Der Ast **Favorites** im Objekt-Explorer zeigt dieselben Einträge. Gespeichert werden nur Objektidentität, Namen und ein Hash des Verbindungsziels; beim Öffnen werden Verbindung und Objekt geprüft. Grenzen: 100 Gruppen, 2.000 Favoriten.

## PL/SQL

### Kompilieren

**Kompilieren** bzw. **Daxut: Editor kompilieren** überträgt den Quelltext; **Daxut: Objekt neu kompilieren** und **Daxut: Ungültige Schemaobjekte kompilieren** stehen zusätzlich bereit. Kompilierungen laufen in der separaten Kompilierungssitzung. Diese übernimmt keine uncommitteten Daten der Arbeitssitzung und kann auf deren Sperren warten.

### Ungültige Objekte

**Ungültige Objekte** (**Neues Fenster → Ungültige Objekte** oder **Daxut: Ungültige Objekte öffnen**) zeigt alle sichtbaren ungültigen Objekte des gewählten Schemabereichs einschließlich Views und darunter die Compilerfehler der Auswahl.

- **Quelltext öffnen** und **Zur Fehlerstelle** springen zum Objekt bzw. zur gemeldeten Zeile und Spalte in Spezifikation oder Implementierung.
- **Alle ungültigen Objekte im Schema kompilieren** bzw. **Alle ungültigen Objekte in sichtbaren Schemas kompilieren …** berücksichtigt Abhängigkeiten (Spezifikation vor Implementierung, auch schemaübergreifend) und bestätigt vorher den Umfang.
- Ctrl/Cmd+Klick markiert mehrere Einträge. Das Kontextmenü enthält u. a. Kompilieren mit Debug-Informationen, Conditional Compilation Flags, Abhängigkeiten, DDL-Export und Vergleich.

### PL/SQL Test

Im Objekt-Explorer eine Prozedur, Funktion oder Package-Routine wählen und **PL/SQL Test öffnen …** (bzw. **Daxut: PL/SQL Test öffnen**). Bei Bedarf den Overload wählen und **Ausführen**.

- Unterstützt: skalare Text-, Zahl-, Datums-, Boolean-, RAW- und CLOB-Parameter (IN, OUT, IN OUT), Funktionsrückgaben und OUT-REF-CURSOR. Records, Collections und IN-REF-CURSOR werden mit Erklärung abgelehnt. Optionale Parameter lassen sich mit **Oracle-Standardwert verwenden** auslassen.
- Angezeigt werden Rückgabewerte, Cursor-Ergebnisse, Laufzeit und DBMS_OUTPUT.
- **Parametersatz speichern** speichert Eingaben lokal; vertrauliche Werte werden ausgelassen.
- Tests laufen in der SQL-Arbeitssitzung ohne automatischen Commit. Interne Commits der Routine bleiben wirksam.

### PL/SQL-Debugger

Start über **Daxut: PL/SQL-Debugger starten …**, die Statement-Aktion oder VS Codes Ansicht **Ausführen und Debuggen**. Im SQL-Editor genau einen anonymen BEGIN-/DECLARE-Block markieren, der gespeicherte Routinen aufruft.

- **Daxut: Debug-Quelltext öffnen** zeigt den Datenbankstand einer Routine zum Setzen von Breakpoints. **Daxut: Mit Debug-Informationen kompilieren** kompiliert das Objekt ausdrücklich in der Kompilierungssitzung.
- Unterstützt: Breakpoints, Einzelschritte, Aufrufstack, lokale Variablen und Watch (Namen, Record-Felder, numerische Collection-Indizes). Bedingte Breakpoints, Logpoints und Variablenänderungen werden nicht unterstützt.
- Der Debugger verwendet Oracle `DBMS_DEBUG` mit zwei eigenen Sitzungen (Ziel und Steuerung) und optional einer dritten, rein lesenden Beobachterverbindung. Offene Änderungen werden am Ende zurückgerollt.
- Benötigt: EXECUTE auf `DBMS_DEBUG`, `DEBUG CONNECT SESSION`, passende DEBUG-/EXECUTE-Rechte und Debug-Informationen am Programm. Ziel- und Steuersitzung müssen dieselbe RAC-Instanz verwenden.
- **Schutz vor Kompilieren:** Vor erkannten PL/SQL-Änderungen und Kompilierungen beendet die Workbench alle eigenen Debugger und wartet, bis deren Verbindungen geschlossen sind. Der Beobachter beendet den Debugger, wenn externe Library-Cache-Blockierungen oder Änderungen bekannter Debugobjekte erkannt werden.

### PL/SQL-Profiler

**Daxut: PL/SQL-Profiler öffnen** oder die Statement-Aktion an einem anonymen Block öffnet den Profiler mit den Bereichen **Neuen Messlauf starten**, **Programmeinheiten** und **Zeitintensivste Zeilen**.

- **Block ausführen und messen** führt den Block über `DBMS_PROFILER` in einer eigenen Sitzung aus. Offene Änderungen des Blocks werden vor dem Speichern der Messdaten zurückgerollt; eigene Commits des Codes bleiben wirksam.
- Angezeigt werden gespeicherte Messläufe, Einheiten, Zeilenausführungen und Zeiten in Millisekunden, die bis zu 100 zeitintensivsten Zeilen und der aktuelle Quelltext. JSON-Export ist möglich.
- Voraussetzung sind die Tabellen `PLSQL_PROFILER_RUNS`, `PLSQL_PROFILER_UNITS`, `PLSQL_PROFILER_DATA`, die Sequence `PLSQL_PROFILER_RUNNUMBER` und EXECUTE auf `DBMS_PROFILER`.
- **Einrichtungsskript prüfen …** öffnet ein prüfbares PL/SQL-Skript, das nur fehlende eigene Profiler-Objekte anlegt und bestehende Messdaten erhält. Es wird nicht automatisch ausgeführt und verweigert die Ausführung bei offener Transaktion. Eine allgemeine Fassung liegt als `sql/setup-profiler.sql` bei.

## Vergleich

### Objektdefinition vergleichen

**Daxut: Objektdefinition vergleichen …** öffnet einen lesbaren Vergleich als Unter-Tab der Ausgangsverbindung. Bei Packages und Types kann gezielt die **Spezifikation** verglichen werden.

### Schemas vergleichen

**Daxut: Schemas vergleichen …** vergleicht ausgewählte Objekttypen zwischen zwei Verbindungen oder zwei Schemas derselben Verbindung. Die Liste zeigt gleiche, abweichende, fehlende und nur im Ziel vorhandene Objekte sowie Lesefehler; Doppelklick öffnet einen DDL-Diff mit **Quelle** und **Ziel**.

- **Abgleichsskript für dieses Objekt öffnen …** bzw. **Abgleichsskript für alle Unterschiede öffnen …** erzeugt einen bearbeitbaren SQL-Entwurf im SQL-Fenster der Zielverbindung. Ausgeführt wird erst durch den Benutzer.
- Programmquelltexte werden als CREATE OR REPLACE ausgegeben, strukturelle Änderungen über `DBMS_METADATA_DIFF`. Zusätzliche Zielobjekte bleiben standardmäßig erhalten; DROP-Anweisungen erfordern eine ausdrückliche Auswahl.
- DDL kann beim Ausführen implizit committen und Daten entfernen – Skripte vorher prüfen.

### Tabellendaten vergleichen

**Daxut: Tabellendaten vergleichen** (Objektmenü von Tabellen oder Befehlspalette): Zielverbindung, -schema und -tabelle wählen, Schlüsselspalten festlegen (Primärschlüssel vorausgewählt), optional eine WHERE-Bedingung für beide Seiten.

- Spalten und Datentypen müssen übereinstimmen; doppelte Schlüssel oder überschrittene Zeilenlimits brechen ab.
- Die Ergebnisliste zeigt benötigte INSERTs, UPDATEs und DELETEs; ein Zeilendiff zeigt beide Datensätze.
- Abgleichsskripte öffnen in der Zielverbindung, enthalten **keinen automatischen Commit** und prüfen den vorher gelesenen Zielstand. DELETEs werden nur auf ausdrückliche Auswahl erzeugt.

## Monitoring und DBA

Alle Monitoring-Ansichten verwenden die separate Monitoring-Sitzung und bleiben während laufender SQL-Ausführungen nutzbar.

### Blockierungen & lange SQL

**Neues Fenster → Blockierungen & lange SQL** oder **Daxut: Blockierungen & lange SQL öffnen**.

- **Blockierungen** zeigt aktuelle Warteketten: blockierende und wartende Sitzungen mit Instanz/SID/Serial#, Benutzer, Warteereignis, Wartezeit, SQL-ID, Rechner und Modul. Nicht sichtbare Blockierer werden markiert; zyklische Momentaufnahmen sind kein Deadlock-Nachweis.
- **Lange SQL** zeigt aktive SQL-Ausführungen ab einer einstellbaren Mindestlaufzeit (Standard 30 Sekunden). Die Dauer enthält Wartezeit und ist keine CPU-Zeit.
- Manuelle Aktualisierung oder Auto-Refresh (5/10/30/60 Sekunden). Für die gewählte Sitzung steht eine SQL-Vorschau (bis 1.000 Zeichen) bereit, die als Entwurf in ein SQL-Fenster übernommen werden kann.
- Gelesen werden `GV$SESSION` und `GV$SQL`, bei fehlenden Rechten mit Hinweis `V$SESSION`/`V$SQL`.

### Sitzungs-Explorer

**Sitzungs-Explorer** (Symbol Person mit Lupe, **Neues Fenster → Sitzungs-Explorer** oder **Daxut: Sitzungs-Explorer öffnen**) zeigt oben die Sitzungsliste und unten die Detailreiter **Sitzung**, **SQL**, **Waits**, **Locks**, **Statistics**, **Long Ops**, **I/O**, **Offene Cursor**, **Verwendete Objekte** und **Undo / Transaktion**.

- Filter für Benutzer-, aktive, eigene und alle Sitzungen sowie **Top Sessions** und **Mit laufenden Long Ops**; Sortierung, Textsuche und Auto-Refresh.
- Rechtsklick auf eine Sitzung: **Sitzung beenden …**, **Sitzung sofort beenden …**, SQL Trace ein/aus, Aktualisieren, Kopieren, Drucken und Export (CSV/TSV/HTML/XML/JSON). Detailzeilen bieten zusätzlich eine Einzeldatensatzansicht.
- **Sitzungen beenden:** Bei Oracle wird `ALTER SYSTEM KILL SESSION` verwendet, bei Amazon RDS for Oracle `rdsadmin.rdsadmin_util.kill`. Die Plattform folgt der Verbindungseinstellung **Datenbankplattform** (Standard: automatische Erkennung). Vor jedem Beenden werden Zielbenutzer, SID, SERIAL#, Instanz, Plattform und Kommando angezeigt; die Zielsitzung wird unmittelbar vorher erneut geprüft. Die eigene Monitoring-/Verwaltungssitzung kann nicht beendet werden.
- Beenden und Trace verwenden die Verwaltungssitzung und benötigen ALTER SYSTEM bzw. EXECUTE auf `DBMS_MONITOR`.
- Grundlage der Liste ist `V$SESSION`; fehlende Rechte für einzelne Reiter erscheinen nur dort.

**Top Sessions** zeigt die größten Verbraucher unter den Benutzersitzungen. **Messgröße**: CPU-Zeit (Sekunden), logische/physische Reads und Writes (Blöcke), Redo oder PGA-Speicher (Bytes). **Zuwachs seit letzter Messung** vergleicht zwei Messungen (**Neu messen**, Aktualisierung oder Auto-Refresh), **Gesamt seit Sitzungsanmeldung** ordnet nach Sitzungssummen. PGA ist immer ein **Aktueller Wert**. Benötigt `V$SESSTAT` und `V$STATNAME`.

**Long Ops** zeigt die von Oracle gemeldeten Arbeitsschritte mit Fortschrittsbalken, Arbeit, Laufzeit und **Geschätzte Restzeit (s)**. **Nur laufende Arbeitsschritte** bzw. **Alle Arbeitsschritte dieser Sitzung** wählen den Umfang. Nur instrumentierte Operationen erscheinen; die Restzeit gilt für den Arbeitsschritt, nicht für den gesamten Aufruf. Benötigt `V$SESSION_LONGOPS`.

Weitere Reiter und ihre zusätzlichen Leserechte:

| Reiter | Inhalt | Views |
| --- | --- | --- |
| I/O | Zähler seit Sitzungsanmeldung | `V$SESS_IO` |
| Offene Cursor | SQL-ID, Cursortyp, SQL-Kurztext, **Zuletzt ausgeführt** (enthält auch zwischengespeicherte Cursor) | `V$OPEN_CURSOR` |
| Verwendete Objekte | aktuell im Library Cache gehaltene Objekte, keine Zugriffshistorie | `V$ACCESS` |
| Undo / Transaktion | aktive Transaktion, Undo-Segment, Undo-Blöcke und -Records | `V$TRANSACTION`, `V$ROLLNAME` |

**Sitzungs-Explorer anpassen …** verwaltet **Sitzungslisten**, **Detailansichten** und **Aktionen**: Einträge hinzufügen, entfernen, verschieben und eigenes SQL hinterlegen. Eine JSON-Expertenansicht steht zusätzlich bereit. Listen verwenden den Monitoring-Kontext (`:username`, `:sid`, `:inst_id`), Details und Aktionen die Spalten der gewählten Sitzung (z. B. `:sid`, `:serial`). Eigene Aktionen werden vor der Ausführung mit ihrem SQL bestätigt und laufen über die Verwaltungsverbindung; deren offene Änderungen haben eigene Commit-/Rollback-Menüpunkte. Die Konfiguration gilt für alle Verbindungen.

### SQL-Optimierung

**Daxut: SQL-Optimierung öffnen** oder die Statement-Aktion an einer SELECT-Abfrage übernimmt die Abfrage als bearbeitbare Eingabe; Öffnen führt nichts aus.

- Vergleich mit einer eigenen Variante oder einer erzeugten ALL_ROWS-, FIRST_ROWS(100)- bzw. NO_PARALLEL-Hint-Variante. Beide müssen dieselben Bind-Namen verwenden.
- **Geschätzte Pläne vergleichen** nutzt EXPLAIN PLAN und `DBMS_XPLAN` in einer eigenen Sitzung und zeigt Planschritte, Kosten, Zeilenzahlen, Prädikate und Prüfhinweise. Optimizer-Kosten sind relative Schätzwerte, keine Laufzeit.
- **Benchmark ausführen** führt Original und Variante nach Bestätigung tatsächlich aus (1 bis 5 Wiederholungen, wechselnde Reihenfolge, Read-only-Snapshot) und zeigt **Gemessene SELECT-Läufe** und **Median Client-Gesamtzeit (ms)**. Ergebnisse werden über Prüfsummen verglichen; nicht vergleichbare Läufe werden so bezeichnet.
- **Variante im SQL-Fenster öffnen** übernimmt den Text ohne Ausführung. Der JSON-Bericht enthält keine Bind-Werte.

### DBA-Übersicht

**DBA-Übersicht** (Datenbankknopf im Verbindungstab oder **Daxut: DBA-Übersicht öffnen**) bündelt lesende Berichte; die Bereiche sind auch als eigene **Daxut: DBA: …**-Befehle verfügbar. Die Berichte verändern keine Objekte, starten keine Backups und vergeben keine Rechte.

| Bereich | Inhalt |
| --- | --- |
| Speicherübersicht | Tablespaces, Datafiles, Tempfiles, TEMP-Nutzung und Fast Recovery Area |
| RMAN-Backups | Jobs im Zeitraum, letzte fehlerfreie Sicherung je Typ, laufende/auffällige Operationen |
| Objektnutzung | letzte beobachtete Aktivität, Datenquellen, Abhängigkeiten, Prüfkandidaten |
| Optimizer-Statistiken | fehlende, veraltete und gesperrte Statistiken |
| Alert-Log | Meldungen nach Zeitraum, Typ und Suchtext/ORA-Code |
| Berechtigungsanalyse | direkte und rollenvermittelte Grants, Rollenpfade, PUBLIC |
| Data Guard | Rolle, Transport-/Apply-Lag, Archivziele und Meldungen |

- Filter gehören zum jeweiligen Bereich; nach Änderung **Neu laden**. Ergebnisse sind je Abschnitt begrenzt (höchstens 5.000 Zeilen); die Suche filtert nur geladene Zeilen. **Bericht als JSON …** exportiert den geladenen Stand.
- **Statistik-Skript vorbereiten** öffnet ein prüfbares `DBMS_STATS.GATHER_TABLE_STATS`-Skript für die gewählte Tabelle, ohne es auszuführen.
- Rechtefehler erscheinen am betroffenen Abschnitt. Alle Berichte sind Momentaufnahmen und ersetzen keinen Restoretest oder vollständige Betriebsüberwachung.

**Objektnutzung / Aufräumkandidaten** (auch **Daxut: Objektnutzung / Aufräumkandidaten**) filtert nach Schema, Objekttyp und Rückblick (Standard 90 Tage). Quellen sind u. a. `DBA_OBJECTS`, `DBA_INDEX_USAGE`, der SQL-Cache, `UNIFIED_AUDIT_TRAIL`, `DBA_TAB_MODIFICATIONS` und `DBA_DEPENDENCIES` (jeweils mit ALL-Fallback). **Nutzung unbekannt** und **Letzter Nachweis vor Zeitraum** sind ausschließlich Prüfkandidaten – Cache-Verdrängung, Auditregeln und seltene Läufe begrenzen die Aussage. Es gibt keine Löschaktion.

### Weitere Werkzeuge

- **Daxut: Datenbankberichte:** ungültige Objekte, Compilerfehler, Schemaübersicht, Tabellenstatistiken, eigene Berechtigungen und Sitzungen; eigene SELECT-Berichte aus SQL-Dateien.
- **Daxut: Scheduler-Jobs:** lesende Übersicht über Jobs und Jobläufe.
- **Daxut: Aufrufvorlage für Routine erstellen:** erzeugt aus `ALL_ARGUMENTS` ein bearbeitbares Aufrufskript.
- **Daxut: Werkzeuge öffnen** und **Daxut: Hilfe und Funktionsumfang** bieten Übersichten über die Funktionen.

## Datenimport

**Daxut: CSV-/Excel-Daten importieren** oder die Tabellenaktion im Objekt-Explorer öffnet nach Dateiwahl eine Vorschau mit Zielspaltenzuordnung.

- Formate: UTF-8-CSV/TSV (BOM, Quotes, mehrzeilige Felder, Trennzeichenwahl) und XLSX mit Blattwahl. Alte XLS-Dateien und Formelzellen werden abgelehnt.
- Grenzen: 16 MiB Datei, 64 MiB entpacktes XLSX, 20.000 Datenzeilen, 256 Quellspalten, 250.000 Zellen.
- Pro Zielspalte: eine Quellspalte, immer NULL oder der Spaltenstandard. Leere Werte, NULL-Kennzeichen, Dezimaltrennzeichen und Datumsformat (ISO/deutsch) sind einstellbar. Unterstützt sind skalare Text-, Zahl-, Datums- und RAW-Spalten; LOBs und Zeitzonentypen nicht.
- **Zuordnung und alle Zeilen prüfen** validiert den gesamten Import vor dem ersten INSERT und zeigt Fehler mit Quellzeile und Zielspalte.
- **Jetzt importieren** schreibt Batch-INSERTs in die SQL-Arbeitssitzung – ohne automatischen Commit und ohne Upsert. Bei Fehler oder Abbruch wird zum Import-Savepoint zurückgerollt; vorherige offene Änderungen bleiben bestehen.
- XLSX-Dateien werden in einem abgeschirmten Prozess mit Speicher- und Zeitlimit gelesen, ohne Netzwerk- und Schreibzugriff. Auf macOS kommt eine Betriebssystem-Sandbox hinzu; ist diese nicht verfügbar, wird XLSX mit Fehlermeldung abgewiesen (CSV/TSV bleibt nutzbar).

## Einstellungen sichern und übertragen

Über Befehlspalette, Werkzeugmenü oder das Überlaufmenü des Objekt-Explorers:

- **Daxut: Workbench-Einstellungen: Bereiche und Dateiformat für eine Sicherung auswählen …** (Export)
- **Daxut: Workbench-Einstellungen: Sicherungsdatei auswählen und Übernahme prüfen …** (Import)
- **Daxut: Workbench-Einstellungen: Zustand vor dem letzten Import prüfen und wiederherstellen …** (Rücknahme)

**Export:** Auswählbare Bereiche sind u. a. Verbindungsprofile samt Farben und Reihenfolge, Workbench-Konfiguration, Explorer-Filter und -Sortierung, Spaltenanordnungen und -breiten, Ansichtspräferenzen, SQL-Vorlagen, gespeicherte Parametersätze, Favoriten und eigene Sitzungsabfragen. Offene Entwürfe des aktuellen Arbeitsbereichs sind optional. Nicht gesichert werden Ergebnisdaten, Sitzungen, Transaktionen, Bind-Werte, Trace-Puffer und der SQL-Verlauf.

- **JSON** speichert lesbar; die **verschlüsselte Sicherung** schützt die Datei mit einem eigenen Sicherungskennwort (mindestens acht Zeichen, AES-256-GCM mit scrypt).
- **Datenbankkennwörter werden in keiner Variante exportiert** und müssen auf dem Zielrechner eingegeben werden.

**Import:** Die Datei wird zuerst vollständig geprüft. **Zusammenführen** (vorhandene Einstellungen haben Vorrang) oder ausgewählte Bereiche ersetzen. Eine Vorschau zeigt Eintragszahlen und konkrete Änderungen. Pfade eines anderen Betriebssystems werden zur Anpassung angeboten. Vor dem Übernehmen wird automatisch eine verschlüsselte lokale Sicherung angelegt (die fünf jüngsten bleiben erhalten). Importierte Profile werden weder verbunden noch ausgeführt.

## Wichtige Einstellungen

| Einstellung | Standard | Bedeutung |
| --- | --- | --- |
| `daxutWorkbench.language` | `auto` | Sprache der Workbench-Ansichten (`auto`, `de`, `en`) |
| `daxutWorkbench.maxRows` | 1000 | Seitengröße normaler SQL-Ergebnisse (höchstens 2.000) und Zeilenlimit anderer Ansichten |
| `daxutWorkbench.objectLimit` | 500 | Objekte je Explorer-Kategorie |
| `daxutWorkbench.objectExplorer.autoRefresh` | `true` | Hintergrundaktualisierung des Objekt-Explorers |
| `daxutWorkbench.objectExplorer.autoRefreshInterval` | 60 | Wartezeit in Sekunden (5–86400) |
| `daxutWorkbench.recordHistory` | `true` | SQL-Verlauf aufzeichnen |
| `daxutWorkbench.historyLimit` | 100 | Maximale Verlaufseinträge (0 speichert nichts) |
| `daxutWorkbench.dbmsOutput.enabled` | `true` | DBMS_OUTPUT aktivieren |
| `daxutWorkbench.dbmsOutput.bufferSize` | 0 | Puffergröße in Bytes, 0 = unbegrenzt |
| `daxutWorkbench.waitPromptSeconds` | 15 | Wartehinweis nach Sekunden, 0 = aus |
| `daxutWorkbench.callTimeout` | 0 | Zeitlimit je Netzwerkaufruf in ms, 0 = unbegrenzt |
| `daxutWorkbench.tnsAdmin` | leer | Standardverzeichnis mit `tnsnames.ora` |
| `daxutWorkbench.clientLibDir` | leer | Instant-Client-Pfad für den Thick-Modus |
| `daxutWorkbench.sqlplusPath` | `sqlplus` | Pfad zu SQL*Plus |
| `daxutWorkbench.tnsColorRules` | vier Regeln | Farbregeln für TNS-Aliase |
| `daxutWorkbench.sqlTrace.maxEntries` | 5000 | Trace-Einträge je Verbindung (100–20000) |
| `daxutWorkbench.sqlTrace.maxMemoryMiB` | 32 | Trace-Speicher je Verbindung (1–128) |
| `daxutWorkbench.managementPackWarning` | `true` | Hinweis vor SQL auf lizenzpflichtige Objekte des Diagnostics Pack oder Tuning Pack |
| `daxutWorkbench.requireEncryptedTransport` | `false` | Nur verschlüsselte Verbindungen zulassen |
| `daxutWorkbench.format.keywordCase` | `upper` | Schreibweise der Schlüsselwörter beim Formatieren |
| `daxutWorkbench.format.tabWidth` | 2 | Einrückungsbreite beim Formatieren |

## Tastaturübersicht

**Ctrl** bezeichnet auch auf macOS die Control-Taste; **Cmd** die Command-Taste.

| Aktion | macOS | Windows/Linux | Geltungsbereich |
| --- | --- | --- | --- |
| Auswahl oder Anweisung ausführen | F8, Ctrl+Enter, Cmd+Enter | F8, Ctrl+Enter | Workbench-SQL-Editor und SQL-/PLSQL-Dateien |
| Ganzes Skript ausführen | Cmd+Shift+Enter | Ctrl+Shift+Enter | Workbench-SQL-Editor und SQL-/PLSQL-Dateien |
| Geschätzter Ausführungsplan | F5, Ctrl+Shift+E | F5, Ctrl+Shift+E | Workbench-Editoren und SQL-/PLSQL-Dateien |
| Ergebnisvorschau am Statement | F9, Shift+Enter | F9, Shift+Enter | nur internes SQL-Fenster, auch aus der Ergebnisansicht |
| Als Datei speichern | Cmd+S | Ctrl+S | Workbench-Editor |
| Formatieren | Cmd+Shift+F | Ctrl+Shift+F | Workbench-Editor |
| Suchen im Editor | Cmd+F | Ctrl+F | Workbench-Editor |
| Vorschläge öffnen | Ctrl+Leertaste | Ctrl+Leertaste | Workbench-Editoren, SQL-Konsole |
| Zur Definition | F12, Cmd+Klick | F12, Ctrl+Klick | Workbench-Editor |
| Verwendungen | Shift+F12 | Shift+F12 | Workbench-Editor |
| Symbolauswahl | Cmd+Shift+O | Ctrl+Shift+O | Workbench-Editor |
| Navigation zurück/vorwärts | Alt+Links/Rechts | Alt+Links/Rechts | Workbench-Editor |
| Spalte verschieben | Alt+Shift+Links/Rechts | Alt+Shift+Links/Rechts | Ergebnisraster (fokussierte Überschrift) |
| Verbindung/Hauptrubrik verschieben | Alt+↑/↓ | Alt+↑/↓ | Objekt-Explorer |
| Kontextmenü an Detailzeilen | Shift+F10 | Shift+F10 | Sitzungs-Explorer |

- **SQL-/PLSQL-Dateien:** Die Kürzel gelten nur bei Editorfokus und den Sprachkennungen `sql` oder `oracle-plsql`. Dort überlagern sie VS-Code-Standardbelegungen (F8 nächster Fehler, F5 Debuggen, unter Windows/Linux Ctrl+Shift+E Explorer). Native Daxut-Befehle lassen sich über die VS-Code-Tastenkombinationen anpassen.
- **Workbench-Fenster:** Der eingebettete Editor hat eine eigene Belegung, die von VS-Code-Tastenkombinationen nicht verändert wird.
- **SQL-Konsole:** F8 bzw. Ctrl/Cmd+Enter führen die gesamte Eingabe bzw. auf der Seite **Skript** das gesamte Skript aus.
- Menüs lassen sich mit Pfeiltasten, Pos1/Ende und Escape bedienen; Escape gibt den Fokus an den Auslöser zurück.

## Sicherheit und Datenschutz

- **Kennwörter** liegen im VS Code SecretStorage, Verbindungsdaten ohne Kennwort im lokalen Benutzerspeicher. Kennwörter werden nicht exportiert.
- **Lokaler Zustand** (SQL-Entwürfe, Verlauf, Verbindungsmetadaten, Diagnoseprotokoll) wird mit AES-256-GCM verschlüsselt; der Schlüssel liegt im SecretStorage und wird nicht synchronisiert. Das schützt gespeicherte Dateien, nicht den laufenden VS-Code-Prozess.
- **SQL-Verlauf** enthält ausgeführtes SQL samt eingegebenen Bind-Werten, auch vertraulich markierte. Bei Bedarf Aufzeichnung pausieren oder **Daxut: SQL-Verlauf löschen**.
- **Maskierung:** Trace, Bind-Dialoge, Commit-Vorschau und Einstellungsexport erkennen Passwort-, Secret- und Token-Namen und blenden Werte aus. Beliebige vertrauliche Freitexte und Literale sind nicht zuverlässig erkennbar.
- **Druckansichten** werden mit privaten Dateirechten angelegt und nach kurzer Zeit entfernt.
- **Server-Grenzen:** Die Rechte des Datenbankbenutzers bleiben die maßgebliche Sicherheitsgrenze. PL/SQL-interne Commits kann der Client nicht verhindern.
- Die Erweiterung enthält **keine Telemetrie** und sendet keinen SQL-Code an KI-Anbieter.
- Lizenzen der enthaltenen Fremdkomponenten liegen dem Paket in `THIRD_PARTY_NOTICES.txt` bei.

## Fehlerbehebung

- **Verbindungsabbruch (`ORA-03113`, `NJS-500`, `DPI-1080`):** **Neu verbinden** verwenden und anschließend den Transaktionsstand prüfen. **Diagnose anzeigen** bzw. **Connection Diagnostics** zeigen Abbruchdetails und passende Alert-Log-Meldungen. Wiederholte Abbrüche zusätzlich anhand von Server- und Netzwerkprotokollen untersuchen.
- **Lange laufende Aufrufe:** Im Wartehinweis **Weiter warten** oder **Abbrechen** wählen. `daxutWorkbench.callTimeout` ist standardmäßig unbegrenzt; der Verbindungsaufbau verwendet ohne gesetztes Zeitlimit 60 Sekunden.
- **Thick-Modus / Instant Client:** Die Bibliothek muss zu Plattform und Architektur des Extension Hosts passen (`libclntsh.dylib`, `oci.dll`, `libclntsh.so`). Wurde der Treiber im Fenster bereits im Thin-Modus verwendet, **Developer: Reload Window** ausführen und die Verbindung zuerst testen oder öffnen. Unter Linux muss der Client vor dem Start von VS Code im Bibliothekssuchpfad liegen (z. B. über `ldconfig`).
- **Verbindung wird wegen Transport abgewiesen:** Bei aktivem `daxutWorkbench.requireEncryptedTransport` TCPS oder Oracle-Net-Verschlüsselung konfigurieren; für den Nachweis muss die eigene Sitzung in `V$SESSION_CONNECT_INFO` lesbar sein.
- **ORA-31603 beim Öffnen einer Definition:** Fehlende DDL-Metadatenrechte; die Workbench zeigt dann eine gekennzeichnete rekonstruierte Definition. DDL-Export und Schemaabgleich benötigen die Originaldefinition.
- **Ausführungsplan schlägt fehl:** Eine verwendbare `PLAN_TABLE` ist erforderlich. Ältere `PLAN_TABLE`-Strukturen werden unterstützt; fehlende Zusatzspalten erscheinen als Einschränkung.
- **Fehlende Leserechte in Monitoring- oder DBA-Ansichten:** Die Meldung erscheint in der betroffenen Ansicht bzw. im Abschnitt; andere Bereiche bleiben nutzbar. Benötigte Views sind in den jeweiligen Abschnitten genannt.
- **Profiler meldet fehlende Tabellen:** **Einrichtungsskript prüfen …** öffnen, prüfen und ausführen.
- **DBMS_OUTPUT erscheint erst am Ende:** Oracle liefert die Ausgabe erst nach Abschluss des Datenbankaufrufs.
- **Sprachwechsel wirkt nicht:** Nach **Daxut: Sprache auswählen …** das Fenster neu laden.

---

Oracle ist eine eingetragene Marke von Oracle und/oder seinen verbundenen Unternehmen. Daxut Workbench ist ein unabhängiges Projekt und steht in keiner Verbindung zu Oracle; es wird von Oracle weder unterstützt noch empfohlen.
