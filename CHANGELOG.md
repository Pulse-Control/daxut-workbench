# Changelog

Release notes are maintained in German. / Die Versionshinweise werden auf Deutsch gepflegt.

## 0.71.8 – 03.12.2026

- Vorbereitung der Veröffentlichung im Visual Studio Marketplace: Herausgeber `PulseControl`, Marketplace-Beschreibung, Schlagwörter, Icon, Verweise auf das öffentliche Projekt-Repository für Fragen und Fehlermeldungen.
- README als Marketplace-Seite auf Englisch und Deutsch mit Support und Impressum; vollständiges Handbuch in beiden Sprachen im öffentlichen Repository.
- Neue Lizenz als Endbenutzer-Lizenzvertrag (wie AIO Bridge): kostenlose Nutzung privat und geschäftlich; Kopieren, Ändern und Weitergeben der Software oder ihres Quellcodes nicht gestattet. Fremdkomponenten behalten ihre eigenen Lizenzen.
- Englische Oberfläche vervollständigt: Fenster **Blockierungen & lange SQL** (Tabtitel, Spalten, Rollen, Status und Uhrzeiten), Umschalter **Listenansicht/Detailansicht**, Platzhalter und Symbolarten der Gliederung im Programmfenster.
- Ergebnistabellen bieten für die Zeilennummernspalte auch auf Englisch keinen Sortierknopf mehr an; Tooltip der Spaltensortierung vollständig übersetzt.
- Der Knopf **Speichern unter …** im Programmfenster überlappt nicht mehr das folgende Symbol.
- Datumswerte im Sitzungs-Explorer erscheinen in lesbarer lokaler Form statt als ISO-Zeichenkette; Zeitpunkte in **Connection Diagnostics** als „JJJJ-MM-TT hh:mm:ss UTC“.
- Überschrift des Verbindungsdialogs zeigt den Produktnamen.
- Interne Kompatibilitätshelfer für frühere Vorabversionen entfernt. Einstellungen und Verbindungen aus Vorabversionen lassen sich weiterhin über die Sicherung der Workbench-Einstellungen (**Daxut: Workbench-Einstellungen: …**) übernehmen.

## 0.71.7 – 26.11.2026

- Nach dem Wiederverbinden den letzten Verbindungsabbruch über ein Diagnosesymbol mit Tooltip neben dem Verbindungsstatus öffnen. Die separate Zeile für die Diagnose entfällt. Bei einem aktuellen Verbindungsabbruch steht die beschriftete Aktion neben **Neu verbinden**.

## 0.71.6 – 26.11.2026

- Über dem SQL-Editor den laufenden Vorgang und seine bisherige Dauer anzeigen. SQL-Aufrufe zeigen nach Möglichkeit Quellfenster und Zeile. Metadatenabfragen wie der Objektindex sowie parallele Aufrufe der separaten Kompilierungssitzung bleiben erkennbar.
- Die Aktivitätsanzeige verschwindet nach Abschluss, Fehler oder Abbruch. Ein wegen belegter Sitzung abgewiesener Start kann nach Ende des laufenden Vorgangs erneut ausgelöst werden.

## 0.71.5 – 18.11.2026

- Gemeinsame Spaltenfilter mit Trichtersymbol, datentypabhängigen Operatoren, einzeln erfassten IN-Werten und entfernbaren aktiven Filtern in SQL-Ergebnissen, Tabellenansichten, großen Ergebnissen und lokalen Inline-Vorschauen.
- Zwischen geladenen Zeilen und Oracle-Abfrage unterscheiden. Optionale SQL-Übernahme standardmäßig aus, gebundene Ausführung mit bisherigen Parametern ab Seite eins. Bestehende Bedingungen, Sortierung, Quellenanker und geeignete ROWIDs erhalten; unsichere SQL-Zuordnungen zurückweisen.
- Präzise NUMBER-Vergleiche, Kalender-/Zeitzonenprüfung und explizite UTC-Semantik; LIKE-Maskierung und NULL-Semantik berücksichtigen. Kopieren, Drucken und geladene Exporte beachten lokale Spaltenfilter.
- Globale Filter mit gezieltem Abbruch und gekennzeichnetem Fehlerstand; veraltete Dialoge beim Neuladen schließen. Große Ergebnisse behalten begrenzte Cursor-/LOB-Vorschauen. Filterwerte nicht in Anzeigepräferenzen persistieren.

## 0.71.4 – 18.11.2026

