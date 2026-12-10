# Daxut Workbench – Manual

Daxut Workbench brings SQL and PL/SQL tooling for Oracle Database directly into VS Code: connection management, a SQL editor with result grid, an Object Explorer, PL/SQL Test, debugger and profiler, comparisons, and monitoring and DBA reports. This manual describes the features by topic. Command Palette commands start with **Daxut:**.

## Contents

- [Getting started](#getting-started)
- [Connections](#connections)
- [SQL editor](#sql-editor)
- [Results](#results)
- [Transactions](#transactions)
- [Object Explorer](#object-explorer)
- [PL/SQL](#plsql)
- [Comparison](#comparison)
- [Monitoring and DBA](#monitoring-and-dba)
- [Data import](#data-import)
- [Backing up and transferring settings](#backing-up-and-transferring-settings)
- [Key settings](#key-settings)
- [Keyboard reference](#keyboard-reference)
- [Security and privacy](#security-and-privacy)
- [Troubleshooting](#troubleshooting)

## Getting started

### Requirements

- VS Code 1.96 or later and Oracle Database 12.2 or later.
- By default the extension uses the node-oracledb Thin mode; no Oracle Instant Client is required.
- Database access is disabled in untrusted workspaces.

### First connection

1. Open **Daxut Workbench** in the Activity Bar.
2. Click **+** to open the connection dialog. Enter a display name, connection type, user and password; optionally **Test connection**, then **Save**.
3. Run **Daxut: Connect / Select Active Connection** and then **Daxut: New SQL Window**.

```sql
SELECT employee_id, last_name
FROM demo.employees
WHERE department_id = :department_id;

BEGIN
  DBMS_OUTPUT.PUT_LINE('Hello from the database');
END;
/
```

### Language

The language button in the Object Explorer, **Daxut: Select Language …** or the setting `daxutWorkbench.language` (`auto`, `de`, `en`) offer **Automatic / Deutsch / English**. Automatic uses German for a German VS Code UI and English otherwise. A manual choice applies to all Workbench views and dialogs after a window reload. Native VS Code titles follow the VS Code language. Object names, your own SQL and Oracle messages are not translated.

### Layout: one connection tab with subwindows

All windows of a connection belong to **one VS Code tab** named after the connection. Inside it are sub-tabs for SQL windows, object sources, data views, reports and tools. Opening the connection again activates the existing tab.

```text
VS Code tabs:   [Development]                [Test]
Sub-tabs:       [SQL 1] [SQL 2] [Package]    [SQL 1] [Data]
                SQL editor                   SQL editor
                related results              related results
```

- The database icon in front of the tab name shows the **connection color**. A leading **◉** marks open database changes on the connection (for example **◉ Development**); a dot **●** on a sub-tab marks unsaved source text.
- The **action bar** above the sub-tabs contains the connection name and status, **Commit** and **Rollback**, and Execute, Execute all, Compile, Save, Format and Plan for the active window. **… / Actions for this subwindow** (also by right-clicking the bar) opens further context-specific actions.
- **New window** opens a menu with **SQL window**, **SQL Console**, **Program window**, **Session Explorer**, **Invalid Objects**, **Blocking & long SQL**, **Connection Diagnostics** and **SQL traces · entire connection**.
- Tools such as the PL/SQL profiler, SQL Optimization, PL/SQL Test, runtime plans, import, dependencies and the DBA dashboard open as subwindows of their connection and keep their input and results when you switch.
- SQL, program and console drafts are saved locally and restored when the connection is reopened. After a window reload, old Workbench tabs are closed; sign-ins happen again only when needed.
- **Open …** loads files into the connection tab. The **×** of a sub-tab asks before discarding unsaved changes.

### Running operations

Above the SQL editor, the Workbench shows which operation currently occupies the session and how long it has been running – for statements including the SQL window and start line. Background queries (such as building the object index) and calls in the compile session are visible as well.

The progress notification at the bottom right offers **Cancel** for running executions, previews and compilations. It applies exactly to the execution shown, even after switching subwindows.

If a call takes longer than 15 seconds (`daxutWorkbench.waitPromptSeconds`, `0` turns it off), a dialog with **Keep waiting** and **Cancel** appears. A monitoring session shows the wait state, a known blocker and – if Oracle reports it – Long Ops progress with an estimated time remaining. The prompt is not a deadlock diagnosis; Oracle reports a real deadlock as ORA-00060. **Cancel** interrupts the call but does not roll back earlier changes.

## Connections

### Connection dialog

**Add connection** and **Edit connection** open the same form in the editor area with connection name, connection type, user, password and the actions **Test connection**, **Save** and **Cancel**.

- **Test connection** opens a short-lived separate connection, runs `SELECT 1 FROM DUAL` and closes it. Errors are shown in the form; your input is kept.
- When editing, the stored password is not loaded into the form. An empty field keeps it; a new value replaces it on save.
- **Database platform** offers **Detect automatically**, **Oracle** and **Amazon RDS for Oracle** (relevant for ending sessions, see [Session Explorer](#session-explorer)).

### TNS aliases and tnsnames.ora

1. Select the connection type **TNS · alias from tnsnames.ora**.
2. Click **Choose file…** and select the existing `tnsnames.ora`. The file is not modified.
3. Clicking **TNS alias** lists all loaded aliases; typing filters, arrow keys and Enter select, Escape closes the list. Free input is possible. **Reload aliases** reads changes.
4. Enter user and password, test and save.

The alias and the Oracle Net directory are stored; the Oracle driver resolves them when connecting (including multi-line descriptors and IFILE). The directory is determined in this order: **connection → `daxutWorkbench.tnsAdmin` → `TNS_ADMIN`**. It must be reachable from the machine running the extension host.

**Thin and Thick mode:** If an Instant Client is located in the Oracle Net directory, or the `tnsnames.ora` is in its `network/admin` subfolder, the client is used automatically in Thick mode. `daxutWorkbench.clientLibDir` takes precedence. In Thick mode the Oracle Net directory applies to the whole VS Code window; a different directory requires a reload. Wallet, proxy, SYSDBA and SSH tunnel configurations do not yet have their own UI.

### Connection picker in the Object Explorer

- The **connection drop-down** above the schema selector lists all profiles with their status. Selecting one connects, makes it the main connection, activates its connection tab and loads its objects. Open windows keep their fixed connection.
- In the expanded list, each row has a **pencil** (edit) and a **trash can** (remove); neither starts a connection attempt, so misconfigured profiles can be fixed.
- Next to the drop-down are **Add**, **Edit**, **Connect/Disconnect** and **Remove**. While this connection is executing, the management actions are locked.
- Reorder connections with the **drag handle** or **Alt+↑ / Alt+↓**. The order is saved and used in all connection pickers; reordering does not connect or disconnect anything.
- While connecting, the Explorer, a progress notification and the status bar show the current step.

### Connection colors and TNS rules

Under **Connection color** in the connection dialog, choose a **Custom color** or **Automatic via TNS rules**. The color appears on the connection tab, the connection header, the active subwindow marker, the connection picker and next to the status indicator.

**TNS color rules for all connections** in the same dialog: add rules with a pattern and color, reorder them with ↑/↓ or remove them with ×. Rules apply to all TNS connections and are stored in `daxutWorkbench.tnsColorRules`.

- A custom connection color takes precedence; otherwise the first matching rule wins.
- Patterns match the full TNS alias: `*` any number of characters, `?` exactly one character, case-insensitive.
- Defaults: `*PROD*` red, `*DEV*` blue, `*UAT*` brown, `*QS*` yellow. An empty list disables the rules; a final `*` sets a default color.
- Direct connect strings only get an explicitly chosen color. Changing colors or names does not disconnect any session.

```json
"daxutWorkbench.tnsColorRules": [
  { "pattern": "*PROD*", "color": "#eb0a0a" },
  { "pattern": "*DEV*", "color": "#0732df" }
]
```

### Transport encryption

The transport status appears in the connection dialog and in the tooltips of the connection picker and connection tab: TLS (TCPS) or Oracle Net (AES / SHA-2) when encryption is confirmed, **unencrypted (TCP)** for a direct Thin TCP connection, or **encryption unconfirmed** when, for example, the privileges needed to verify it are missing (this does not automatically mean unencrypted).

In Thick mode the workbench queries the database after sign-in to verify the transport and waits at most 10 seconds for it. If this check interrupts the session, for example on a very slow connection, the workbench reconnects once without the check; the status is then **encryption unconfirmed**.

With `daxutWorkbench.requireEncryptedTransport` (default `false`), only connections with verified encryption are allowed; Thin TCP is rejected before sign-in. The rule applies to new connections, including additional sessions and the debugger. Invalid TLS certificates and disabled certificate checks are errors in both modes.

### Sessions of a connection

A connection uses several Oracle sessions with separate roles:

| Session | Purpose |
| --- | --- |
| SQL work session | SQL windows, SQL Console, table editing, PL/SQL Test and import; shares one transaction |
| Monitoring | Session Explorer, blocking, runtime plans, DBA reports, wait prompt (read-only) |
| Compile | Compiling objects, Invalid Objects; its DDL commits do not affect the work session |
| Administration | Ending sessions, tracing, custom session actions |

The profiler, SQL Optimization and debugger open their own sessions when needed. Closing the connection tab keeps the SQL work session and closes the others; **Disconnect** ends all sessions.

### Connection loss and Reconnect

On a connection loss (for example `NJS-500`, `DPI-1080`, `ORA-03113`), the unusable session is removed and the profile is shown as disconnected. **Reconnect** appears next to the message; it restores the same connection and remains available after a failed attempt. SQL is not re-executed and editor drafts are kept. If changes were open, a notice asks you to check the transaction state.

After a recorded interruption, **Show diagnostics** also appears and opens **Connection Diagnostics** for exactly this profile and interruption.

### Connection Diagnostics

Available via **New window → Connection Diagnostics** or **Daxut: Connection Diagnostics**, even without an active session.

- A local journal records connection setup, failed attempts, intentional disconnects and detected interruptions of all managed sessions. It stores timestamps, the category of the work step, driver mode, database/instance/session identifiers, error codes and transaction state – no SQL text, bind values, passwords or raw driver messages. Limit: 200 events and 20 interruptions across all connections.
- When the connection is usable, the latest interruption is automatically correlated with the Oracle alert log (`V$DIAG_ALERT_EXT`, via the monitoring session only). **Check Oracle alert log** starts a manual attempt. At most the 50 newest messages around the interruption are shown.
- The report separates facts, hypotheses and limitations. Coincidence in time does not prove a cause; an empty list does not prove a healthy server.
- **Export report…** writes a JSON report after you choose a file, including the loaded Oracle message texts (which may contain sensitive details). **Clear local records** removes the records for the connection. Times are shown in UTC.

### Session identification in V$SESSION

Workbench connections can be identified in `V$SESSION`:

| Field | Value |
| --- | --- |
| `PROGRAM` (Thin mode) | `DaxutWorkbench` |
| `MODULE` | `Daxut Workbench / SQL`, `/ Monitoring`, `/ Compiler`, `/ Administration` and, for example, `/ Connection Test`, `/ PLSQL Profiler`, `/ SQL Optimization`, `/ Debug Target` |
| `ACTION` | current or last work step, for example `SQL: SELECT`, `Grid: UPDATE`, `Import: INSERT` |

In Thick mode, the Oracle Client determines `PROGRAM`; `MODULE` and `ACTION` remain reliable. The values are sent with the next round trip that is needed anyway, without additional SQL statements. SQL content, bind values and object names are not included; `CLIENT_IDENTIFIER` is not changed.

## SQL editor

### The SQL window and its pages

Each SQL window has the pages **SQL Editor**, **DBMS Output**, **Bind Returns**, **Messages** and **Execution Statistics**. Dot and count badges mark existing content.

- **SQL Editor:** SQL with the related results below. Drag the splitter or move it with the arrow keys.
- **Bind Returns:** OUT values with statement number and variable name, including implicit results.
- **Messages:** errors, warnings and execution notes.
- **Execution Statistics:** elapsed times, row counts and – with read access to `V$SESSTAT`/`V$STATNAME` – the Oracle session statistics of the last execution.

The editor is based on CodeMirror with PL/SQL syntax, undo, search (**Ctrl/Cmd+F**), completion and compiler diagnostics. Each subwindow keeps its text, cursor, undo history and last results when you switch; a result is assigned to its original window even if you switched tabs during execution.

### Executing

- **F8** or **Ctrl+Enter** (on macOS also **Cmd+Enter**) executes the selection or the statement under the cursor; **Ctrl/Cmd+Shift+Enter** executes the entire script.
- SQL statements are separated by `;`. PL/SQL blocks, routines, packages, types and `WITH FUNCTION` need `/` on its own line when combined with other statements. Comments, quotes and Q-quotes are respected.
- A database or compiler error stops a script; statements already executed remain in effect.
- `SPOOL`, `@file.sql` and other SQL*Plus commands are rejected in the SQL window. **Daxut: Open SQL*Plus Terminal** starts a locally installed SQL*Plus with `/nolog` (sign in there with `CONNECT`).
- Auto-commit is off; see [Transactions](#transactions).

### License notice for Oracle Diagnostics Pack and Tuning Pack

Oracle Diagnostics Pack and Oracle Tuning Pack are licensable Enterprise Edition add-ons. According to the Oracle Licensing Information, even read-only access to their views and packages requires a license. The Workbench itself does not query these objects; the Session Explorer, execution plans, SQL optimization and DBA overviews use base-license views only.

If your own SQL contains such objects, a notice listing the objects found appears before execution. This applies to SQL windows, scripts, result previews, the SQL console, large results, full export and the SQL optimization benchmark. Detected objects:

- **Diagnostics Pack:** `V$ACTIVE_SESSION_HISTORY`, `DBA_HIST_*` (except `DBA_HIST_SNAPSHOT`, `DBA_HIST_DATABASE_INSTANCE`, `DBA_HIST_SNAP_ERROR`, `DBA_HIST_SEG_STAT`, `DBA_HIST_SEG_STAT_OBJ`, `DBA_HIST_UNDOSTAT`), `DBA_ADDM_*`, `DBMS_WORKLOAD_REPOSITORY`, `DBMS_ADDM`, `DBMS_PERF`, `DBMS_UMF`, `DBMS_AWRHUB`, `DBMS_WORKLOAD_REPLAY.COMPARE_PERIOD_REPORT` and the Streams views `DBA_STREAMS_TP_PATH_BOTTLENECK` and `DBA_STREAMS_TP_COMPONENT_STAT`.
- **Tuning Pack:** `V$SQL_MONITOR`, `V$SQL_PLAN_MONITOR`, `DBMS_SQLTUNE` (except the SQL Tuning Set subprograms, which belong to Enterprise Edition), `DBMS_SQL_MONITOR`, `DBMS_AUTO_SQLTUNE`.
- **Depending on content:** `DBA_ADVISOR_*` and `DBMS_ADVISOR` require a license only for ADDM (Diagnostics) or SQL Tuning Advisor and SQL Access Advisor (Tuning).
- **Derived** (same data or feature, not named verbatim in the list): `GV$` and `V_$` variants, `CDB_HIST_*`, `AWR_ROOT_*`, `AWR_PDB_*`, `AWR_CDB_*`, `WRH$_*`, `DBMS_XPLAN.DISPLAY_AWR` and the `/*+ MONITOR */` hint.

**Run anyway** runs the statement once. **Licensed – don't ask again for “…”** remembers the confirmed packs for this connection. **Daxut: Reset Management Pack License Warnings** clears all confirmations; `daxutWorkbench.managementPackWarning` turns the notice off entirely. Access through synonyms, custom views or dynamic SQL is not detected; licensing remains the responsibility of the database licensee.

### Editor bar and statement actions

Navigation and statement actions share **one row** above the editor: Back/Forward, Definition/References, statement tools and **Go to routine / variable …**. When space is tight, labels give way to icons; tooltips show the shortcuts.

The statement actions apply to the complete statement at the cursor position: **Execute statement**, execution plan, **Edit bind values**, result preview and SQL template; depending on the statement also SQL Optimization or the PL/SQL profiler and debugger. When you hover over a statement, a floating toolbar with the same actions appears after a short pause. The editor context menu offers actions for the selection and the current statement.

### Results next to the statement

In addition to the lower result area, results can be shown directly below a statement:

- **F9** or **Shift+Enter** (internal SQL window only) or **Result here** show the preview of the SELECT/WITH statement under the cursor. If no matching result exists, the statement is executed first; loaded previews are shown and hidden without a new query.
- **Execute all with inline results** runs all statements of the window in order and opens each result below its statement. An error stops the following statements.
- A colored bar links the preview to its statement; the header shows the source line range. Change the height with the bottom splitter using the mouse or arrow keys.
- The preview has its own toolbar with single record, copy, export, print, search and sorting. It works only on the loaded excerpt (at most 100 rows and 50 columns); editing and further pages stay in the lower result area.
- **Open statement in new SQL tab** in the preview header copies exactly this statement into a new SQL tab of the same connection; the arrow next to it offers other saved connections. Nothing is executed.
- Previews persist across tab switches but are not saved. Changing a statement removes its preview.

After execution, **F8** shows and focuses the lower result; an open preview of the same statement is closed.

### Execution plan

**F5**, **Ctrl+Shift+E** or the plan button open **Execution plan** with the tabs **Estimated / Actual**. It starts with EXPLAIN PLAN without executing the SQL (requires a usable `PLAN_TABLE`). Only "Actual" reads existing cursors and runtime statistics via the monitoring connection.

The actual view (**Daxut: Show Actual Runtime Plan**) matches the editor statement to a cached cursor; with several matches, a picker shows SQL ID, child and an SQL preview. SQL ID and child can also be entered directly. It shows estimated and actual rows, starts, buffer gets, disk reads and `DBMS_XPLAN.DISPLAY_CURSOR` with ALLSTATS LAST. LAST values belong to the shared child cursor and may come from other sessions. Up to ten named snapshots can be kept and compared.

Requires read access to `V$SQL`, `V$SQL_PLAN`, `V$SQL_PLAN_STATISTICS_ALL`, `V$SESSION` for session selection, and EXECUTE on `DBMS_XPLAN`.

### Bind variables

- Clicking an underlined variable such as `:id` opens the shared bind form with all variables of the statement. Each row has a direction (**IN**, **OUT**, **IN OUT**), data type (**Text**, **Number**, **Date/time**), value and **Pass NULL**.
- **Apply** stores the values for the next execution; if values are missing when you execute, the same dialog appears with **Execute**. Alternatively use **Daxut: Edit Bind Variables** or the editor context menu.
- Type and direction are suggested from column metadata, literals and resolvable routine parameters and can be changed. Date/time is entered as ISO 8601.
- After applying, the editor shows a compact preview such as `= 42` or `= NULL` next to each bind; clicking it opens the form.
- In PL/SQL blocks, **Use Oracle default** is preselected for optional parameters of resolvable routines; the executed block then omits the argument.
- Confirmed values are offered as defaults for the lifetime of the database session (also across tabs) and are discarded on disconnect or reload. Detected password binds are masked.
- REF CURSOR, records, collections and user-defined types have no input dialog.

Bind variables have their own color, which can be changed via `workbench.colorCustomizations` with the key `daxutWorkbench.bindForeground`.

### Substitutions

`&name` and `&&name` are replaced with entered text before execution (also in the SQL Console, for the execution plan and for large results). A form lists all names with a preview of the substituted SQL; **Replace and continue** confirms.

- Example: `SELECT * FROM &schema..&table WHERE id = :id`. A period directly after the name is a separator; `&schema..T` becomes `APP.T`.
- `\&name` stays literal; comments are not substituted.
- Substitutions are plain text and become part of the executed SQL (also in trace and history). No DEFINE/UNDEFINE, no recursive substitution. Remembered values are discarded on disconnect or reload.

### Completion

- Suggestions appear automatically after a short typing pause, including at meaningful empty positions after SELECT, FROM, JOIN, WHERE, ON and AND/OR; **Ctrl/Cmd+Space** opens them at any time.
- Groups: **Columns**, **Tables and views**, local symbols, routines, SQL keywords, **Templates**, and after FROM/JOIN **Users and schemas**. Templates, local declarations and keywords appear immediately; database suggestions are loaded afterwards (**Loading more suggestions …**).
- The entire current query is analyzed, including text after the cursor: FROM/JOIN sources with alias qualification, CTEs, inline views, output aliases and correlated subqueries. After `SELECT * FROM …`, the star can be replaced by a column name.
- After a joined table and after **ON**, complete join conditions from foreign keys are suggested; inactive constraints are marked **FK inaktiv** or **FK NOVALIDATE**. Without a foreign key, the group **Join by column name · no foreign key evidence** appears. Nothing is inserted automatically.
- Blank lines, `;` and `/` on its own line delimit the suggestion context.
- Column metadata is cached for 30 seconds per session; reloading the Object Explorer clears the cache. Database links are not queried.

### Code navigation

- **F12** or **Ctrl/Cmd+Click**: go to definition (local declaration, database object or schema). **Shift+F12**: references or source matches in `ALL_SOURCE` as a filterable list with **Go to**.
- **Alt+Left/Right**: navigation history. **Ctrl/Cmd+Shift+O** or **Go to routine / variable …**: jump to functions, procedures, types, variables and parameters.
- Hover shows an info card with declaration, scope, definition and up to four references with jump links. Package specification and body are considered together.
- Definition navigation builds an object index in the background after the first Object Explorer refresh.
- The local analysis is not a full semantic language server; dynamic SQL, synonym chains and overloads are not fully resolved.

### Formatting and snippets

**Format** in the action bar or **Ctrl/Cmd+Shift+F** formats with projection fields one per line, right-aligned clause keywords, single-line JOINs including the ON condition, and WHERE predicates with leading AND/OR. Keyword case and indentation: `daxutWorkbench.format.keywordCase`, `daxutWorkbench.format.tabWidth`. For native SQL files, Daxut Workbench can be selected as the default formatter for `oracle-plsql`. Native snippets: `oblock`, `oproc`, `ofunc`, `opkg`, `oout`, `ocursor`.

### SQL templates

- **Create:** Use the template button at the end of a statement, the context menu **Save as SQL Template…** or **Daxut: Save Statement as SQL Template…**. In the **SQL Templates** view, detected literals can be turned into bind variables (for example `status = '99'` → `status = :status`). **Reapply bind selection** applies this again.
- Before saving, a dialog reminds you to check SQL, comments and description for passwords and confidential data: **Save template** or **Back to template**.
- **Manage:** **Daxut: Manage SQL Templates…** opens the library with name, unique shortcut, description and SQL. It is stored locally in the VS Code profile and used by all connections.
- **Use:** Type the shortcut at the start of a statement (for example `tpl_order_status`) or press **Ctrl+Space**; alternatively **Daxut: Insert SQL Template…**. Inserting does not execute SQL.
- **Daxut: Open Oracle Object Template…** opens an editable SQL skeleton for new objects.

### SQL history

The **SQL history** view in the Daxut sidebar stores executed SQL including literals and the entered IN/IN OUT bind values. Recording is on by default (`daxutWorkbench.recordHistory`, limit `daxutWorkbench.historyLimit`, default 100).

- A click opens the SQL on the original connection **without executing it**. Stored bind values are offered for confirmation at the next execution.
- The title bar shows **Recording on**, **Recording off** or **Limit 0** and offers pause/resume, sorting, search and a details toggle (execution status, connection, time, number of stored bind values).
- **Daxut: Clear SQL History** removes all entries. Result rows and OUT values are not stored.
- The history is stored encrypted and excluded from the settings export.

### SQL Console and SQL*Plus

**New window → SQL Console** or **Daxut: New SQL Console** opens a window with the pages **Console** and **Script**.

- **Console:** multi-line SQL/PL/SQL input; **F8** or **Ctrl/Cmd+Enter** executes the entire input (**Execute Input**). The text log shows the output; SELECT results also appear in the result grid.
- **Script:** a saved script draft; **Run Script** writes the log to the console.
- Supported client commands: `PROMPT`, `REM`, `EXEC`, `/` (repeat), `CLEAR SCREEN`, `SET ECHO|FEEDBACK|TIMING|SERVEROUTPUT ON|OFF`.
- The console shares the session and commit review with the SQL windows. For full SQL*Plus compatibility, use **Daxut: Open SQL*Plus Terminal** (path: `daxutWorkbench.sqlplusPath`).

### DBMS_OUTPUT

The **DBMS Output** page of a SQL window has the enable switch and **Unlimited / Limited** buffer selection. **Buffer Size in Bytes** (2000 to 1000000) appears only for a limited buffer. Settings apply from the next execution and are kept with the draft. Global defaults: `daxutWorkbench.dbmsOutput.enabled` and `daxutWorkbench.dbmsOutput.bufferSize` (`0` = unlimited); they also apply to native SQL files and new SQL Consoles.

The buffer is read after every statement, even after an error, and is also collected in the **Daxut · DBMS_OUTPUT** output channel. Oracle returns DBMS_OUTPUT only after the call has finished. In the SQL Console, `SET SERVEROUTPUT ON|OFF` controls the output.

### SQL trace

The Workbench records executed statements per connection in memory (default 5,000 entries / 32 MiB; `daxutWorkbench.sqlTrace.maxEntries`, `daxutWorkbench.sqlTrace.maxMemoryMiB`).

- In the SQL window, select the **SQL trace** tab next to **Results** below the editor, or run **Daxut: Show SQL Trace**. The list shows time, status, duration, row count and source; details include the SQL text, a bind table with input and returned values, and Oracle errors with offset. **Copy SQL** and **Clear trace** are available.
- **SQL traces · entire connection** (menu **New window**, **Open all traces** or **Daxut: SQL Traces for Entire Connection**) covers all windows of the connection with text search, filters for status, source, session and minimum duration, **Follow live**, **Copy details**, **Open as SQL window** (without execution) and **Export filtered traces** (JSON).
- Password binds and passwords after `IDENTIFIED BY` are hidden; other SQL text including literals remains visible. Internal monitoring and metadata queries are not recorded.
- **Daxut: Clear SQL Trace** clears the entire buffer. Server-side Oracle tracing (`DBMS_MONITOR`) is available in the Session Explorer.

## Results

### Result area and pages

Results appear below the SQL editor of the executing window, with duration and row count; scripts can produce several result tabs. A row header on the left shows the row number and, for editable results, a pencil.

Large SELECT results are read page by page from an open cursor. A page holds `daxutWorkbench.maxRows` rows (default 1000, at most 2,000). **Next page** continues reading the same cursor without re-executing the query; **Display 200 more loaded rows** only extends the display. Whether all rows or only part of the result is loaded is indicated. Commit, rollback, DDL, PL/SQL execution and disconnecting invalidate open cursors.

**Daxut: Open Large SQL Results** opens a separate view in which long cells and LOBs are truncated.

### Sorting

Click a column header to sort. If not all rows are loaded, you are asked: **Sort loaded rows** (locally, all rows of the page) or **Sort entire result**. The latter adds or replaces the outer `ORDER BY` in the editor statement and re-executes the query with the previous bind values. It is rejected if the source has changed or was closed; without an unambiguous SQL mapping, only local sorting is available. Running global sorts can be cancelled.

### Search and column filters

- **Search loaded rows …** searches the loaded page (in previews: **Search loaded preview rows…**).
- **Refine Query…** opens a form with column, comparison and value; **Run Query** sends the conditions to Oracle as binds (up to 50, combined with AND). **Reset Conditions** removes them.
- The **funnel icon** next to each column name opens the column filter. Operators depend on the data type: equals/not equals, IN/NOT IN, NULL checks; for text also contains, does not contain, starts/ends with, LIKE/NOT LIKE; for numbers and time values comparisons and ranges; for dates also "on this day". Filters are combined with AND and listed above the grid.
- Scope: **Loaded rows** filters locally (copy, print and export of loaded rows respect it); **Entire result · Oracle** re-executes the query from page one with additional bound conditions. **Apply to SQL statement** (off by default) writes the filter into the editor statement.
- Filters are case-sensitive; LIKE uses `%` and `_`, with backslash as escape. Enter numbers with a decimal point and dates in ISO format. Values displayed in UTC are filtered in UTC.

### Arranging columns

- **Width:** drag the header edge; double-click fits the content; Left/Right on the focused handle.
- **Order:** drag a column header or press **Alt+Shift+Left/Right**. Sorting, editing, copying and export follow the correct column.
- For explicit SELECT projections, the order is changed directly in the SQL (including positional `ORDER BY`/`GROUP BY`). With `SELECT *`, the SQL stays unchanged and the arrangement is stored locally – for a single table by table name, regardless of connection and schema.
- Cells are single-line; long values appear in the tooltip.

### Single record and row details

- **Show single record** shows one record with labeled values; **← Previous** / **Next →** move through the filtered and sorted loaded list. **Switch to Table View** returns.
- Double-clicking a cell or the pencil in the row header opens **Row details**; for editable tables, several fields can be saved together with **Apply changes**.
- Enter or **Edit cell …** opens the cell editor with a calendar, a multi-line CLOB editor and file import/export for BLOBs.

### Auto-refresh

For suitable SELECT results, table views and the Session Explorer, **Auto-refresh** offers **Off**, 5, 10 or 30 seconds and **Custom** (1 to 86,400 seconds). It repeats the last confirmed query with its bind values. Hidden views, open dialogs and busy sessions pause the refresh; errors stop it. DML, DDL, PL/SQL blocks and SELECT FOR UPDATE are not repeated. Functions called in the SELECT are executed again.

### Copy, print and export

- **Copy** copies the visible values as TSV (without row headers and actions); in single-record view only the current record.
- **Print** opens a local HTML print view in the default browser.
- **Export** as CSV, TSV, HTML, XML or JSON exports the loaded excerpt. CSV neutralizes formula prefixes; JSON preserves NULL.
- For paged queries, the CSV/JSON buttons offer **All rows** and the loaded page. The full export re-executes the query after confirmation with the original bind values, reads in blocks, shows progress and can be cancelled. NUMBER values remain exact decimal strings. **Daxut: Export Entire Query** does the same.

### Editing tables

**Daxut: View / Edit Table Data** or the corresponding object menu entry opens a data view with **Reload**, **Previous rows** / **More rows**, **Refine Query…**, **New row …** and **Delete row**.

Unambiguous SELECT queries on a regular table offer the same actions directly in the SQL result – for `SELECT *`, `t.*` and direct columns with aliases, WHERE and ORDER BY, for example `SELECT o.id AS key, o.name FROM app.orders o WHERE o.id >= :minimum ORDER BY key`. Joins, DISTINCT, aggregations, views, synonyms and remote tables remain read-only.

- Supported: CHAR/VARCHAR2/NCHAR/NVARCHAR2, NUMBER/FLOAT/BINARY_FLOAT/BINARY_DOUBLE, DATE/TIMESTAMP, RAW, CLOB/NCLOB, BLOB.
- When inserting, each column has **Default value**, **Value** or **NULL**; Default value omits the column from the INSERT.
- Updates check the ROWID and the previously read value so that concurrent changes are not overwritten.
- Changed values are highlighted until commit/rollback (**Modified – not yet committed**).
- Cells with known foreign keys show a preview of the parent record after a short hover; **Open record** opens the related table. **Related Records** in the row menu groups parent and child tables.
- Changes stay open until **commit or rollback**; reload afterwards to continue editing. IOTs, external tables and tables without a usable ROWID are not supported.

## Transactions

- Auto-commit is off. **Commit** and **Rollback** in the action bar as well as **Daxut: Review and Execute Commit** and **Daxut: Rollback** act on the entire SQL work session, including all windows of the same connection.
- With open changes, Commit is highlighted green and Rollback red; the connection tab shows **◉**.
- **Review commit …** opens an overview of recorded changes before committing: DML with target object, row count, SQL and bind values, grid edits with before/after values, and PL/SQL calls as not fully resolvable operations. Only **Commit now** sends the commit. **Review rollback** works the same way with **Roll back now**.
- The review also applies to `COMMIT`/`ROLLBACK` in scripts and the SQL Console. Savepoints and `ROLLBACK TO` are taken into account.
- Before DDL that may implicitly commit, **Warning: DDL may commit changes** always appears. Only **Execute DDL (implicit commit)** sends the statement. Oracle may commit open changes before the DDL runs, even if it then fails.
- Compilations run in a separate session; their DDL commits do not commit open changes of the work session.
- The change log is client-side (at most 500 entries, in memory only) and not a full server comparison: autonomous transactions, internal commits and trigger effects are not fully captured.
- On a regular disconnect, an open transaction is rolled back after confirmation. Reloading the window ends sessions with a rollback – finish open transactions deliberately beforehand.

## Object Explorer

### Layout

**Daxut: Open Object Explorer** shows the view. From top to bottom: connection picker, icon and filter row, **Schema** selector and the object tree.

- **Schema** opens a searchable list with the signed-in user, **All visible schemas** and the other schemas. The choice is remembered per connection and changes neither the sign-in nor `CURRENT_SCHEMA`.
- The **object search** above the tree searches object names in the database metadata of the selected schema, including categories that were never expanded. Double-click/Enter opens the object, Right arrow shows details.
- The filter icon opens **Name matching** (contains / starts with / matches), status, **Source contains** and a created/modified date range. The eraser or **Reset search** clears search and criteria.
- The tree contains **Favorites** (if any), **Recent objects**, **PL/SQL** (Functions, Procedures, Packages, Types, Triggers), Tables, Views, Materialized views, Sequences, Synonyms, Indexes, DBMS Scheduler and other object types. Tables have subfolders for columns, keys, constraints, indexes, triggers, references and privileges.
- Package and package body, as well as type and type body, share one node with **Specification** and **Implementation**. Functions and procedures are listed under **Methods**, parameters directly below the routine. Private declarations of the body are read from the source.
- Icons identify object types; errors are marked on the object icon. Known counts appear next to the categories (`500+` for a truncated result; limit `daxutWorkbench.objectLimit`).

### Refreshing

Expanded nodes are checked in the background, by default 60 seconds after the previous run (`daxutWorkbench.objectExplorer.autoRefresh`, `daxutWorkbench.objectExplorer.autoRefreshInterval`, 5 to 86400 seconds). Running database work postpones the run; selection, scroll position and expanded nodes are kept. **Refresh** or **Daxut: Object Explorer: Reload objects and metadata** reloads immediately.

### Sorting and folders

- The **sort icon** offers name A–Z, name Z–A, **Custom order of main categories** and **Default order**.
- Main categories can be moved with their handle or **Alt+↑ / Alt+↓**; the order is saved.
- The folder button toggles between **Collapse all folders** and **Expand all folders**.
- **Copy** or **Ctrl/Cmd+C** copies the qualified object name.

### Context menu and source

Right-clicking offers, among others, open source, **Open DDL**, describe, table data, compile, dependencies, DDL export, compare, call templates, PL/SQL Test and favorites. For packages and types: **Open both**, **Open specification**, **Open implementation**.

- Object sources open as editable sub-tabs. **Save as …** saves the editor content locally; **Export database definition …** reads the definition from the database again. Only **Daxut: Compile Editor** or SQL execution sends DDL.
- Loaded source contains the qualified schema and object name. Compiler errors appear directly in the editor.
- Sources are `ALL_SOURCE` and, if needed, `DBMS_METADATA.GET_DDL`. Without DDL privileges (ORA-31603), a definition reconstructed from dictionary metadata is explicitly labeled as such. Wrapped PL/SQL cannot be read.
- **Program window** (**New window → Program window** or **Daxut: New Program Window**) is an empty PL/SQL editor for loading, editing, saving and **Compile**-ing files.
- **File lines:** For loaded files, a second line number column on the right shows the file line. **Map source file for line numbers** links a database body to a local source file so that error lines can be mapped to the file.
- **Daxut: Search Database Sources** opens matches at the corresponding line.

### Dependencies

**Daxut: Show Dependencies Across Multiple Levels** opens a tree with **Uses** and **Used by**. Depth 1 to 20 (default 8), up to 200 children per branch and 2,000 nodes in total. Cycles end only the affected path; database links are not followed. The data comes from `ALL_DEPENDENCIES`; dynamic SQL may be missing. Filter and JSON export apply to the loaded levels.

### Object favorites

The **Object favorites** view supports custom groups. **Add to favorites** in the object menu or **Daxut: Add Object to Favorites** adds objects; renaming, moving and removing also work without a connection. The **Favorites** branch in the Object Explorer shows the same entries. Only the object identity, names and a hash of the connection target are stored; connection and object are checked when opening. Limits: 100 groups, 2,000 favorites.

## PL/SQL

### Compiling

**Compile** or **Daxut: Compile Editor** sends the source; **Daxut: Recompile Object** and **Daxut: Compile Invalid Schema Objects** are also available. Compilations run in the separate compile session. It does not see uncommitted data of the work session and may wait for its locks.

### Invalid Objects

**Invalid Objects** (**New window → Invalid Objects** or **Daxut: Open Invalid Objects**) lists all visible invalid objects in the selected schema scope, including views, and below them the compiler errors of the selection.

- **Open source code** and **Go to Error** jump to the object or to the reported line and column in the specification or implementation.
- **Compile All Invalid Objects in Schema** or **Compile All Invalid Objects in Visible Schemas…** respects dependencies (specification before implementation, also across schemas) and confirms the scope first.
- Ctrl/Cmd+Click selects several entries. The context menu includes compiling with debug information, conditional compilation flags, dependencies, DDL export and compare.

### PL/SQL Test

In the Object Explorer, select a procedure, function or package routine and choose **Open PL/SQL Test…** (or **Daxut: Open PL/SQL Test**). Select the overload if needed and click **Run**.

- Supported: scalar text, number, date, Boolean, RAW and CLOB parameters (IN, OUT, IN OUT), function return values and OUT REF CURSOR. Records, collections and IN REF CURSOR are rejected with an explanation. Optional parameters can be omitted with **Use Oracle default**.
- Results show return values, cursor results, elapsed time and DBMS_OUTPUT.
- **Save parameter set** stores the input locally; sensitive values are omitted.
- Tests run in the SQL work session without automatic commit. Internal commits of the routine remain in effect.

### PL/SQL debugger

Start via **Daxut: Start PL/SQL Debugger…**, the statement action or the VS Code **Run and Debug** view. In the SQL editor, select exactly one anonymous BEGIN/DECLARE block that calls stored routines.

- **Daxut: Open Debug Source** shows the database version of a routine for setting breakpoints. **Daxut: Compile with Debug Information** explicitly compiles the object in the compile session.
- Supported: breakpoints, stepping, call stack, local variables and watch (names, record fields, numeric collection indexes). Conditional breakpoints, logpoints and changing variables are not supported.
- The debugger uses Oracle `DBMS_DEBUG` with two dedicated sessions (target and control) and optionally a third, read-only observer connection. Open changes are rolled back at the end.
- Requires EXECUTE on `DBMS_DEBUG`, `DEBUG CONNECT SESSION`, appropriate DEBUG/EXECUTE privileges and debug information in the program. Target and control session must use the same RAC instance.
- **Compile protection:** Before detected PL/SQL changes and compilations, the Workbench stops all of its own debuggers and waits until their connections are closed. The observer stops the debugger when external library cache blocking or changes to known debug objects are detected.

### PL/SQL profiler

**Daxut: Open PL/SQL Profiler** or the statement action on an anonymous block opens the profiler with the sections **Start a new profiling run**, **Program units** and **Most time-consuming lines**.

- **Execute and profile block** runs the block through `DBMS_PROFILER` in its own session. Open changes made by the block are rolled back before the profiling data is saved; the code's own commits remain in effect.
- It shows saved runs, units, line executions and times in milliseconds, the up to 100 most time-consuming lines and the current source. JSON export is available.
- Prerequisites are the tables `PLSQL_PROFILER_RUNS`, `PLSQL_PROFILER_UNITS`, `PLSQL_PROFILER_DATA`, the sequence `PLSQL_PROFILER_RUNNUMBER` and EXECUTE on `DBMS_PROFILER`.
- **Review setup script …** opens a reviewable PL/SQL script that only creates missing profiler objects of your own and keeps existing profiling data. It is not executed automatically and refuses to run with an open transaction. A generic version is included as `sql/setup-profiler.sql`.

## Comparison

### Compare object definition

**Daxut: Compare Object Definition…** opens a readable comparison as a sub-tab of the source connection. For packages and types, the **Specification** can be compared specifically.

### Compare schemas

**Daxut: Compare Schemas…** compares selected object types between two connections or two schemas of the same connection. The list shows identical, different, missing and target-only objects as well as read errors; double-click opens a DDL diff with **Source** and **Target**.

- **Open synchronization script for this object…** or **Open synchronization script for all differences…** creates an editable SQL draft in a SQL window of the target connection. Nothing runs until you execute it.
- Program sources are generated as CREATE OR REPLACE, structural changes via `DBMS_METADATA_DIFF`. Extra target objects are kept by default; DROP statements require an explicit selection.
- DDL may implicitly commit and remove data when executed – review scripts first.

### Compare table data

**Daxut: Compare Table Data** (object menu of tables or Command Palette): choose the target connection, schema and table, select key columns (primary key preselected) and optionally a WHERE condition applied to both sides.

- Columns and data types must match; duplicate keys or exceeded row limits abort the comparison.
- The result list shows required INSERTs, UPDATEs and DELETEs; a row diff shows both records.
- Synchronization scripts open in the target connection, contain **no automatic commit** and check the previously read target state. DELETEs are generated only on explicit selection.

## Monitoring and DBA

All monitoring views use the separate monitoring session and remain usable while SQL is executing.

### Blocking & long SQL

**New window → Blocking & long SQL** or **Daxut: Open Blocking & Long SQL**.

- **Blocking** shows current wait chains: blocking and waiting sessions with instance/SID/serial#, user, wait event, wait time, SQL ID, machine and module. Invisible blockers are marked; cyclic snapshots are not proof of a deadlock.
- **Long SQL** shows active SQL executions above a configurable minimum duration (default 30 seconds). The duration includes wait time and is not CPU time.
- Manual refresh or auto-refresh (5/10/30/60 seconds). For the selected session, an SQL preview (up to 1,000 characters) can be copied into a SQL window as a draft.
- Reads `GV$SESSION` and `GV$SQL`, falling back to `V$SESSION`/`V$SQL` with a notice if privileges are missing.

### Session Explorer

**Session Explorer** (person-with-magnifier icon, **New window → Session Explorer** or **Daxut: Open Session Explorer**) shows the session list at the top and the detail tabs **Session**, **SQL**, **Waits**, **Locks**, **Statistics**, **Long Ops**, **I/O**, **Open cursors**, **Used objects** and **Undo / transaction** below.

- Filters for **User sessions**, **Active sessions**, **Your sessions** and **All sessions**, plus **Top Sessions** and **With running Long Ops**; sorting, text search and auto-refresh.
- Right-click a session: **End session …**, **End session immediately …**, SQL trace on/off, refresh, copy, print and export (CSV/TSV/HTML/XML/JSON). Detail rows also offer a single-record view.
- **Ending sessions:** For Oracle, `ALTER SYSTEM KILL SESSION` is used; for Amazon RDS for Oracle, `rdsadmin.rdsadmin_util.kill`. The platform follows the connection setting **Database platform** (default: automatic detection). Before ending a session, the target user, SID, SERIAL#, instance, platform and command are shown; the target session is re-checked immediately beforehand. The Workbench's own monitoring/administration session cannot be ended.
- Ending sessions and tracing use the administration session and require ALTER SYSTEM or EXECUTE on `DBMS_MONITOR`.
- The list is based on `V$SESSION`; missing privileges for individual tabs are reported only there.

**Top Sessions** shows the largest consumers among user sessions. **Metric**: CPU time (seconds), logical/physical reads and writes (blocks), redo or PGA memory (bytes). **Increase since last measurement** compares two measurements (**Measure again**, refresh or auto-refresh); **Total since session logon** ranks by session totals. PGA is always a **Current value**. Requires `V$SESSTAT` and `V$STATNAME`.

**Long Ops** shows the work steps reported by Oracle with a progress bar, work, elapsed time and **Estimated time remaining (s)**. **Running work steps only** or **All work steps for this session** selects the scope. Only instrumented operations appear; the remaining time refers to the work step, not to the entire call. Requires `V$SESSION_LONGOPS`.

Further tabs and their additional read privileges:

| Tab | Content | Views |
| --- | --- | --- |
| I/O | counters since session logon | `V$SESS_IO` |
| Open cursors | SQL ID, cursor type, short SQL text, **Last executed** (includes cached cursors) | `V$OPEN_CURSOR` |
| Used objects | objects currently held in the library cache, not an access history | `V$ACCESS` |
| Undo / transaction | active transaction, undo segment, undo blocks and records | `V$TRANSACTION`, `V$ROLLNAME` |

**Customize Session Explorer …** manages **Session Lists**, **Detail Views** and **Actions**: add, remove and reorder entries and provide your own SQL. A JSON expert view is also available. Lists use the monitoring context (`:username`, `:sid`, `:inst_id`); details and actions use the columns of the selected session (for example `:sid`, `:serial`). Custom actions show their SQL for confirmation before running via the administration connection; open changes there have their own commit/rollback menu entries. The configuration applies to all connections.

### SQL Optimization

**Daxut: Open SQL Optimization** or the statement action on a SELECT query takes the query as editable input; opening executes nothing.

- Compare with your own variant or a generated ALL_ROWS, FIRST_ROWS(100) or NO_PARALLEL hint variant. Both must use the same bind names.
- **Compare estimated plans** uses EXPLAIN PLAN and `DBMS_XPLAN` in a separate session and shows plan steps, costs, row counts, predicates and review hints. Optimizer costs are relative estimates, not run time.
- **Run benchmark** actually executes the original and the variant after confirmation (1 to 5 repetitions, alternating order, read-only snapshot) and shows **Measured SELECT runs** and **Median client elapsed time (ms)**. Results are compared using checksums; non-comparable runs are labeled as such.
- **Open variant in SQL window** copies the text without executing it. The JSON report contains no bind values.

### DBA dashboard

The **DBA dashboard** (database button in the connection tab or **Daxut: Open DBA Overview**) groups read-only reports; each section is also available as a **Daxut: DBA: …** command. The reports do not change objects, start backups or grant privileges.

| Section | Content |
| --- | --- |
| Storage overview | tablespaces, data files, temp files, TEMP usage and Fast Recovery Area |
| RMAN Backups | jobs in the period, last successful backup per type, running/notable operations |
| Object usage | last observed activity, data sources, dependencies, review candidates |
| Optimizer statistics | missing, stale and locked statistics |
| Alert Log | messages by period, type and search text/ORA code |
| Privilege analysis | direct and role-based grants, role paths, PUBLIC |
| Data Guard | role, transport/apply lag, archive destinations and messages |

- Filters belong to the respective section; reload after changing them. Results are limited per section (at most 5,000 rows); search filters loaded rows only. **Report as JSON …** exports the loaded state.
- **Prepare statistics script** opens a reviewable `DBMS_STATS.GATHER_TABLE_STATS` script for the selected table without running it.
- Privilege errors are shown on the affected section. All reports are snapshots and do not replace a restore test or full operational monitoring.

**Object usage / cleanup candidates** (also **Daxut: Object Usage / Cleanup Candidates**) filters by schema, object type and look-back period (default 90 days). Sources include `DBA_OBJECTS`, `DBA_INDEX_USAGE`, the SQL cache, `UNIFIED_AUDIT_TRAIL`, `DBA_TAB_MODIFICATIONS` and `DBA_DEPENDENCIES` (each with an ALL fallback). **Usage unknown** and **Last evidence predates range** are review candidates only – cache aging, audit rules and infrequent jobs limit the evidence. There is no delete action.

### Other tools

- **Daxut: Database Reports:** invalid objects, compiler errors, schema overview, table statistics, own privileges and sessions; custom SELECT reports from SQL files.
- **Daxut: Scheduler Jobs:** read-only overview of jobs and job runs.
- **Daxut: Create Routine Call Template:** creates an editable call script from `ALL_ARGUMENTS`.
- **Daxut: Open Tools** and **Daxut: Help and Features** provide overviews of the features.

## Data import

**Daxut: Import CSV/Excel Data** or the table action in the Object Explorer opens a preview with target column mapping after you choose a file.

- Formats: UTF-8 CSV/TSV (BOM, quotes, multi-line fields, delimiter choice) and XLSX with sheet selection. Legacy XLS files and formula cells are rejected.
- Limits: 16 MiB file, 64 MiB unpacked XLSX, 20,000 data rows, 256 source columns, 250,000 cells.
- For each target column: a source column, always NULL or the column default. Empty values, a NULL marker, decimal separator and date format (ISO/German) are configurable. Scalar text, number, date and RAW columns are supported; LOBs and time zone types are not.
- **Validate mapping and all rows** checks the entire import before the first INSERT and reports errors with source row and target column.
- **Import now** writes batch INSERTs into the SQL work session – without automatic commit and without upsert. On error or cancel, it rolls back to the import savepoint; previously open changes remain.
- XLSX files are read in an isolated process with memory and time limits, without network or write access. On macOS an operating system sandbox is added; if it is unavailable, XLSX is rejected with an error message (CSV/TSV remain available).

## Backing up and transferring settings

From the Command Palette, the tools menu or the Object Explorer overflow menu:

- **Daxut: Workbench Settings: Choose sections and a backup file format…** (export)
- **Daxut: Workbench Settings: Select a backup file and review the import…** (import)
- **Daxut: Workbench Settings: Review and restore the state before the last import…** (undo)

**Export:** Selectable sections include connection profiles with colors and order, Workbench configuration, Explorer filter and sorting, column arrangements and widths, view preferences, SQL templates, saved parameter sets, favorites and custom session queries. Open drafts of the current workspace are optional. Result data, sessions, transactions, bind values, trace buffers and the SQL history are not backed up.

- **JSON** stores the settings readably; the **encrypted backup** protects the file with a backup password of your choice (at least eight characters, AES-256-GCM with scrypt).
- **Database passwords are never exported** and must be entered on the target machine.

**Import:** The file is validated completely first. Choose **Merge** (existing settings take precedence) or replace selected sections. A preview shows entry counts and concrete changes. Paths from another operating system are offered for adjustment. Before applying, an encrypted local backup is created automatically (the five most recent are kept). Imported profiles are neither connected nor executed.

## Key settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `daxutWorkbench.language` | `auto` | language of the Workbench views (`auto`, `de`, `en`) |
| `daxutWorkbench.maxRows` | 1000 | page size of normal SQL results (at most 2,000) and row limit of other views |
| `daxutWorkbench.objectLimit` | 500 | objects per Explorer category |
| `daxutWorkbench.objectExplorer.autoRefresh` | `true` | background refresh of the Object Explorer |
| `daxutWorkbench.objectExplorer.autoRefreshInterval` | 60 | wait time in seconds (5–86400) |
| `daxutWorkbench.recordHistory` | `true` | record SQL history |
| `daxutWorkbench.historyLimit` | 100 | maximum history entries (0 stores nothing) |
| `daxutWorkbench.dbmsOutput.enabled` | `true` | enable DBMS_OUTPUT |
| `daxutWorkbench.dbmsOutput.bufferSize` | 0 | buffer size in bytes, 0 = unlimited |
| `daxutWorkbench.waitPromptSeconds` | 15 | wait prompt after seconds, 0 = off |
| `daxutWorkbench.callTimeout` | 0 | timeout per network call in ms, 0 = unlimited |
| `daxutWorkbench.tnsAdmin` | empty | default directory containing `tnsnames.ora` |
| `daxutWorkbench.clientLibDir` | empty | Instant Client path for Thick mode |
| `daxutWorkbench.sqlplusPath` | `sqlplus` | path to SQL*Plus |
| `daxutWorkbench.tnsColorRules` | four rules | color rules for TNS aliases |
| `daxutWorkbench.sqlTrace.maxEntries` | 5000 | trace entries per connection (100–20000) |
| `daxutWorkbench.sqlTrace.maxMemoryMiB` | 32 | trace memory per connection (1–128) |
| `daxutWorkbench.managementPackWarning` | `true` | notice before SQL that accesses licensable Diagnostics Pack or Tuning Pack objects |
| `daxutWorkbench.requireEncryptedTransport` | `false` | allow encrypted connections only |
| `daxutWorkbench.format.keywordCase` | `upper` | keyword case when formatting |
| `daxutWorkbench.format.tabWidth` | 2 | indentation width when formatting |

## Keyboard reference

**Ctrl** means the Control key on macOS as well; **Cmd** means the Command key.

| Action | macOS | Windows/Linux | Scope |
| --- | --- | --- | --- |
| Execute selection or statement | F8, Ctrl+Enter, Cmd+Enter | F8, Ctrl+Enter | Workbench SQL editor and SQL/PL/SQL files |
| Execute entire script | Cmd+Shift+Enter | Ctrl+Shift+Enter | Workbench SQL editor and SQL/PL/SQL files |
| Estimated execution plan | F5, Ctrl+Shift+E | F5, Ctrl+Shift+E | Workbench editors and SQL/PL/SQL files |
| Result preview at the statement | F9, Shift+Enter | F9, Shift+Enter | internal SQL window only, also from the result view |
| Save as file | Cmd+S | Ctrl+S | Workbench editor |
| Format | Cmd+Shift+F | Ctrl+Shift+F | Workbench editor |
| Find in editor | Cmd+F | Ctrl+F | Workbench editor |
| Open suggestions | Ctrl+Space | Ctrl+Space | Workbench editors, SQL Console |
| Go to definition | F12, Cmd+Click | F12, Ctrl+Click | Workbench editor |
| References | Shift+F12 | Shift+F12 | Workbench editor |
| Symbol picker | Cmd+Shift+O | Ctrl+Shift+O | Workbench editor |
| Navigate back/forward | Alt+Left/Right | Alt+Left/Right | Workbench editor |
| Move column | Alt+Shift+Left/Right | Alt+Shift+Left/Right | result grid (focused header) |
| Move connection/main category | Alt+↑/↓ | Alt+↑/↓ | Object Explorer |
| Context menu on detail rows | Shift+F10 | Shift+F10 | Session Explorer |

- **SQL/PL/SQL files:** The shortcuts apply only with editor focus and the language IDs `sql` or `oracle-plsql`. There they override VS Code defaults (F8 next problem, F5 start debugging, Ctrl+Shift+E Explorer on Windows/Linux). Native Daxut commands can be rebound in VS Code Keyboard Shortcuts.
- **Workbench windows:** The embedded editor has its own key bindings, which VS Code keyboard shortcuts do not change.
- **SQL Console:** F8 or Ctrl/Cmd+Enter execute the entire input, or on the **Script** page the entire script.
- Menus can be operated with the arrow keys, Home/End and Escape; Escape returns focus to the trigger.

## Security and privacy

- **Passwords** are stored in VS Code SecretStorage, connection data without passwords in local user storage. Passwords are never exported.
- **Local state** (SQL drafts, history, connection metadata, diagnostics journal) is encrypted with AES-256-GCM; the key is kept in SecretStorage and is not synchronized. This protects stored files, not the running VS Code process.
- **SQL history** contains executed SQL including entered bind values, also those marked as sensitive. Pause recording or use **Daxut: Clear SQL History** if needed.
- **Masking:** Trace, bind dialogs, commit review and settings export detect password, secret and token names and hide their values. Arbitrary confidential free text and literals cannot be detected reliably.
- **Print views** are created with private file permissions and removed shortly afterwards.
- **Server limits:** The database user's privileges remain the authoritative security boundary. The client cannot prevent commits inside PL/SQL.
- The extension contains **no telemetry** and sends no SQL code to AI providers.
- Licenses of the included third-party components are provided with the package in `THIRD_PARTY_NOTICES.txt`.

## Troubleshooting

- **Connection loss (`ORA-03113`, `NJS-500`, `DPI-1080`):** Use **Reconnect** and then check the transaction state. **Show diagnostics** or **Connection Diagnostics** show interruption details and matching alert log messages. Investigate recurring interruptions using server and network logs as well.
- **Long-running calls:** Choose **Keep waiting** or **Cancel** in the wait prompt. `daxutWorkbench.callTimeout` is unlimited by default; connection setup uses 60 seconds unless a timeout is set.
- **Thick mode / Instant Client:** The library must match the platform and architecture of the extension host (`libclntsh.dylib`, `oci.dll`, `libclntsh.so`). If the driver was already used in Thin mode in this window, run **Developer: Reload Window** and test or open this connection first. On Linux, the client must be on the library search path before VS Code starts (for example via `ldconfig`).
- **Connection rejected because of transport:** With `daxutWorkbench.requireEncryptedTransport` enabled, configure TCPS or Oracle Net encryption; for verification, your own session must be readable in `V$SESSION_CONNECT_INFO`.
- **ORA-31603 when opening a definition:** Missing DDL metadata privileges; the Workbench then shows a labeled reconstructed definition. DDL export and schema synchronization require the original definition.
- **Execution plan fails:** A usable `PLAN_TABLE` is required. Older `PLAN_TABLE` structures are supported; missing optional columns are shown as a limitation.
- **Missing read privileges in monitoring or DBA views:** The message appears in the affected view or section; other areas remain usable. Required views are listed in the respective sections.
- **Profiler reports missing tables:** Open **Review setup script …**, review it and run it.
- **DBMS_OUTPUT appears only at the end:** Oracle returns the output only after the database call has finished.
- **Language change has no effect:** Reload the window after **Daxut: Select Language …**.

---

Oracle is a registered trademark of Oracle and/or its affiliates. Daxut Workbench is an independent project and is not affiliated with or endorsed by Oracle.