- Im SQL-Ergebnisfenster zwischen vollständig geladenem Ergebnis und Teilausschnitt unterscheiden, einschließlich letzter Seite und geschlossener Teilcursor. Bei unvollständigen Ergebnissen vor dem Spaltensortieren lokale oder globale Sortierung wählen.
- Globale Sortierung ändert das äußere ORDER BY des exakt zugehörigen Editor-Statements und führt die Abfrage mit bisherigen Bind-Werten ab Seite eins erneut aus. Innere Sortierungen, weitere Statements, Tabellenfilter und Spaltenzuordnungen erhalten; geänderte/geschlossene Quellen und ausgetauschte Sitzungen abweisen.
- Sortierumfang und Richtung sichtbar anzeigen, Fortschritt und gezielten Abbruch anbieten. Frühere Ergebnisstände nach Fehler/Abbruch kennzeichnen. Anzeige weiterer geladener Zeilen klarer beschriften.

## 0.71.3 – 18.11.2026

- „Diagnose anzeigen“ mit Symbol neben „Neu verbinden“ ergänzen. Öffnet die vorhandene Connection-Diagnostics-Ansicht für das ursprüngliche Verbindungsprofil und wählt den letzten zugehörigen Abbruch der SQL-Sitzung aus. Neuere Monitoring-Abbrüche ändern das Ziel nicht.
- Bereits geöffnete Diagnoseansichten wiederverwenden; explizites Öffnen wählt den gewünschten Vorfall, Hintergrundaktualisierungen erhalten die manuelle Auswahl. Gelöschte oder fremden Profilen zugeordnete Vorfälle werden zurückgewiesen.
- Diagnose-Link auch nach Wiederverbinden erhalten und nach Löschen der Aufzeichnungen ausblenden. Beide Schaltflächen passen sich schmalen Fenstern an.

## 0.71.2 – 18.11.2026

- Nach erkanntem Oracle-Verbindungsabbruch „Neu verbinden“ mit Symbol direkt neben der Meldung anbieten. Dasselbe Profil wiederherstellen, parallele Klicks zusammenführen, fehlgeschlagene Versuche erneut ermöglichen und kein SQL automatisch wiederholen.
- Im Fortschrittshinweis unten rechts eine tastaturbedienbare Abbrechen-Schaltfläche mit Stoppsymbol ergänzen. Sie ist auf die noch laufende SQL-/Skript-/Vorschau-/Compiler-Ausführung gebunden; ein Fensterwechsel ändert das Ziel nicht. Veraltete Abbruchanforderungen werden verworfen.
- Statement-Schaltflächen und Inline-Vorschauen in denselben Fortschrittshinweis aufnehmen.

## 0.71.1 – 18.11.2026

- Synchronisierung des SQL-Editors korrigiert: Änderungen mit identischem Ergebnistext erhöhen die lokale Versionsnummer nicht mehr. Dadurch werden folgende echte Änderungen, etwa ein ergänztes Semikolon oder eine gelöschte Textzeile, nicht wegen einer künstlichen Versionsabweichung abgewiesen.
- F8/Ausführen überträgt den sichtbaren Text samt Version und Auswahl. Bei abweichendem Erweiterungsstand keine Ausführung des alten SQL. Grenzen zweier SELECTs mit nachfolgender separater Textzeile gezielt geprüft.

- SQL-Vorschau führt das ursprüngliche SELECT direkt aus; der Umbau für bearbeitbare Tabellenraster entfällt bei „Ergebnis hier“/F9.
- Normale SQL-Ausführung fällt bei ORA-00907/ORA-00933 mit Fehlerposition in der intern erweiterten Tabellenabfrage auf das Original-Statement zurück. Das Ergebnis bleibt dann schreibgeschützt. Abbruch-, Transport- und Abruffehler werden nicht wiederholt; Fehler des Original-Statements bleiben sichtbar.
- Fehler beim Laden einer Vorschau zusätzlich direkt im Arbeitsfenster anzeigen; fehlende/Null-Fehlerpositionen nicht auf eine künstliche Editorposition verschieben.

## 0.71.0 – 18.11.2026

- Objekt-Explorer aktualisiert aufgeklappte Knoten im sichtbaren Explorer im Hintergrund. Standardmäßig aktiviert; über `objectExplorer.autoRefresh` abschaltbar. Die Wartezeit ist mit `objectExplorer.autoRefreshInterval` einstellbar (Standard 60 Sekunden) und beginnt nach Abschluss des vorherigen Laufs beziehungsweise der letzten Datenbankabfrage. Laufende SQL-Arbeit hat Vorrang, Hintergrundzyklen überlappen nicht.
- Anzahlen für Hauptgruppen aus einer gemeinsamen Metadatenabfrage sowie Zähler geladener Rubriken ergänzt; abgeschnittene Listen zeigen ein Pluszeichen. Packages und Types werden als Familien gezählt.
- Beim erneuten Aufklappen frisch abfragen, bestehende Inhalte währenddessen erhalten. Hintergrundänderungen werden anhand stabiler Knotenschlüssel übernommen; Auswahl, Scrollposition und weiterhin gültige Unterknoten bleiben bestehen.

## 0.70.12 – 18.11.2026

- Objekt-Explorer mit passenden SVG-Symbolen für sämtliche Objektgruppen und Unterknoten: unter anderem Tabellen/Views, Package- und Type-Spezifikation/Implementierung, Funktionen/Prozeduren, Scheduler, Spalten, Schlüssel, Parameter/Rückgabewerte, Deklarationen und Berechtigungen.
- Favoriten, zuletzt verwendete Objekte, Referenzrichtungen und Hinweise sind visuell erkennbar. Fehlerstatus bleibt als separates Abzeichen sichtbar; Symbole und Farben folgen dem VS-Code-Farbthema.

## 0.70.11 – 17.11.2026

- Noch nicht paketierte Navigationskorrekturen aufgenommen: Definition und Verwendungen ordnen den Cursor auch direkt neben einem Bezeichner oder am Trenner zwischen Schema und Objekt dem passenden Namen zu. Die reine Verfügbarkeitsprüfung verschiebt den Cursor nicht.
- Datenbank-Verwendungssuche übernimmt denselben aufgelösten Bezeichner wie ihre Schaltfläche; die Suche startet damit auch neben dem Namen zuverlässig. Bind-Variablen, Kommentare, Literale und SQL-Schlüsselwörter bleiben ausgeschlossen.
- Paketversion, Laufzeitbundles und aktuelle lokale Installationshinweise gemeinsam aktualisiert. Die weiteren Voraussetzungen für eine öffentliche Veröffentlichung bleiben separat offen.

## 0.70.10 – 17.11.2026

- SQL Trace erfasst nun auch interne `Session.query()`-Abfragen sowie direkte SQL-Aufrufe auf instrumentierten Nebenverbindungen (`execute`/`executeMany`). Explizit protokollierte Statements bleiben einzeln; doppelte Einträge werden vermieden.


## 0.70.9 – 17.11.2026

- Source-Matches-Abfragen werden gezielt im SQL Trace mit Kandidaten- beziehungsweise Quelltextphase, Statement, Status und Zeilenzahl aufgezeichnet. Andere Metadatenabfragen bleiben unverändert ungefiltert.


## 0.70.8 – 17.11.2026

- Sourcetreffer berücksichtigen alle Quelltypen aus `ALL_SOURCE`, einschließlich `JAVA SOURCE`; das exakte Token- und Kommentar-/Literalfilter bleibt erhalten.

## 0.70.7 – 17.11.2026

- Der vollständige Objektindex startet erst nach dem ersten Objektbrowser- und Schema-Refresh. Dadurch konkurriert er beim Verbinden nicht mit dem Aufbau des Baums.
- Unnötige Sortierung der vollständigen `ALL_OBJECTS`-Menge beim Indexaufbau entfernt.

## 0.70.6 – 17.11.2026

- Datenbank-Sourcetreffer ermitteln Kandidaten über eine direkte `ALL_SOURCE`-Abfrage und laden anschließend den vollständigen Quelltext der Kandidatenobjekte. Damit bleiben Treffer über den Oracle-Treiberpfad erhalten und werden weiterhin exakt tokenbasiert gefiltert.

## 0.70.5 – 17.11.2026

- Verbindungsfortschritt endet mit dem Aufbau der Sitzung; das anschließende Anzeigen/Aktualisieren des Objektbrowsers hält „Verbinden“ nicht mehr offen.
- Die Definitionsschaltfläche bleibt während des stillen Hintergrundindex-Aufbaus aktiv. F12 prüft Objekt oder Schema bis zur Indexbereitschaft gezielt direkt in `ALL_OBJECTS` beziehungsweise `ALL_USERS`.

## 0.70.4 – 17.11.2026

- Datenbank-Verwendungstreffer gleichen vollständige Bezeichner-Tokens statt Teilzeichenketten ab. Präfixähnliche Namen, Kommentare und SQL-/PLSQL-Literale werden ausgeschlossen.
- Hover-Vorschau und vollständige Shift+F12-Suche filtern vor dem Trefferlimit; mehrzeilige Kommentare werden über den gesamten Quelltext eines Objekts erkannt.

## 0.70.3 – 17.11.2026

- Schema-Namen werden zusätzlich aus `ALL_USERS` in den Sitzungscache aufgenommen. F12 auf einem sichtbaren Schemanamen öffnet den Objektbrowser mit diesem Schema ausgewählt.
- Objekt- und Schemaindex werden gemeinsam asynchron geladen; die SQL-Sitzung bleibt unverändert.

## 0.70.2 – 17.11.2026

- Definition prüft Namen über einen asynchron aufgebauten Index aller in `ALL_OBJECTS` sichtbaren Schemaobjekte. Der Index lädt pro Verbindung im Hintergrund und wartet bei laufender Datenbankarbeit; Cursorprüfungen lösen danach keine Einzelabfragen aus.
- Package-Member und gleichnamige Schemaobjekte bleiben unterscheidbar. Der Index umfasst auch Sequenzen, Synonyme sowie Package-/Type-Bodies.

## 0.70.1 – 17.11.2026

- Zusätzliche feste Statement-Zeile entfernt. Statement-Aktionen und Navigation (Pfeile, Definition/Verwendungen, Routinen-/Variablenauswahl) stehen in einer kompakten gemeinsamen Zeile.
- Navigationssymbole mit vollständigen Tooltips; bei geringer Breite reduzierte Textbeschriftungen und einzeilige, bei Bedarf horizontal scrollbar bleibende Leiste. Bestehende Statement-Aktionen beim Überfahren des SQL-Texts und im Kontextmenü bleiben verfügbar.

## 0.70.0 – 17.11.2026

- Ausführungsplan vereint Geschätzt/Tatsächlich in einer Ansicht pro Verbindung. F5 öffnet die Schätzung; Cursor und Laufzeitwerte werden erst auf Anforderung gelesen. SQL-Bezug, getrennte Datenstände, Rechte-/Cache-Hinweise sowie Schnappschüsse und Vergleiche bleiben sichtbar.
- Dauerhafte Statement-Leiste mit Zeilenbezug, passenden Symbolen und erklärenden Tooltips. SQL-Optimierung beziehungsweise PL/SQL-Werkzeuge kontextabhängig; Editor-Kontextmenü priorisiert Statement-Aktionen. Das obere Drei-Punkte-Menü konzentriert sich auf Fenster-/Objekt- und Verbindungsaktionen.
- Statementbezogene Aufrufe an SQL-Text, Position und Verbindung gebunden; neue SQL-Bezüge verwerfen nicht zugehörige Pläne. Keine automatische SQL-Ausführung beim Wechsel der Planreiter. Deutsch/Englisch ergänzt.

## 0.69.2 – 16.11.2026

- SQL-Verlauf: Details erscheinen als standardmäßig aufgeklappte Unterzeilen für Ausführungsstatus, Verbindung, Zeitpunkt und Anzahl gespeicherter Bind-Werte. Sie werden nicht mehr hinter langen Verbindungsnamen abgeschnitten.
- Die Ansichtsüberschrift zeigt „Kompakt“ oder „Details“ zusammen mit dem Aufzeichnungsstatus, auch bei leerem Verlauf. Sprachtexte und erklärenden Tooltip deutsch/englisch ergänzt.
- Anzeigepräferenz bleibt gespeichert; SQL, Bind-Inhalte und Aufzeichnungseinstellung bleiben erhalten.

## 0.69.1 – 16.11.2026

- Historienschalter und weitere native Werkzeugleistenaktionen konkret beschrieben: Status und Anzahl gespeicherter Bind-Werte beziehungsweise Objekttyp und Schema-/Objektname statt unbestimmter Zusatzdetails.
- Gemeinsame Tooltip-Zuordnung auf Deutsch und Englisch korrigiert; kontextbezogene Speicher-/Suchaktionen, dynamische Tabs und Untermenüs sowie Schemaauswahl präzisiert. Exportbuttons beschreiben ihre Auswahl und den Umfang der geladenen Daten; englische Exportmenüs verwenden vollständige Übersetzungsvorlagen.
- Browser-Modulerkennung gegen gleichnamige DOM-Elemente abgesichert; dadurch starten Listen- und Tooltip-Hilfe auch in der DBA-Ansicht korrekt. Verlaufsspeicherung, SQL, Verbindungen und Datenbankaktionen unverändert.
- Projektweiter Tooltip-Audit mit zweisprachigen statischen Prüfungen, dynamischen Kontrollen, nativen Ansichten und Historienschalter-Regression ergänzt. Keine Screenshots und keine Live-Datenbank.

## 0.69.0 – 16.11.2026

- Validierung: 1.124 automatisierte Tests und 20 isolierte native Hostfälle erfolgreich. Testtreiber auf aktuelle Beschriftungen, Untermenüs, simulierte Transportoptionen, sichtbare Toolbartexte und echtes Browser-Neuladen abgestimmt. Keine Live-Datenbank und keine Screenshots.

- Freigabekorrektur: Dynamische CodeMirror-Styles übernehmen die CSP-Kennung der Webview. Editor- und Vergleichslayout bleiben bei aktiver Sicherheitsrichtlinie korrekt; native Layoutprüfung ergänzt.

- Eigene Dokumentation auf den Funktionsumfang der Erweiterung ausgerichtet; Produktvergleiche, externe Produktreferenzen und entsprechenden Quellcodekommentar entfernt. Frühere Dokumentation und alte Hauptpakete außerhalb des Repositorys gesichert; Fremdlizenzen erhalten. Keine funktionalen Änderungen.


- T06: DBA-Berichte mit ergänzten englischen Überschriften, Filter-/Status-/Fehlertexten und eigenen Bewertungen. Symbole für Laden, Abbruch, Export und SQL-Vorschau; Abrufstatus ausdrücklich in lokaler Rechnerzeit mit Zeitzone. Übersetzte Darstellung und Suche getrennt von Originalschlüsseln/-zeilen; Oracle-Texte, Datenbankzeitbasis, SQL und Berichtslogik erhalten.

- T05: „Geschätzte Pläne vergleichen“ und ausdrückliche Client-Gesamtzeiten im Benchmarkbericht; Hinweis auf relative Optimizer-Kosten. Fünf Aktionssymbole, fehlende englische Status-/Fortschritts-/Hinweistexte und korrekter Status nicht vergleichbarer Benchmarks ergänzt. Sprachgerechte Zeiten mit unveränderten numerischen Sortierwerten; Hint-/Benchmark-/Bestätigungs-/Transaktionslogik erhalten.

- T04: Fehlende englische Spaltentitel für I/O, Cursor, gehaltene Objekte und Undo ergänzt. Sitzungszähler seit Anmeldung, aktueller Cursor-/Library-Cache-Bestand und I/O der aktiven Transaktion klar erläutert; Cursorzeit als letzte Ausführung bezeichnet. Fachbegriffe, Symbole, SQL, Messwerte, Spaltenkennungen und Sitzungs-/RAC-Prüfungen erhalten.

- T03: Long Ops mit „Nur laufende Arbeitsschritte / Alle Arbeitsschritte dieser Sitzung“, Filtersymbol und übersetzten Spaltentiteln. Restzeit ausdrücklich als Oracle-Schätzung zum letzten Aktualisierungszeitpunkt bezeichnet; Fortschritt auf den einzelnen Arbeitsschritt bezogen. Prozentanzeige und zugängliche Beschriftung deutsch/englisch. SQL, Messwerte, Status-/Einheitenangaben, Filterwerte und Sitzungs-/RAC-Prüfungen erhalten.

- T02: Top Sessions zeigt Einheiten direkt an der Messgröße und präzisiert „Gesamt seit Sitzungsanmeldung“. Spalten unterscheiden Zuwachs/Sitzungssumme und aktuellen PGA-Wert; Raten und Summen enthalten die Einheit. Drei Steuersymbole und fehlende englische Titel/Hinweise ergänzt. Messwertübersetzungen erfolgen zur Verwendung, Intervallanzeige sprachgerecht. Oracle-Abfragen, Raten-/Rangberechnung, Aktualisierungsablauf und eigene SQL-Listen erhalten.

- P18: Einheitlich „SQL-Vorlagen / SQL Templates“ in Fenster, Aktionen, Vervollständigung und Einstellungstransfer. „Oracle-Objektvorlage öffnen …“ benennt den SQL-Entwurf ausdrücklich. Fünf Aktionssymbole ergänzt; Literaltypen, Literal-Auswahl und Löschdialog vollständig lokalisiert. Vorlagennamen, Kürzel, SQL, Speicherformat, IDs, Einfügeprüfungen und Bind-Konvertierungen erhalten.

- P17: Aktionen „Objektdefinition vergleichen … / Schemas vergleichen …“ vereinheitlicht; beide Vergleichsseiten nennen Quelle/Ziel, Verbindung und Schema. Skriptaktionen heißen ausdrücklich „Abgleichsskript … öffnen …“ und erhalten passende Symbole. Fehlende englische Dialog-/Statustexte und eigene Skriptkommentare ergänzt. Interne Vergleichszustände von Anzeigetexten getrennt, damit Sprachwechsel gleiche Objekte und Skriptauswahl nicht beeinflusst. Skripte öffnen weiterhin als Entwurf in der Zielverbindung; DROP bleibt ausdrücklich wählbar, Transaktionen unverändert.

- P16: PL/SQL-Profiler mit „Neuen Messlauf starten“, „Programmeinheiten“ und „Zeitintensivste Zeilen“. Sechs Aktionssymbole und fehlende englische Spalten-/Zusammenfassungs-/Abbruchtexte ergänzt. Zahlenformat folgt Deutsch/Englisch; numerische Sortierung verwendet ursprüngliche Werte statt gerundeter Anzeigetexte. Messverfahren, gespeicherte Läufe, JSON-Messwerte und Transaktionsregeln erhalten.

- P15: Startaktion „PL/SQL-Debugger starten … / Start PL/SQL Debugger…“ mit bestehendem Debug-Symbol vereinheitlicht; Quelltextanzeige und explizite Debug-Kompilierung bleiben getrennt. Fehlende englische Debug-Hinweise und Startvorlagen ergänzt. Startmeldung nennt Ausführungs-/Steuerverbindung und optionalen rein lesenden Beobachter. Native VS-Code-Steuerung, Oracle-Statuswerte, Quelltext und Debuggerlogik bleiben erhalten.

- P14: Einheitlich „PL/SQL Test“, Aktion „PL/SQL Test öffnen … / Open PL/SQL Test…“ und Hauptaktion „Ausführen / Run“. Monochrome Symbole an Test-/Parametersatzaktionen, fehlende englische Platzhalter/Statusangaben ergänzt und Unterprogramm-ID korrekt beschriftet. Kompatibilitätsfehler gespeicherter Funktions-Parametersätze beim Sprachwechsel behoben; vorhandene deutsche/englische v1-Prüfwerte weiterhin lesbar, neue Prüfwerte sprachunabhängig. Lesen schreibt keine Sätze um, echte Metadatenänderungen bleiben inkompatibel.

- P13: Lokale Suche in geladenen Zeilen von „Abfrage eingrenzen …“ in Oracle unterscheiden. Bedingungsdialog mit „Abfrage ausführen“ und „Bedingungen zurücksetzen“; ursprüngliche WHERE-Klausel bleibt erhalten. Tabellen-/Ergebniskontextmenüs gruppiert und mit Symbolen, verknüpfte Datensätze im Untermenü. Menüstile/-symbole auch in eigenständigen Ergebnisfenstern, weitere deutsche UI-Texte im englischen Modus korrigiert. Aktionsnachrichten an Ursprungsergebnis und Tabellenrevision gebunden; Bearbeitung und Transaktionsverhalten erhalten.

- P12: DBMS_OUTPUT-Puffer über „Unbegrenzt / Begrenzt“ wählen; Zahlenfeld nur bei begrenztem Puffer, mit vorhandener Grenze oder 20000 Bytes beim ersten Wechsel. Hinweis auf nächste Ausführung und Abruf nach Abschluss des Datenbankaufrufs. Deutsch/Englisch, laufende Ausführungen geschützt, Speicherformat und Oracle-Übergabe (`0` → `NULL`) unverändert; bestehende Entwürfe kompatibel.

- P11: Vorhandene Tastenzuordnung beibehalten. Tastaturübersicht korrigiert (F5 für den geschätzten Ausführungsplan) und normale SQL-Dateien, Workbench-Editor, SQL-Konsole und Ergebnisvorschauen unterschieden. Statement-Tooltips nennen auch die vorhandenen Alternativen Ctrl/Cmd+Enter und Ctrl+Shift+E in Deutsch/Englisch. Beim Tooltip-Abgleich fehlende Hilfetexte für Hinzufügen und Umordnen im P09-Dialog ergänzt.

- P10: Werkzeug auf Deutsch einheitlich „Ungültige Objekte“, auf Englisch „Invalid Objects“. Kontextaktionen gruppiert und mit monochromen Symbolen versehen, Compiler-Einstellungen/Routinenwerkzeuge in Untermenüs. Quelltext-/Fehlersprünge mit Symbolen und eindeutigen Beschriftungen; Sammelkompilierung benennt Schema oder sichtbare Schemas. Views und bisheriger Funktionsumfang bleiben erhalten; kein PL/SQL-Filter eingeführt.

- P09: Formularbasierter Dialog „Sitzungs-Explorer anpassen …“ mit Sitzungslisten, Detailansichten und Aktionen, Eintragsverwaltung, SQL-Feld, Standard-/eigenen Abfragen und zusätzlicher JSON-Expertenansicht. Kontextbezogene Variablenhilfe; Arbeitskopie bis zum Speichern, serverseitige Prüfung und Konflikterkennung bei parallelen Änderungen. Bestehendes Konfigurationsformat und Aktionsbestätigungen erhalten.

- P08: Werkzeug in „Sitzungs-Explorer / Session Explorer“ umbenannt, einschließlich Menüs, Befehlspalette, Tooltips und Hinweisen. Person-mit-Lupe-Symbol, monochrome Symbole an Detailreitern und Kontextaktionen. Vorhandene Oracle-/Datenbankbegriffe, Detail-IDs, eigene Beschriftungen, Abfragen und Aktionsziele erhalten.

- P07: Command-Fenster in „SQL-Konsole“ umbenannt, mit den Seiten „Konsole / Skript“ bzw. „Console / Script“, passenden Prompt-/Dokumentsymbolen und sichtbaren Ausführen-Beschriftungen. Menüeinträge, Tooltips und neue Fenstertitel angepasst; technische Befehls-/Seitenkennungen bleiben kompatibel. Alte generierte Titel werden beim Wiederherstellen übernommen, eigene Titel und Dateinamen erhalten. Gezielte Tests; noch keine neue Version, kein Build und keine Installation dieses Einzelpunkts.

## 0.68.0 – 16.11.2026

- SQL-Fenster in „SQL-Editor“, „DBMS Output“, „Bind-Rückgaben“, „Meldungen“ und „Ausführungsstatistik“ aufgeteilt, mit passenden monochromen Symbolen, Statushinweisen und Deutsch/Englisch. Rückgabewerte tabellarisch; Fehler und Abrufwarnungen separat vom DBMS_OUTPUT-Text. Ergebnis- und Trace-Reiter mit passenden Symbolen; vorhandene Seitenwahl kompatibel wiederherstellen.

- Programmteile in Tabs, Objektbaum, Menüs und Quelltexthinweisen einheitlich als „Spezifikation / Implementierung“ bzw. „Specification / Implementation“ bezeichnen. Oracle-Typen und SQL-Schlüsselwörter unverändert; automatisch erzeugte alte Tabtitel beim Wiederherstellen anpassen.

- Durchsuchbare Schemaauswahl mit „angemeldeter Benutzer“, „Alle sichtbaren Schemas“ und sichtbaren Objekt-Schemas. Auswahl je Verbindung merken und Objektsuchtext/Zusatzkriterien beim Wechsel erhalten; Anmeldung und SQL-Ausführungsschema bleiben unverändert.

- Browserfilter durch Objektsuche im Stil der eigenen Grid-Listen ersetzt: normale Texteingabe, direkte Treffer aus allen sichtbaren Objektkategorien, separate Zusatzkriterien und sichtbares Trefferlimit. Bestehende gespeicherte Suchmuster werden übernommen; neue Quelltextsuchen schließen Objekte ohne passenden Quelltext aus.

- Workbench-Sprache automatisch aus VS Code übernehmen oder global auf Deutsch/English stellen; Umschalten über den Sprachknopf im Objekt-Explorer, die Einstellungen oder den Sprachbefehl. Übernahme nach Fenster-Reload, native VS-Code-Titel folgen der VS-Code-Sprache.
- Objektmenüs mit Theme-Symbolen und gruppierten Quelltext-/Vergleichsaktionen; verfügbare Funktionen aller 19 betrachteten Knotenkontexte erhalten.
- DDL-/Quelltextexport ins Objektfenster verlagert: „Speichern unter …“ speichert den aktuellen Editorinhalt, „Datenbankstand exportieren …“ liest die Definition erneut aus Oracle. Gemeinsamer Export von Spezifikation und Body bleibt erhalten; rekonstruierte Definitionen kennzeichnen ihre Herkunft.
- Gemeinsam von Backend und Webview verwendete Module nutzen die reine Übersetzungsschicht; Node.js-Dateisystem- und Konfigurationscode bleibt außerhalb der Browser-Bundles.

Nach dem Update **Developer: Reload Window** ausführen. Die Herkunftsprüfung wird bei P07 (Command-Fenster mit „Dialog“ und „Editor“) fortgesetzt.

## 0.67.0 – 16.11.2026

- Die Ordner **Recycle bin** und **Invalid objects** aus dem Objektbaum entfernt; das separate Werkzeug für ungültige Objekte bleibt verfügbar.
- Voreingestellte Baumfarben durch die normale Theme-Symbolfarbe ersetzt, einschließlich Ordnern, Routinen, Eigenschaften und Favoriten. Verbindungsfarben und Fehlerkennzeichnungen bleiben erhalten.
- Herkunftsanalyse und fortlaufende Prüfliste unter `docs/herkunftspruefung.md` gesichert.

Nach dem Update **Developer: Reload Window** ausführen.

## 0.66.0 – 16.11.2026

- Neues verbindungsbezogenes Fenster **Connection Diagnostics**, erreichbar über „Neues Fenster“, Werkzeuge und Befehlspalette, auch bei getrennter SQL-Sitzung.
- Begrenztes, verschlüsselt lokal gespeichertes Ereignisprotokoll mit sicheren Fehlercodes, Sitzungsidentitäten, letztem erfolgreichem Clientaufruf und Abbruchkontext; ohne SQL-Texte, Bind-Werte oder rohe Treiberfehlermeldungen.
- Automatischer, ausschließlich lesender Oracle-Alert-Log-Abgleich über die Monitoring-Verbindung nach einem Abbruch bzw. Wiederverbinden; manueller erneuter Versuch und JSON-Export.
- Befunde, Vermutungen und Grenzen getrennt dargestellt, einschließlich fehlender Rechte, abweichender Instanz-/Containersicht, Zeitfenster und gekürzter Treffer. Oracle-Meldungstexte bleiben bis zu einem ausdrücklichen Export im Arbeitsspeicher.
- Fehlgeschlagene SQL-Anweisungen werden nicht wiederholt; Transaktionszustand und Verbindungsart bleiben unverändert.

Nach dem Update **Developer: Reload Window** ausführen und erneut verbinden. Abbrüche vor Installation dieser Version sind nicht im neuen Protokoll enthalten.

## 0.65.2 – 16.11.2026

- Sämtliche von Daxut gesetzten MODULE- und ACTION-Kennungen in Oracle-Sitzungen auf Englisch umgestellt, einschließlich Verbindungstest, Profiler, SQL-Optimierung und Debugger. Beispiele: `Read Sessions`, `Read Metadata`, `Grid: UPDATE` und `Debug: Continue`.
- Die bestehende Thin-/Thick-Auswahl bleibt unverändert; im Thick-Modus bleibt PROGRAM vom nativen Client bestimmt.

Nach dem Update **Developer: Reload Window** ausführen und erneut verbinden.

## 0.65.1 – 16.11.2026

- Thin-Verbindungen melden sich mit `PROGRAM=DaxutWorkbench` an. In beiden Modi werden Module nach Sitzungszweck und Aktionen nach Arbeitsschritt gesetzt; Thick behält den vom nativen Client vorgegebenen PROGRAM-Wert.
- Kennungen für SQL-Arbeitssitzung, Monitoring, Compiler, Administration, Verbindungstest, Profiler, SQL-Optimierung sowie Debug-Ziel, -Steuerung und -Überwachung vereinheitlicht.
- Aktionswechsel laufen innerhalb der vorhandenen Sitzungswarteschlange und übernehmen keine SQL-Inhalte, Bind-Werte oder Dateipfade. Keine zusätzlichen Datenbank-Roundtrips oder Transaktionsänderungen für die Kennzeichnung.
- Profiler und SQL-Optimierung verwenden ebenfalls den zentralen Verbindungsaufbau.

Nach dem Update **Developer: Reload Window** ausführen und erneut verbinden, damit die Login-Kennungen wirksam werden.

## 0.65.0 – 16.11.2026

- Neues verbindungsbezogenes Fenster **Blockierungen & lange SQL**, erreichbar über „Neues Fenster“, Werkzeuge und Befehlspalette.
- Aktuelle Warteketten mit RAC-Identitäten, fehlenden Blockierern und Zykluskennzeichnung sowie aktive SQL-Ausführungen mit einstellbarer Mindestlaufzeit ab SQL_EXEC_START.
- Separate Monitoring-Sitzung, manuelle Aktualisierung, optionaler Auto-Refresh und eine auf 1.000 Zeichen begrenzte SQL-Vorschau zum Öffnen als Entwurf.
- Lokaler Fallback bei fehlenden GV$-Rechten, ausdrückliche Sichtbarkeits-/Fehlerhinweise und Schutz gegen verspätete Antworten nach Auswahlwechsel oder Schließen.

## 0.64.1 – 16.11.2026

- Die zusätzliche Funktionszeile mit Zähler, Kopieren, Zurücksetzen und Sortierung aus der Verbindungsauswahl entfernt.

## Frühere Versionen

Interne Vorabversionen ohne öffentliche Versionshinweise.
