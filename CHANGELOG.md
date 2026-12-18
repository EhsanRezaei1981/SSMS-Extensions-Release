# Changelog

Every released version, newest first.

Versions are date stamped: `yyyy.MMdd.<major>.<minor>`, so `2026.903.1.2` is the second release
of 3 September 2026. The day is one number because a VSIX version holds exactly four of them.

---

## 2026.1218.1.1

**Added**

- **Peek Definition, on Alt+F12.** Asked for in a review: checking what a procedure does meant
  opening a new query window just to read it, then closing it again. Alt+F12 now shows the
  source of the procedure, function, view or trigger under the caret in a panel over the editor,
  just below the name — scrollable, in the editor's own font and colours, with **Ctrl+C** copying
  the selection (or everything), **Ctrl+A** selecting it all and **Esc** going back to the editor.
  It shows the definition exactly as stored, `CREATE` and all, because it is for reading; **Open
  in new window**, or F12 inside the panel, carries on to F12's window as `ALTER`. It opens at
  once and fills in when the server answers, and says why when there is nothing to show. Also on
  **Jarvis ▸ IntelliSense ▸ Peek Definition**, and with Go To Definition on the editor's right
  click menu under Jarvis.
- **A Definition button on the hover panel**, for views, procedures and functions. It opens the
  same panel in place of the hover one, and reads from the server only when pressed — the hover
  panel itself still asks the server nothing. A procedure with no parameters, which used to get
  no hover panel at all, now gets one with the button on it.
- **`dbo.` can be left unwritten.** Asked for in the same review. **Tools ▸ Options ▸ Jarvis ▸
  IntelliSense ▸ Write dbo. in front of names**, on by default; turned off, the list shows and
  inserts `Orders` rather than `dbo.Orders`, and Tab stops writing `dbo.` in front of a bare
  name, going straight on to the join or the column list instead. Other schemas are still
  written, and so is `dbo.` where leaving it off would change the meaning: a scalar function,
  which SQL Server only calls by its two part name; an `sp_` name, which is looked for among the
  system procedures first; and a name another schema also holds. A `.jarvis-sqlformat` file can
  set it for a team with `WriteDboSchema = false`.

**Fixed**

- **F12 looks in the database the script means.** A three part name such as
  `Reporting.dbo.usp_Totals` was looked up in whatever database the window was connected to, and
  a `USE` above the caret was ignored altogether — so F12 opened a same named procedure from the
  wrong database, or said there was none. Both are honoured now, as they already were by the
  completion list. When the definition comes from a database other than the window's, the script
  opens with `USE [Reporting];` and `GO` at the top, so running it changes the copy it came from.
  `Reporting..usp_Totals` works too, and a four part name on a linked server is declined rather
  than looked up locally. The hover panel finds names the same way.

**Changed**

- **F12 reads the definition in the background.** It used to wait on the server with the UI
  thread, so a slow server — or a connection timeout running its full length — froze the whole
  of SSMS until it answered. If the window in front has moved to a different server by the time
  the answer arrives, the definition is not opened, and the status bar says so: the new query
  window would have been connected to the wrong server.
- **Shortcuts added between releases are assigned straight away.** The pass that assigns them
  ran once per version, so a shortcut added by a build with the same version number was never
  assigned. It now runs again whenever the list of shortcuts changes too.

## 2026.904.1.1 to 2026.1021.1.2

These releases went out without headings of their own, so their changes are listed together.

**Changed**

- **Map provider API keys are encrypted at rest.** They were written to the settings store
  exactly as typed, which left a billable credential sitting in clear text under HKCU — readable
  by anything running as you, and carried along by every settings export, roaming profile and
  backup that ever touched it.
  Each key is now encrypted with DPAPI under your Windows account before it is stored, behind a
  `jarvis:enc:v1:` marker, and the options box reads back as ciphertext: that is the key
  encrypted, not a mask over it. It is decrypted only to be sent to the provider when a map is
  drawn or an address is looked up, which is what a key is for.
  **A key saved before this keeps working.** It is read as it stands, used as it stands, and
  rewritten encrypted the next time Jarvis starts — nothing to re-enter, and no map goes blank
  over it.
  What DPAPI costs is that the blob belongs to one account on one machine. A settings store
  carried to another machine, or opened under another Windows login, holds a key nothing there
  can decrypt — so rather than claim no key was entered, which is plainly untrue with one
  sitting in the box, the map says what actually happened: *"TomTom has a key saved, but it was
  encrypted for a different Windows account or a different machine, so it cannot be read here
  and this is OpenStreetMap. Enter the key again under Tools, Options, Jarvis, Map."* The map
  draws OpenStreetMap meanwhile, so the geometry is still on screen while the key is sorted out.

- **The house style is the river again.** Reported against a membership query that came back as
  three hundred-character `CASE` lines and a column of joins nobody could scan.
  Four settings of Jarvis Standard moved, and together they are the style the scripts this
  formatter was taken from are actually written in:
  **leading commas**, two columns left of the item column, so every item starts in the same
  one and adding a name to a list touches one line in the diff instead of two;
  **clause keywords padded to a common width**, so every clause body in a statement starts in
  one column and a join hangs under the table it joins to rather than joining that river;
  **the `ON` on the join line**, because which two tables meet and the first thing that makes
  them meet is one line to read; and
  **every `CASE` laid out**, fitting or not, because a `CASE` is the decision the query makes
  and its arms are what anyone reading has come to check.
  Anyone on Jarvis Standard picks this up on the next format — the profile is stored by name,
  not as a copy of its settings. Jarvis Custom is untouched, and so are Compact, River and
  Light. Every one of the four is a switch on **Tools ▸ Options ▸ Jarvis ▸ Style** for anyone
  who wants a piece of it back.
- **A join's `ON` is broken at each condition too.** It used to be the one predicate left whole,
  on the grounds that a join is one thought about how two tables meet. A join carrying three
  conditions is three thoughts — and with the `ON` now up on the join line, a second condition
  pushed the line well past the margin. Each join anchors its own conditions, so a join that
  follows a long predicate still comes back to the `FROM` column instead of walking further
  across the page behind it.

- **Columns come back through the alias.** Reported against
  `SELECT * FROM dbo.TableRoadCrossings t1 WHERE Deleted = 1`: the list offered `Deleted`, so
  the alias had to be typed in front of every column by hand.
  Qualifying was tied to there being more than one table in scope — the case where a prefix is
  the only way to tell two same named columns apart. But an alias is written to be used, and a
  single aliased table is exactly the query where leaving the columns bare means going back over
  them. A table carrying an alias now qualifies its columns whether it is alone in the statement
  or not; a table without one is still left bare, since the only prefix on offer would be the
  table name. Filtering is unchanged, so `Del` still finds `t1.Deleted` — the alias is written in
  front of what you accepted, not something you have to type past. An `INSERT` column list stays
  bare, where a qualified name does not parse.

- **The map always opens.** It used to refuse with a message box when there was no results grid,
  no spatial column, or nothing drawable in one. That was wrong twice over: the map is worth
  having for the address search on its own, and a box saying "no geometry here" leaves somebody
  nowhere to go next. The window now opens either way and says in its own pane what is missing
  and what to do about it.
- **The list still works after a sub-query has closed.** Reported against an `ON` predicate
  carrying an `EXISTS (...)`: everything after the closing bracket offered nothing, so
  `and t5.` gave an empty list where the columns of `t5` belonged.
  The search for the statement the caret is in walks backwards, and a sub-query's own `SELECT` is
  a statement starter like any other — so the walk stopped there and read the rest of the
  statement as *that* one. The clause came out as the sub-query's `WHERE`, the only table in
  scope was the sub-query's, and the alias in front of the caret resolved to nothing. A bracket
  that has already closed is now stepped over whole. A bracket that is still **open** is not, so
  the caret inside a sub-query still gets the sub-query.
  It was never only about `EXISTS`: `WHERE x IN (SELECT ...) AND t.` and a scalar sub-query in a
  `SELECT` list were equally blind.
- **Typing `[` no longer empties the completion list.** Reported against
  `exec [Lic].[Lic_Sp_...`, which offered nothing: the moment the second bracket was typed the
  qualifier was lost and the list fell back to keywords. It was not an EXEC problem —
  `SELECT * FROM [Sec].[` and `FROM Sec.[` were just as broken.
  An unterminated `[` has no end for the lexer to find, so the name it produces runs to the end
  of the script and swallows the dot and the schema in front of it. The qualifier is now read
  from the text for that case, which is precisely the case the tokens cannot describe. A `[`
  with nothing in front of it is still not a qualified name, so it goes on offering the whole
  catalogue.
- **One house style. Jarvis Gold is retired and Jarvis Standard is that style.** Gold was the
  aligned, one-per-line style under a second name, sitting beside a plainer Standard that existed
  only because it was what the formatter could do first. Two house styles is one too many.
  **Anybody who had Gold selected is moved to Standard** the next time Jarvis starts: the setting
  stored a 5, and with the value gone it reads back as a profile the enum does not define, which
  is exactly what the migration looks for — otherwise the options page would show a blank profile
  and the formatter would quietly fall through to a default. The number is not reused, and the
  name still resolves on the command line and in a `.jarvis-sqlformat` file, so a checked-in team
  style or a build script passing `--style "Jarvis Gold"` keeps working instead of failing on a
  profile that went away.
- **A derived table's columns are offered.** `drv_01.` answered with nothing: a derived table was
  recognised and then skipped everywhere, because its columns are in no catalogue — the table
  exists only in the query that defines it. They are now read from its own `SELECT` list, by the
  rule a reader uses: the name of an item is the last word in it. That covers a bare column, a
  qualified one (`t1.CrossingID` is `CrossingID`), and an alias written with `AS` or without,
  which is how `COUNT(1) COUNT` and `MAX(t1.CrossingID) CrossingID` get their names.
  A call's own name is not taken as the name — `COUNT(*)` produces nothing the server would name
  either — and nor is an expression like `a + 1`. Those are passed over rather than guessed at.
  A `SELECT` nested inside the derived table names itself, not its parent, and a comma inside a
  call does not split an item.
  The columns are in scope unqualified as well, so a `SELECT` list above the derived table offers
  them without the alias.
- **A commented out column lines up with the columns around it.** A `--` line inside a `SELECT`
  list went to the far left, and the line after it inherited that position — so commenting one
  column out threw the *next* one out of the list as well, and the alignment only recovered at
  the one after that. Commenting a column out is how people try things, so it happened
  constantly.
  The list lines its items up at a column while a comment was being placed at an indent level;
  the two are only the same thing until alignment moves a line right. A comment inside a broken
  list now takes the list's column. Between clauses — a commented out `JOIN`, say — there is no
  column to line up with, and those stay at the left where they were.
- **IntelliSense reaches into another database.** `Reporting.dbo.` offered nothing, because the
  catalogue holds exactly one database — four `sys.*` queries run inside the one the window is
  connected to. A three part name now sends the lookup to the database it names, on the same
  server and the same login, and the schema in front of the caret is read there. Bracketed and
  mixed forms count too: `[Lesley_Data].[dbo].[`, `Reporting.[dbo].`.
  Each database gets its own cached snapshot, because the cache is keyed on server *and*
  database — so the first name into a database pays for reading it and nothing after that does.
- **The selected row in the completion list is visible.** The list never takes keyboard focus —
  the caret stays in the editor, which is the point of it — and WPF paints the selection of an
  unfocused list in its *inactive* colour, a pale grey that says "this was selected once" rather
  than "this is what Enter will insert". On a popup where the selection is the only thing that
  matters, it was close to invisible. The row now has a template whose selected state does not
  depend on focus, painted in the shell's own selection colours so it follows the theme.
- **A note written beside a parameter stays beside it.** A comment after the comma of a list
  went to a line of its own, taking the comma with it — so the note explaining `@PageIndex`
  ended up introducing `@PageSize`, and a procedure header turned into an alternating column of
  parameters and lone commas. A comment is kept with the line it was written on, and that is
  decided by whether the line being built still has anything on it: the comma broke the line
  first, so by the time the comment was reached the answer was no. It is now written before the
  break.
- **`NVARCHAR(MAX)` in a parameter list, not `NVARCHAR (MAX)`.** A procedure's parameters are
  written without brackets of their own, so every bracket in the list sits at statement level and
  was read as the *definition's* own bracket — the one that is deliberately padded. A data type's
  size is never that bracket. `DECLARE` and `CREATE TABLE` were always right, which is what made
  it look like a rule about parameters rather than a rule about brackets.
- **A broken bracket indents from the line that opened it.** `MIN(x) OVER (PARTITION BY ...)`
  hanging off a column at column 21 put its list at column 4 — to the *left* of the expression
  that owns it — and its closing bracket at column 0.
  Indent level and visual column are the same thing until alignment moves a line right: a column
  list aligned under its first item has an indent level of one and a content column of twenty-one,
  and a bracket opened there was measuring from the level. It now measures from the line, so the
  contents sit under whatever owns them and the closing bracket returns to it. Where a line has
  not been moved, the two agree and nothing changes.
  A sub-query inside such a bracket is a separate matter and is unchanged: its contents are laid
  out by its own clause rules, which still work in indent levels. The house style aligns those
  brackets rather than breaking them, so it does not arise there.
- **No semicolon between a CTE and the statement that uses it.** `WITH A AS (...)` followed by
  `INSERT INTO #Dups ... SELECT ... FROM A` came back terminated after the CTE — two statements,
  neither of which runs: the first defines something nothing uses, the second names a table that
  no longer exists. A common table expression can feed an `INSERT`, `UPDATE`, `DELETE` or `MERGE`
  as readily as a `SELECT`, and only the `SELECT` was allowed to stay with it.
  The consuming statement also starts its own line now, level with the `WITH`, instead of sitting
  against the closing bracket of the last expression where the eye reads it as part of one.
  Once that keyword is seen the statement stops calling itself a `WITH` and becomes what it
  really is, so the `SET` of a `WITH ... UPDATE` stays with its UPDATE while a `SET` after a
  `WITH ... SELECT` is still a statement of its own. Inside a `MERGE`, `WHEN MATCHED THEN UPDATE`
  and `WHEN NOT MATCHED THEN INSERT` remain clauses rather than statements.
- **A large result set draws on the map.** "The map could not start: Value does not fall within
  the expected range", beside a layer panel that had read all 1,656 records perfectly. The page
  carries the shapes inside it and is handed to the browser control with `NavigateToString`,
  which is capped at **2 MB** of UTF-8 and throws past it — with a message that names neither the
  limit nor the size, and reads like a fault in the data or the install. It was neither: it was
  simply too much geometry for one string.
  A page over the cap is now written to a file and the control pointed at that instead, and the
  file is removed when the window closes. Under the cap nothing touches the disk, which is the
  ordinary case and the one that always worked. If writing the file fails too, the message says
  how large the page was and what to do about it — draw fewer columns, or lower **Most shapes to
  draw**.
- **The map starts, and stops closing itself.** Two symptoms, one bug: "The map could not start:
  Value does not fall within the expected range" beside a perfectly good layer list, and — other
  times — the window vanishing with no message at all.
  The map runs on a thread of its own, and the window's Loaded handler starts the browser control
  during `Show()`. WPF installs the thread's synchronisation context only once the dispatcher is
  running, which is *after* that. With none installed, every `await` resumed on a thread pool
  thread; a thread pool thread is MTA, so the WebView2 asked to initialise there refused with
  `E_INVALIDARG`, and every later touch of a WPF object from that thread threw — killing the
  thread and taking the window with it, silently. Both faces of it depended on timing, which is
  why neither happened every time.
  The context is now installed before anything on that thread can await. The Loaded handler is
  also guarded: it is `async void`, so anything escaping it went to the thread as an unhandled
  exception and the window simply disappeared.
  Starting the browser also falls back to sharing the profile already open in SSMS if a profile
  of its own is refused, each attempt on a fresh control — a WebView2 whose initialisation has
  failed cannot be initialised again — and if both fail, the message now says what each one said.
- **A call is written tight: `STRING_SPLIT(@Keys)`, not `STRING_SPLIT (@Keys)`.** The space
  between a name and its bracket came from the retired Gold profile and is the one thing about
  it that surprised everyone who read the output — everywhere else in the language, and in every
  other formatter, a call is tight. Data types were already tight and stay that way.
- **Each `AND` and `OR` of a WHERE or HAVING takes its own line, whether or not it would have fitted.** Gold kept them with the predicate,
  on the grounds that a condition reads as one thought; in practice it produced lines nobody
  could read — `WHERE a = 1 AND b = 1 AND EXISTS (...)` gives no way to find, change or review a
  single condition, and a diff of it reports only that the line changed. This is the one thing
  the retired plainer profile did better, and it is what Standard does now.
  It breaks whether or not the clause would have fitted. Breaking only a predicate that has run
  out of room leaves three conditions on one line inside a 200 column margin, which is the same
  unreadable line for the same reason — this is to a predicate what one item per line is to a
  column list. There is a switch for it, **One condition per line**, under
  **Tools ▸ Options ▸ Jarvis ▸ Style**.
  The `ON` of a join keeps Gold's rule and is **not** broken up: the predicate goes on its own
  line under the join, but stays whole there. It is one thought about how two tables meet, and
  splitting a two condition join over three lines buys nothing.
- **F12 opens a module as `ALTER`.** SQL Server stores what was originally typed, so every
  definition came back beginning `CREATE` — and running it straight back fails with "There is
  already an object named ...", which says nothing about what the author actually did. Opened to
  be read that was fine; opened to be edited it was the one word that had to be changed by hand
  every single time.
  Only the keyword that opens the module is touched. A `CREATE TABLE #t` in the body and the word
  in a header comment are left exactly as they are — it works on the lexed script rather than on
  the first "CREATE" the text happens to contain — `CREATE OR ALTER` collapses to `ALTER` rather
  than becoming `ALTER OR ALTER`, and the replacement takes the case of the word it replaces, so
  a lower case definition does not come back with one shouted word in the middle of it. Turn it
  off under **Tools ▸ Options ▸ Jarvis ▸ General ▸ Open definitions as ALTER**.
- **The completion list knows the script's own variables.** Typing `@` now offers what the script
  has declared above the caret — `@PageIndex`, `@UserId` and the rest — with the declared type
  beside each. The catalogue cannot know these; they exist only in the text being typed, so they
  are read from it. Procedure and function parameters count too, and typing `pag` finds
  `@PageIndex` without the `@`.
  Only declarations: a `DECLARE` list and a parameter list. Every other `@name` in a script is a
  *use*, and offering those back would turn a typo into a suggestion and then into a second typo.
  Nothing is offered above its own `DECLARE`, since a variable cannot be used before it exists,
  and `GO` clears the list, because a variable does not survive the batch separator — offering
  one that no longer exists produces a script that only fails when it runs.
- **A statement is terminated before the next one, not only between two SELECTs.** Reported as a
  missing semicolon after a `DECLARE` whose value was a function call; it was in fact every
  `DECLARE` without one. The rule said a `SELECT` begins a statement only when the statement
  before it was *also* a `SELECT`, so `DECLARE @a INT` followed by a query was read as a single
  statement — the `DECLARE` went unterminated and the `SELECT` was pulled up onto its line. The
  same for `SET`, `PRINT` and `EXEC`.
  It is now the other way round: a `SELECT` begins a statement unless the one it stands in can
  genuinely end with it — `INSERT INTO t SELECT` and `WITH cte AS (...) SELECT` — or unless it
  follows `AS`, a comma, an operator, an opening bracket or a `UNION`, which is where a subquery
  and a union already lived.
- **A call's named parameters go one per line, aligned under the first.**
  `EXECUTE dbo.usp_Do @a = @a, @b = @b, …` came out on a single line, where nothing shows which
  value belongs to which name and a diff of it says only that the line changed. The first
  parameter now stays with the call and fixes the column the rest run down:

  ```sql
  EXECUTE dbJarvisFunctions.Pub.Pub_Sp_GenerateOutputJson @ErrorCode = @ErrorCode
                                                        , @ErrorMessage = @ErrorMessage
                                                        , @OutputJson = @IOJsonParams OUTPUT;
  ```

  The comma leads here even though the house style trails, because the list hangs off the end of
  the procedure's name rather than starting on a line of its own: a trailing comma out at column
  100 is invisible, while a leading one tucked under the first parameter marks the column the
  list is written down. That column is not knowable until the name has been written, so it is
  taken at the first parameter rather than declared in advance.
  Only named-parameter calls: `EXEC dbo.usp_Do 1, 2`, `EXEC ('SELECT 1')` and a single-parameter
  call are untouched. The optional return value is stepped over, so the `@rc` of
  `EXEC @rc = dbo.usp_Do @a = 1, @b = 2` is not taken for the first argument — it is the first
  variable in the statement, and the list would otherwise line up under it with the procedure's
  own name inside it.
- **No semicolon inside an `OFFSET … FETCH` clause.** A paged query came back terminated after
  the `OFFSET`, which split one statement into two — and the second, a `FETCH` with no cursor,
  does not run at all. `FETCH` was on the list of words that always begin a statement, which is
  true of the cursor `FETCH` and not of the paging one.
  The word in front settles it: the paging `FETCH` always follows `ROW` or `ROWS`, the cursor one
  follows the end of the statement before it, and neither `ROW` nor `ROWS` can be an identifier
  in that position because both are reserved. `FETCH` also had to be added to the clause keywords
  to keep its own line under the `OFFSET`, which it had been getting only by being mistaken for a
  statement.
- **Matching brackets are highlighted.** Put the caret after a `(` or a `)` and both it and its
  partner are outlined; the same for a `[bracketed name]`, whose ends are its own first and last
  character. The one *behind* the caret wins over the one in front, since that is where the caret
  sits after typing one.
  The pair comes from the parsed script rather than from counting characters, which is what makes
  it right in ordinary T-SQL: the parenthesis in `'a ) b'` is text and the one in `-- keep (this`
  is a comment, and a counter jumps the eye to either. An unbalanced bracket highlights
  **nothing** — a pair that is not a pair is worse than no pair at all. Turn it off under
  **Tools ▸ Options ▸ Jarvis ▸ General ▸ Highlight matching brackets**.
  Drawn on the editor's existing TextMarker layer rather than one exported through MEF, as the
  rest of Jarvis avoids MEF in the SSMS shell; the whole script is only lexed when the caret is
  actually beside a bracket, so moving through a long procedure costs nothing.
- **A `USE` in the script decides the database.** SSMS reports the database a query window was
  *connected* to and nothing more — its `UIConnectionInfo` has no current-database member at all,
  only the options the connect dialog filled in. So a script opening with `USE Reporting` was
  working against Reporting while every completion, star expansion and hover asked the original
  database about it, and offered the wrong tables without a word. The last `USE` before the caret
  now wins, and it survives `GO`, because a batch separator ends a batch rather than the
  connection. A `USE` inside a comment, a string, a query hint (`OPTION (USE HINT ...)`) or a
  column called `use` is not a switch — each of those would otherwise repoint the whole list.
- **The About box names the connection its catalogue came from** — server, database, then the
  counts. "4,182 objects" said nothing about *which* 4,182, which is the only question worth
  asking when the completion list looks wrong for the tab you are in.
- **List Snippets shows its answer.** It wrote the snippet list to the Jarvis output pane and
  selected that pane — but selecting a pane inside a window that is closed leaves it closed, and
  in SSMS the Output window usually is. So the command wrote a perfectly good list into somewhere
  invisible and looked broken. The Output window is now brought forward, which fixes every other
  message that relied on the same call, including a refused format explaining why it was refused.
- **The shortcuts are assigned, not just declared.** Declaring a key in the `.vsct` only sets a
  *default*, and the shell applies defaults while it is building a keyboard map. On any machine
  that has already run SSMS the map exists — so a shortcut added by a newer version of an
  extension is ignored, in silence: the command appears in **Tools ▸ Options ▸ Environment ▸
  Keyboard** with nothing beside it and the key does nothing.
  The sign of it was in the command names. The keyboard list shows `Jarvis.CopyasFormatted`,
  derived from the button text, where the `.vsct` declares `Jarvis.CopyAsFormatted` — so what the
  keyboard map knows about these commands never came from the `.vsct` at all.
  Jarvis now assigns them through DTE on the first start of each version, looked up by command
  set and id rather than by whatever name the shell derived. **A command that already has any
  shortcut is left alone**, so one you chose yourself is never overwritten, and the pass runs
  once per version rather than every start, so one you deliberately removed stays removed. What
  it set is written to the output pane.
- **Shortcuts for the rest of the menu**: `Ctrl+K, Ctrl+E` export to Excel, `Ctrl+K, Ctrl+V`
  export to CSV, `Ctrl+K, Ctrl+Q` query history, `Ctrl+K, Ctrl+A` format every open document,
  `Ctrl+K, Ctrl+G` copy as formatted, `Ctrl+K, Ctrl+T` edit the snippet file, `Ctrl+K, Ctrl+O`
  options. All in the Ctrl+K family, with letters chosen to miss the standard editor chords —
  `Ctrl+K, Ctrl+C` and `Ctrl+K, Ctrl+U` are comment and uncomment, and K, N, P, W and H belong to
  bookmarks and the task list; taking one of those breaks a key somebody uses all day.
  The style profiles, the toggles, About, Licence and Check for Updates are left unbound because
  they are set or read once rather than invoked, and **Clear Query History** and **Uninstall** are
  left unbound on purpose: a keystroke should not be able to throw away a history or remove the
  extension. The About box also lists the map shortcut now, which it had never mentioned.
- **The download is the `.vsix`, not the zip.** The big download link gave you
  `Jarvis.SSMSExtension-latest.zip` — the extension plus the install scripts — so the shortest
  path to a working install was extract, read, run PowerShell. It now hands over the extension
  itself: close SSMS, double click, start SSMS. Releases carry a fixed
  `Jarvis.SSMSExtension-latest.vsix` alongside the versioned one, because GitHub's permanent
  `releases/latest/download/<asset>` link only resolves when the file is named the same in every
  release.
  **Check for Updates offers the `.vsix` too.** It preferred the zip bundle, which made the
  answer to a one-click "there is an update" notice a zip to extract and a script to run. The
  scripts are still published and still documented — they check SSMS is closed and name the
  process holding it, remove an older copy, and verify the package actually registered — just as
  the second option rather than the first.
- **`SELECT TOP 100 *` expands on Tab again.** Only the single token before the star was
  examined, so TOP's row count hid the SELECT behind it and the star was read as multiplication.
  It now walks back through exactly what the grammar allows — `SELECT [ALL | DISTINCT]
  [TOP expr [PERCENT] [WITH TIES]]` — so `DISTINCT`, `TOP (100)`, `TOP (@n)`, `PERCENT` and
  `WITH TIES` all expand too, and a qualified `o.*` after TOP with them.
  Being strict is the point: a number is accepted only as TOP's own argument, because a rule
  that merely looked for SELECT somewhere behind the star would rewrite `SELECT 100 * 2` into a
  column list. Fixing `WITH TIES` also needed the context analyser, which treated that `WITH`
  as the start of a CTE and so cut the statement in half — the caret then appeared to be in no
  clause at all.
- **The export dialog says how many files or sheets you are about to get**, before the export
  runs rather than after: one worksheet per result set for a workbook, one file per result set
  for CSV, with the split applying to each set separately. With several sets it says "at least",
  because the sizes are measured together and how a limit falls inside any one set is not known
  from there — an honest floor beats a precise number that turns out wrong.
- **Every result set is exported: a sheet each in Excel, a file each in CSV.** A batch returning
  several result sets used to export whichever grid was focused and leave the rest behind
  without a word. Excel now writes one workbook with **one worksheet per result set**
  (`Result 1`, `Result 2`, …) and CSV writes **one file per result set** (`report-1.csv`,
  `report-2.csv`, …) — a workbook holds sheets, a CSV file holds exactly one table, so the two
  formats can only answer this differently.
  Excel's 1,048,575 row ceiling still applies and a set past it continues on `Result 2 (2)`. A
  **size** limit is not applied to a multi-sheet workbook, since splitting by bytes would
  scatter the sheets across files and defeat the point; with one result set the size splitting
  is untouched. The dialog that asks how to split now measures **every** set rather than the
  first, which was showing a quarter of the truth for a four set export. A set that cannot be
  read is skipped rather than failing the whole export.
  The workbook writer had to learn several sheets: content type overrides per worksheet, and
  relationship ids that no longer collide — styles was a fixed `rId2`, which with two or more
  sheets left Excel with two parts claiming one relationship. Nine tests cover the package
  structure, since a malformed workbook shows up only as Excel offering to repair the file.
- **The installation target range is `[17.0,)`, not `[21.0,)`.** The Marketplace refused the
  package: *"API version 21.0 is experimental, and not allowed in the Marketplace at this time."*
  The lower bound of an installation target is an **API** version, whatever else it may look
  like, and there has never been an API 21 — Visual Studio 2026 and the VS 18 shell that SSMS 22
  runs on both still report 17.x. Microsoft's guidance is that compatibility is decided by the
  lower bound alone and the upper bound is now ignored.
  `[17.0,)` is also the safer of the two for installing: SSMS's own VSIXInstaller accepted
  `[21.0,)` because it compares against the SSMS product version, while the Marketplace compares
  against the API version, and 17.0 satisfies both readings. The cost is that the manifest can no
  longer say "SSMS 21 and up" — the field cannot express it and pass validation — so the
  supported versions are stated in the README and the listing. SSMS 18 and 19 could never load
  this in any case.
  `marketplace.ps1` now refuses a lower bound of 18 or higher, so this is caught before the form
  is filled in rather than on upload.
- **One snippet setting, not two.** The options page had **Snippet file** and, below it, a
  read-only **Snippet file in use** showing the resolved path — two rows for one file, when the
  path is already in **Jarvis ▸ About ▸ Files**. Its real job was to reveal the case where the
  path you asked for could not be written to and the default was used instead, and it did that
  only by inviting you to notice the two rows disagreed. That fallback is now **stated in
  words** — in the Jarvis output pane when it happens and in the About box, naming the path it
  could not use, the way the query history has always reported the same thing. The store had
  recorded the fact from the beginning and nothing ever read it; the comment beside it claimed
  the About box mentioned it, and the About box did not.
- **Jarvis Gold is the default style profile**, in place of Jarvis Standard. It is the column
  aligned river style this formatter was built to produce, so it is what a fresh install should
  do without anybody going to look for it. Set in all three places that decide the profile —
  the General page, the fallback used before the options pages have loaded, and the About box —
  because a format done early in a session coming out in a different style from one done a
  minute later is the sort of thing nobody would think to report.
  **A profile you have already chosen is untouched**; this only changes what happens where
  nothing was picked. The command line tool is unaffected and still defaults to Standard, since
  scripts depend on its output not changing under them: pass `--style "Jarvis Gold"` there.
- **No API key now draws OpenStreetMap instead of a notice.** A provider chosen without its key
  used to replace the map with a page explaining where to put one — so the first thing a new user
  saw was a page about API keys, and their geometry went undrawn. OpenStreetMap needs no key, so
  that is what it draws. The provider list moves with it, because a box naming TomTom over
  OpenStreetMap tiles is its own kind of wrong, and the status line names the missing key on
  every draw rather than once at startup. The chosen provider is left set in the options, so
  entering a key later is all it takes. That page is gone.
- **Marketplace staging**, `build\marketplace.ps1`: stages the package, the icon and a listing
  overview, prints the form values, and uploads nothing. It reads the manifest out of the
  package rather than off disk and refuses to stage one that targets Visual Studio, that does not
  target SSMS, whose icon is not actually inside it, or whose metadata still names a company.
- **The extension manager's "Getting started" and "Release notes" links** now go to the README
  and the changelog in the release repository, and the tags include the spatial features —
  geometry, geography, spatial, map and WKT were missing, so nobody searching for them found it.
- **A logo.** A white J standing in a data platter, on a navy to teal badge. The old icon was a
  "SQL FORMATTER" wordmark over before-and-after code lines, which named a product that no longer
  exists — this is a toolkit now, not a formatter. Drawn from geometry at each size rather than
  shrunk from one large image, because a 16 pixel icon made by downscaling a 256 pixel one is
  mush; there is a 16 through 512 set, a preview for the extension manager, and a wide wordmark
  for the README and a marketplace listing.
- **"More info" points at the release repository** rather than a company site, which is where the
  README, the changelog and the downloads actually are.
- **A map that cannot open says so.** A failure while building the window was written to a debug
  trace, which goes nowhere in a released build — so the shortcut appeared to do nothing at all,
  while the output window went on reporting the shapes it had found. It now shows what went
  wrong.
- **The record list shows the column chosen as the label.** Picking a label column now relabels
  the ticks as well as the shapes, so the list reads the same as the map. Before a column is
  chosen it shows the first value in the row that says anything, which beats a list of bare
  numbers; where the chosen column is empty for a row, the tick shows nothing rather than
  falling back, since a fallback there looks like the wrong column was picked.

**Fixed**

- **An alias in front of a column was read as a database name.** Reported against
  `SELECT * FROM dbo.GIS_NAD t1 WHERE t1.Geom.`, which answered with
  *Cannot open database "t1" requested by the login*.
  A column reached through its alias has exactly the shape of a three part name, so `t1.Geom.`
  was read the way `Reporting.dbo.` is read — as a database, a schema, and something being
  typed — and the extension went off to open a database called t1 before it had looked at
  anything else. The same was true of `dbo.Orders.`, where the first part is a schema.
  Which of the two a name is now gets decided before any connection is changed: a first part
  that is an alias in the query, a table the query already names, or the schema of one, is not
  a database. A genuine three part name still reaches into the database it names, including
  while it is being typed in a FROM.
- **Pasting an x and a y into the map's search box kept only the last number.** Reported with a
  pair copied out of the results grid, which is how anybody gets a coordinate — nobody types
  one. Two cells copied across a row arrive with a tab between them, two copied down a column
  with a line break, and the grid puts a newline on the end of both.
  The box is one line, which is right for a place name or a pair of numbers. But a single line
  TextBox does not refuse text with a line break in it and does not keep the first line either:
  it keeps the last. So half the coordinate was dropped on the way in, and what was left sat
  there looking exactly like what had been pasted. Pasted text is now laid onto one line as it
  goes in, so both numbers arrive.
  The parser had the same blind spot behind it — it separated a pair on a comma, space, tab or
  semicolon but not on a line break, so even a newline that survived would not have parsed. It
  does now, trailing ones and blank lines included. Three numbers are still not a coordinate.
- **`DISTINCT` and `TOP (n)` threw the list out of column.** Reported as ragged output: in
  `SELECT DISTINCT a, b, c` the first item landed past `DISTINCT` while every item after it
  lined up under a bare `SELECT`, two words to the left of the one it was meant to sit beneath.
  The list was anchored the moment the keyword was written, before the modifiers that follow it
  had been. It is now anchored on the column the first item actually lands in. A plain `SELECT`
  is unchanged, having nothing in between to step over.
- **A note at the end of a list item stayed with the comma instead of the item.** With the comma
  now leading, `a, -- first` has to come out as `a -- first` and then `, b`: the note was written
  about `a`, and the comma belongs to `b`. It was going out as `a` then `, -- first` then `b`,
  which put the note on the comma's line and left it introducing the wrong item — the same fault
  the procedure parameter lists had, in a new place.
- **A commented out column left the comma stranded.** The comma for the item below was written
  first, the comment then forced a line break, and the comma was left alone on a line of its own
  above the note. Comments between a comma and the item it introduces now go out ahead of it.
- **The safety check no longer refuses a leading comma.** It compared the two token streams in
  strict order, so a comma written on the far side of a comment read as a rewritten script and
  the format was rejected outright. It now makes two passes — one over the stream without its
  comments, which proves the SQL is untouched down to every comma, and one over the stream
  without its commas, which proves every comment survived in order. The only thing left unpinned
  is which side of a comment a comma sits on, which SQL reads the same either way.
- **A bracket opened on a line that starts with a comma anchored on the comma.** A window
  function's `PARTITION BY` list, and anything else opened part way along a continuation line,
  put its contents and its closing bracket two columns to the left of the expression that owned
  them. A leading comma is margin, not content.
- **The completion list's own column lists did not line up.** Expanding `SELECT *` or filling in
  an `INSERT` column list padded the leading comma to the item column, which pushed every name
  after the first two columns right of the one it was meant to line up with.
- **It no longer installs itself into Visual Studio.** The manifest listed Visual Studio
  Community, Pro and Enterprise as targets, so VSIXInstaller offered Visual Studio alongside
  SSMS and had it ticked by default — the extension arrived in Visual Studio without anybody
  asking for it. Nothing in Jarvis is of any use there: every feature wants a SQL connection, a
  T-SQL editor or the SSMS results grid. The package now targets **SSMS only**.
  An existing copy in Visual Studio has to be removed there — Extensions, Manage Extensions —
  since this only stops it happening again.

- **The map opens on the screen SSMS is on.** It was appearing on the primary monitor regardless.
  The map runs on its own thread, so it has a Win32 owner but no WPF `Owner`, and
  `CenterOwner` with nothing to centre on falls back to the primary screen. It is now centred
  over the SSMS window in physical pixels — two monitors can be at different DPI, and the
  arithmetic that is right on one is wrong on the other — and clamped to that monitor's work
  area, so it cannot land off screen or under the taskbar.

- **A SELECT following another SELECT now gets its semicolon.** Two queries in a row — the
  everyday shape of an ad hoc script — left the first unterminated, because a `SELECT` was not
  treated as ending the statement before it. It could not simply be added to the list of
  keywords that start a statement: `INSERT INTO t SELECT`, `CREATE VIEW AS SELECT`,
  `UNION SELECT` and a subquery are all continuations, and terminating those would break the
  SQL. A `SELECT` now ends the previous statement only when that statement was itself a
  `SELECT` and it is not joined on by `UNION`, `EXCEPT`, `INTERSECT`, `AS`, a bracket, a comma
  or an operator.

**Added**

- **The methods SQL Server brings with it are offered.** Reported: the list is no help on built
  in functions, and on the spatial ones it had nothing to say at all — which was literally true.
  A `geometry` column has forty methods on it and no catalogue carries any of them: `sys.objects`
  knows nothing about `STIntersects`, so a list built from the catalogue answered a dot after a
  spatial column with an empty list. That is the one place the help is actually needed, because
  the names are long, there are a lot of them, and none of them is guessable.
  A dot after anything declared `geometry`, `geography`, `hierarchyid` or `xml` — a column, a
  variable, a procedure parameter — now offers that type's own methods, each with its arguments
  and what it gives back: `STDistance` reads `(other) float`, `STRelate` reads
  `(other, matrix) bit`. Properties come without brackets, since `@g.Lat()` does not compile.
  Each type gets its own list, which settles the one that catches everybody out: `geometry` has
  `STX` and `STY`, `geography` has `Lat` and `Long`, and neither offers the other's.
  The type itself answers to `::` for the static constructors, where it also says that
  `geometry::Point(x, y, srid)` and `geography::Point(lat, long, srid)` take their arguments the
  other way round from each other — a better way to find that out than a point in the Atlantic.
  Only members that certainly exist are listed. A list that invents a method is worse than one
  missing a few: a gap sends you to the documentation, an invention sends you to a syntax error
  wondering why the tool suggested it.
- **Built in functions carry their arguments instead of the word "function".** `DATEADD` now
  reads `(datepart, number, date)`, `CHARINDEX` reads `(find, within [, start])`, `ROW_NUMBER`
  reads `() OVER (...)`. That a function called DATEADD exists is not news to anybody typing
  "datead"; the order of its three arguments is the thing nobody remembers. The ones whose name
  is the whole story, `GETDATE` and `NEWID` among them, keep the plain label.
- **Ctrl+K, Ctrl+M** opens the map. Global scope rather than editor scope, unlike the other
  Ctrl+K bindings: the map is about the results grid, so the key has to work with the focus in
  the grid and not only in the editor.

- **Points built from pairs of ordinary number columns.** A great deal of spatial data never
  becomes a geometry column — it sits as two numbers per point, named in pairs. Jarvis now finds
  `START_X_LEFT` with `START_Y_LEFT`, `CENTER_X` with `CENTER_Y` and the like, and offers each as
  a point layer beside the real geometry columns, switched on with a tick like any other.
  Pairing is by name and exactly one token apart, so a left x never pairs with a right y — the
  mistake a looser rule makes. `X`/`Y`, `LON`/`LAT`, `LNG`/`LAT` and `LONGITUDE`/`LATITUDE` are
  understood as prefix or suffix, with underscores or in camel case, and each column is used
  once. **The values then have to agree**: both must parse as numbers inside coordinate range,
  so a `MIN_X`/`MIN_Y` pair holding prices matches by name and is thrown out rather than drawn
  in the Atlantic.

- **A country above the address search**, starting at the one this machine is set to, because
  somebody searching "Main Road" means the country they are in — searching the planet returns
  Nottinghamshire when Cape Town was wanted. **(anywhere)** clears it and searches the world.
  Each provider is asked its own way: TomTom `countrySet`, Google `components=country`,
  Nominatim `countrycodes`. Photon has no country parameter, so a larger page is fetched and
  filtered on the country code its results carry — which keeps the typing on Photon rather than
  on the service that asks not to be used for autocomplete.

**Fixed**

- **The chosen country settles which typed number is the latitude.** `-26.0558576, 27.9767704`
  and `27.9767704, -26.0558576` now reach the same place. Both numbers are legal latitudes, so
  no rule about ranges can separate them — but with South Africa selected, one ordering is in
  South Africa and the other is out in the Atlantic, and only one of those was meant. Jarvis
  takes whichever lands nearer the country and reports that it worked it out. The country's
  position is looked up once and kept, not on every keystroke.
  With **(anywhere)** selected there is nothing to reason from, so the pair is taken exactly as
  entered — first number as x, the order the providers themselves read — and the status line
  says so rather than pretending to certainty.

- **The wheel no longer zooms in jumps, and how far it zooms is now a setting.** A notch moved a
  whole level, and WebView2 reports large wheel deltas, so one flick could cross two or three
  levels at once. **Tools ▸ Options ▸ Jarvis ▸ Map ▸ Mouse wheel zoom** offers Stepped, Balanced
  and Smooth — named for how they feel rather than exposing the two numbers behind them — since
  it is a matter of taste and no fixed pair suits everybody. On Google the same thing needed
  fractional zoom turning on, which a raster map has off by default.

**Added**

- **Moving the map is animated.** Going to a search result, a coordinate, a country or a zoom to
  fit now flies rather than cuts. A map that jumps leaves you nowhere — the shapes you were
  looking at are gone with no sense of which way they went — and flying out, across and back in
  keeps the two places related. Leaflet has this built in; Google has nothing equivalent, so its
  move is interpolated frame by frame with an ease, which works only because fractional zoom is
  enabled.

- **As many dropped points as you like.** **Address here** and a typed coordinate used to
  replace the previous point, which made comparing two places impossible. Each is now kept, with
  its own popup and its own address. The right click menu offers **Remove this point** — the one
  nearest where you right clicked, so clicking a pin removes that pin rather than the newest —
  and **Remove all points** once there is more than one.

- **Each provider is sent a point in the order it expects**, from one function with each
  service's convention written down beside it: **latitude first** for TomTom, Azure Maps and
  Google, **longitude first** for MapTiler, whose path is GeoJSON order. Nominatim and Stadia
  Maps name their parameters, so there is nothing to get wrong there.
  The order a service wants for a point it is *given* is a different question from the order a
  geometry column stores its ordinates in — SQL writes x first, most of these services read
  latitude first — and both conventions are in play at once. That is why it lives in one place
  rather than at each call site.

**Added**

- **The layer panel can be dragged wider or narrower**, from the thin strip beside it. Dragging
  and collapsing are separate strips on purpose: one control doing both would turn an unsteady
  click into a resize nobody asked for. It is clamped at both ends — too narrow and its controls
  are unusable, too wide and the map it describes has nowhere to be — snaps shut below half the
  minimum, and a dragged width is remembered, so hiding and showing returns the panel to the
  size you chose.

- **The layer panel folds away**, from the narrow handle between it and the map, so a wide shape
  can have the whole window. It slides rather than snapping: the map grows into the space the
  panel leaves, and a map that resizes instantly gives no hint of where the panel went or that
  it can be brought back. The handle sits outside the panel so it is still there to press when
  the panel has gone, and the panel is clipped while it moves so its contents do not spill over
  the map.

- **Satellite imagery, switchable on the map.** The layers button at the top right of the map
  lists every background there is a key for — road and satellite together — so going from streets
  to imagery is one click rather than a trip through the provider list. Google keeps its own
  Map/Satellite buttons, being drawn by its own API rather than as tiles. Providers with no key
  are left out of the list instead of offered and then failing, and the button is not shown at
  all when there is only one background, since a switcher with nothing to switch to is furniture.
- **TomTom satellite** as an eighth entry, on the same key as TomTom's road map — the default
  provider can now show imagery without a second account.
- **Azure Maps, MapTiler and Stadia Maps** join TomTom, Google and OpenStreetMap, with **Azure
  Maps satellite** sharing the Azure key — imagery being what most spatial
  data wants behind it. Each brings its own address search and reverse geocoding, so one key
  covers the map and the searching, and each renders its required attribution.
  They all serve ordinary XYZ raster tiles, so they went through the existing Leaflet path with
  no new rendering code; only Google still needs one of its own. MapTiler and Stadia both answer
  GeoJSON, so one reader serves them and a fourth service in that shape would need nothing new.
  Keys are now read per provider in one place rather than passed into the map window, so
  switching provider inside the window picks up the right key.

- **An empty map opens on the selected country**, not on the whole world. Whoever opens a map
  with nothing to draw is about to look something up, and it is almost certainly in the country
  already chosen. Changing the country with nothing typed and nothing drawn moves the map there
  too. With the country cleared, the world view is the honest answer and is left alone.

- **One box for addresses and coordinates.** The separate "Go to x and y" field is gone: the
  search box takes either, and works out which from what is typed. Two numbers are a coordinate
  and anything else is an address — numbers cannot be mistaken for a street name, so the test is
  safe both ways and there is no switch to set. While typing, a coordinate is *offered* as a row
  rather than acted on: jumping the map on every keystroke of "28.0473" would move it four times
  before the number was finished. Enter, or picking the row, goes there.
- **A typed coordinate picked from the list now gets its address too.** Pressing Enter looked it
  up, but choosing the row from the list only moved the map — so it dropped a point and said
  nothing about where it was. Both routes now go through the same lookup, which is why only one
  of them had it.
- **The results list is drawn under the search box, not over the map.** As a popup it was
  positioned against the window rather than the pane and could end up floating in the middle of
  the map. It is now an overlay inside the pane, anchored to the top of everything below the
  search box — so it still takes no space and pushes nothing down, but it cannot be drawn
  anywhere else.
- **The results list opens against the search box rather than halfway down the pane.** Moving it
  off the popup put it in with the datasets, which are below the Zoom to fit button — so a match
  appeared under the button, clear of the box that had been typed into and on top of the "nothing
  to draw" note. The pane is now laid out in rows down to the search box with one stretching row
  beneath it, and the list is anchored to the top of that row: directly under the box, and with
  the row's height already settled, still unable to move anything.

- **The results float above the pane instead of pushing it down.** A match arriving used to
  shove the country, the coordinate box and every dataset down the pane, and pull them back up
  when it went — so the pane moved under the mouse while it was being read. The list is now a
  popup, which takes no space, and the address line under the box keeps its space rather than
  appearing and disappearing.
- **A tint per result set** behind each dataset block, so where one ends and the next begins is
  obvious. Very pale, and the first is left plain: with one result set a colour would mean
  nothing, and it must not compete with the colours on the shapes, which do.

- **Latitude and longitude are shown with their x and y named** — "lat -26.2041 (y), long
  28.0473 (x)" — in the status line, the coordinate box and the right click menu. Those two
  namings are the commonest way to get a coordinate the wrong way round, and a window that deals
  in both should say which it means.
- **Go to x and y looks up the address as well**, showing it under the box and in the marker's
  popup: somebody typing a coordinate out of a query usually wants to know where it is.
- **Address here marks the point** and writes the answer into its popup, so it sits beside the
  place it describes instead of only on the status line.

- **Go to x and y**, taking the pair **either way round**. A number past 90 can only be a
  longitude, so most real coordinates sort themselves out whichever order they were typed;
  where both are within 90 the **Coordinates are longitude first** setting decides and the
  status line says which way round it read them, so a point that lands oddly can be explained.
  Comma, space, tab or semicolon separate the pair, and the parsing is invariant so a machine
  set to a comma decimal separator reads it the same.

- **Remove the point** in the right click menu takes away the marker left by a typed coordinate
  or by **Address here**, and clears the address under the search box with it. It is shown only
  when there is a point to remove — a row that does nothing is worse than no row — which the
  menu now supports generally: an item can say when it applies.

- **A right click menu on the map**: copy the coordinates in either order, look up the address,
  or centre the map there. Both orders are offered because both are wanted — latitude first for
  a map site, longitude first for a `geometry::Point`. The items are a list in one place, so
  another can be added later as a label and what it does rather than any new plumbing. The
  browser's own menu is suppressed so only this one appears, and it is kept inside the window so
  a right click near an edge cannot open a menu half of which is unreachable.

- **The address under a shape.** A shape's popup has an **Address here** button that reverse
  geocodes the exact point clicked — not the shape's centre, which for a long road is nowhere
  near where you were looking. Whichever provider draws the map does the lookup, so the key
  already entered is the only one needed; OpenStreetMap uses Nominatim, which permits a reverse
  lookup unlike the autocomplete it asks callers not to do.
  Asked for rather than fetched on opening: a click is not a request to call somebody else's
  geocoder, and on a paid key a popup that queried the internet every time would be a bill. One
  point at a time, never in a loop over a result set.

- **A dataset is now the result set, with its geometry columns as a multi-select inside it.**
  Each geometry column was becoming a dataset of its own, so a query selecting a shape, its
  centroid and its two end points showed as four datasets that each claimed the same two shapes
  — the same rows counted four times. It is now one dataset per result set, with a tick per
  geometry column deciding which are drawn, and **only the first is drawn to begin with**:
  several geometries per row piled on top of each other is unreadable.
  **Swap lat/long** and **Label** now apply to the whole dataset, since every geometry column of
  one row set was written the same way round and describes the same rows, and a **record** is a
  row — switching it off removes it from every geometry column at once. Zoom now frames what is
  actually visible rather than every column including the hidden ones.

- **Shapes can be labelled with a column of your choosing.** Each layer has a **Label**
  dropdown listing its own columns; pick one and every shape is captioned with that value, the
  way SSMS's own Spatial results tab labels its polygons. Per layer, because two layers rarely
  share a column worth showing. The values were already sent with the geometry, so it asks the
  server nothing. Labels are drawn with a white halo and no box, since a bubble on every polygon
  would hide the thing being labelled; a label goes and returns with its record, and survives a
  swap of lat/long or a change of provider.

- **Every record on the map can be switched on and off.** **Records** under each layer lists its
  shapes with their number, their colour and the first identifying value from their row; any one
  can be hidden without disturbing the rest, and **All on** / **All off** does the lot. What is
  switched off **stays** off through a swap of lat/long or a change of map provider, instead of
  quietly reappearing when the layer is rebuilt.
  The list is built when first opened, so a large layer costs nothing until it is wanted, and it
  lists the first 500 — beyond that the ticks are no longer something anybody scrolls. Records
  past the limit stay on the map and the pane says so, rather than appearing to have been lost.

- **About carries a link to the releases page**, the same address Check for Updates asks, so the
  two can never disagree about where downloads live. It opens in the browser; a URL somebody has
  to retype is a URL nobody follows.

- **The star says it can be expanded.** With the caret after a `*`, a small note appears beside
  it — "Tab to expand 14 columns" — because the feature was there and invisible: nothing in the
  editor suggested Tab would do anything, so only somebody who already knew ever used it. It
  appears **only where it is true**, asking the expander about that particular star rather than
  guessing from the character, so it never shows on a multiplication, outside a `SELECT` list,
  or on a table that has not been read. It takes no focus and handles no keys — Tab works
  exactly as before — and it stays away entirely when **Expand \* to columns on Tab** is off.
  Its own switch is **Tools ▸ Options ▸ Jarvis ▸ IntelliSense ▸ Show the Tab hint beside a ***.

- **What you picked last comes up first in the completion list.** The last 30 choices are
  remembered and floated to the top, because working against a database you know means reaching
  for the same few tables repeatedly. It promotes **within a group, never across one** — a
  recently used table must not jump above the columns of the table you are listing right now —
  and everything else keeps exactly the order the filter gave it. Shared across query windows,
  since the tables somebody is working on are the same across their open tabs.

- **Hover a name to see what it holds, in a grid you can copy from.** Resting the mouse on a
  table or view shows its columns in a real table — number, name, type, nullability and whether
  it is an identity, computed or defaulted — the facts that decide how an `INSERT` has to be
  written. A procedure or function shows its parameters, with a direction column marking
  `OUTPUT`.
  **It is a panel rather than a tooltip**: it stays open when you move onto it, rows can be
  selected with click, Ctrl+click and Shift+click, and **Ctrl+C** takes them. **Copy names**
  gives a comma separated column list for a `SELECT`; **Copy rows** gives the grid tab separated,
  so it arrives in a spreadsheet as columns. With nothing selected both copy everything. Escape,
  a click elsewhere or typing closes it.
  It reads the catalogue Jarvis already holds and **never asks the server** — hovering cannot set
  a query going, so a database that has not been read yet simply shows nothing. Off under
  **Tools ▸ Options ▸ Jarvis ▸ IntelliSense ▸ Describe a name when I hover on it**.

- **Every result set is mapped, not only the one in focus.** A batch that returns several sets
  stacks a grid for each; all of them are now read, and their layers are labelled
  `Result 2 · VectorData` so two sets carrying a column of the same name do not appear as two
  identical rows in the pane.

**Changed**

- **Each record is drawn in its own colour** rather than one colour per column, which had
  everything on the map the same blue. The colour comes from the row number, stepping the hue by
  the golden angle so consecutive rows are always far apart — a thousand rows produce well over
  seven hundred distinct colours, which a fixed palette cannot. Layers each start from a
  different point, so two layers still read as two layers. The swatch in the pane is a strip of
  the layer's real colours instead of a solid block that matched nothing on the map.

- **Spatial columns already converted to text are mapped too.** A column run through `STAsText`,
  a view that does the conversion, or a `varchar` somebody keeps shapes in — all of them draw,
  alongside the binary the grid normally shows. PostGIS's `SRID=4326;POINT (...)` form is read as
  well, including its SRID. Text needs no decoding and no spatial assembly, so it works even
  where the binary route cannot, and the message when nothing is found now says so instead of
  claiming `STAsText` columns are not recognised.
- A column is only treated as spatial when its values actually parse, so a text column holding
  the bare word `POINT` is left alone rather than becoming a layer of nothing.

## 2026.903.3.5

**Changed**

- **The address search completes as you type.** Matches appear after a short pause in typing
  rather than on Enter — three letters is enough — and Enter still works. It waits for the pause
  instead of firing per keystroke, so "Sandton City" is one look-up rather than twelve, and an
  answer that arrives after a newer one is dropped rather than flickering the list back to
  results for half a word.
- On **OpenStreetMap** the typing goes to Photon rather than Nominatim. Nominatim's usage policy
  names autocomplete as a use it does not allow; Photon is the same OpenStreetMap data from a
  service built for typing into. Pressing Enter still uses Nominatim. TomTom is asked in
  typeahead mode, which is what its Search API is for.

## 2026.903.3.4

**Fixed**

- **Delete, Home, End and the arrow keys work in the map's search box.** The map opened on
  SSMS's own UI thread, so the shell's message loop pre-translated those keys into editor
  commands before the text box ever saw them — it was not ignoring them, it was never told. The
  map now runs on its own thread with its own message loop, and SSMS is made its owner by window
  handle instead, so it still floats above SSMS and minimises with it. It no longer blocks SSMS
  while open either.

**Changed**

- The search is one rounded field with the magnifier inside it and a clear cross, rather than a
  labelled box beside a Go button, and each result is shown on two lines — the name, then the
  rest of the address in grey. Geocoders answer with one long comma separated line, which at the
  width of the pane made every result look the same. Escape clears the search and its marker.

## 2026.903.3.3

**Fixed**

- **Coordinates are read longitude first**, which is how geometry columns are actually
  populated. The previous build read every value as geography first and trusted a validity
  check to catch the difference — but a Johannesburg point stored as `(28.05, -26.20)` reads as
  latitude 28.05, longitude -26.20, which is perfectly valid and puts it in the Indian Ocean.
  Values are now read exactly as stored and the order is worked out from them: a coordinate past
  90 can only be a longitude, so those settle themselves whatever the setting says. Where the
  numbers cannot settle it, **Tools ▸ Options ▸ Jarvis ▸ Map ▸ Coordinates are longitude first**
  decides, and each layer's swap tick shows what was assumed rather than hiding it.
- Self intersecting polygons are drawn instead of skipped. Validity was being used to tell
  geography from geometry, and `STIsValid` rejects them — so ordinary rows the grid was happily
  showing quietly never appeared.

**Added**

- **Address search on the map.** Type an address, press Enter, pick from the matches and the map
  goes there and marks it. The provider drawing the map does the searching — TomTom, Google or
  OpenStreetMap's Nominatim — so the key already entered for the map is the only one needed.
  It searches on Enter rather than as you type, because every keystroke would be a request to
  somebody else's service.

## 2026.903.3.2

**Changed**

- **Jarvis IntelliSense is on from a fresh install.** It was off, on the reasoning that an
  extension should not switch somebody's IntelliSense off uninvited — but the point of
  installing Jarvis is to use it, and a feature nobody finds is a feature that does not exist.
  SSMS's own IntelliSense is switched off while it is on, so only one list ever appears, and
  turning Jarvis IntelliSense off puts SSMS's back exactly as it was. An existing install keeps
  whatever you had chosen; only a machine with no Jarvis setting yet gets the new default.

## 2026.903.3.1

**Added**

- **Geometry on a map.** **Jarvis ▸ Results ▸ Show on Map...** draws the spatial columns of the
  results grid — points, lines and polygons, and the multi and collection forms of each — on a
  real map with pan and zoom. It reads the grid you are already looking at, so nothing is
  queried twice, and a selection maps just that selection.
- **A layer pane beside the map.** Every geometry column becomes its own layer with its own
  colour, a tick to switch it off, its shape count, its SRID, and a **zoom to fit**. Clicking a
  shape shows the rest of its row.
- **The map is yours to choose.** TomTom by default, Google or OpenStreetMap on the window
  itself. TomTom and Google need your own API key — **Tools ▸ Options ▸ Jarvis ▸ Map** — and
  without one Jarvis says so and offers OpenStreetMap, which needs none, rather than showing an
  empty window. Google is drawn through its own API because its terms do not allow its tiles
  in another map library.
- **A swap lat/long tick per layer.** SQL Server stores `geometry` and `geography` coordinates
  the opposite way round and the grid does not say which a column is — the same bytes read one
  way give `POINT (28.05 -26.20)` and the other `POINT (-26.20 28.05)`. Jarvis reads geography
  first and checks it is valid, which rejects planar coordinates, but where the guess is wrong
  the fix is one tick rather than shapes silently in the wrong hemisphere.
- Curved geometry — `CIRCULARSTRING`, `COMPOUNDCURVE`, `CURVEPOLYGON` — is **counted and
  reported, never approximated**: there is no GeoJSON for a curve, and drawing a guess would put
  something on the map the database did not say.

## 2026.903.2.3

Same extension as 2026.903.2.2. What changed is the release itself, which that version got wrong.

**Fixed**

- **The download links work.** 2026.903.2.2 was pushed as a tag with no GitHub Release behind it,
  so every `releases/download/...` link in the README answered 404 — the bundle, the `.vsix` and
  the permanent latest link alike. Publishing now **refuses** to push when it cannot create a
  Release, rather than publishing a page telling people to fetch files that are not there.
- **The README no longer links to the source repository.** It is not public, so that link was a
  404 for every visitor and pointed at a private repository besides. It is now behind a switch
  that is off, and turning it on makes the publish check anonymously that the repository really
  is public before it will go ahead.

## 2026.903.2.2

**Added**

- **Update checking.** Jarvis asks the public release page whether a newer version has been
  published, **every time SSMS starts**, and tells you when there is one — showing the version
  and what changed. **Nothing is ever downloaded or installed without you choosing it**: the
  notice has Download, Release page, Skip this version and Remind me later, and closing it means
  later. Installing still needs SSMS closed, because VSIXInstaller refuses to run while it is
  open, and the notice says so rather than starting something that fails afterwards.
- **Jarvis ▸ Updates ▸ Check for Updates...** does the same on demand, and unlike the automatic
  check it also says when you are already up to date.
- **Jarvis ▸ Updates ▸ Check Automatically**, and **Tools ▸ Options ▸ Jarvis ▸ Updates ▸ Check
  for updates automatically**, turn the startup check on and off. The tick box on the notice
  itself is the same setting, so it can be turned off from the thing that is interrupting you.
- The check is anonymous, sends nothing about you or your servers, runs off the UI thread and
  never delays SSMS starting. No network, a proxy that refuses, or a repository with no releases
  all mean "no news" — silent, never an error. It also reads plain **tags** when a version was
  tagged without a Release attached, so it still works before Release pages exist.

## 2026.903.2.1

The major goes to 2 because this renames everything the code calls itself.

**Changed**

- **`Jarvis.SqlFormatter` is now `Jarvis.SSMSExtension`** throughout: namespaces, assemblies,
  project and folder names, the solution, and the package class (`JarvisSqlFormatterPackage` is
  now `JarvisSsmsExtensionPackage`). The shipped assemblies are `Jarvis.SSMSExtension.Core.dll`
  and `Jarvis.SSMSExtension.Vsix.dll`. Names that genuinely mean the formatter — the
  `Jarvis ▸ SQL Formatter` menu, `FormattingService`, the `jsqlfmt` CLI — are unchanged, because
  those really are about formatting.

**Upgrading from 2026.903.1.11 or earlier**

- The **VSIX identity changed with the name**, so the shell sees a new extension rather than an
  upgrade and will not replace the old one on its own. Both register the same package GUID, so
  two installs at once means a Jarvis menu that misbehaves, not two versions side by side.
  `install.ps1` now removes a pre-rename copy before installing, `uninstall.ps1` and
  **Jarvis ▸ Uninstall Jarvis...** remove either, and `check-registration.ps1` reports one if it
  finds it left behind.
- **Nothing of yours moves.** Snippets and query history stay in `%APPDATA%\Jarvis\`, and your
  Options are keyed on the package GUID, which has not changed.

## 2026.903.1.11

**Added**

- **Jarvis ▸ Uninstall Jarvis...** removes the extension without leaving SSMS, through the
  shell's own extension manager, so it goes the same way Extensions, Manage Extensions,
  Uninstall would take it: marked now, gone on the next restart. **The snippet file and the
  query history are kept**, and the confirmation names both paths rather than just promising
  it. If the shell will not do it — a per machine install needs administrator rights — it says
  so and points at `uninstall.ps1` instead of failing quietly.

## 2026.903.1.10

**Changed**

- **Options...** now sits directly under **Jarvis** instead of inside **Jarvis ▸ SQL Formatter**.
  It stopped being formatter-only some time ago — it holds the IntelliSense settings and the
  snippet and history file paths as well — so hiding it under the formatter sub menu was
  misleading. The command is now `Jarvis.Options` rather than `Jarvis.FormatterOptions`.

## 2026.903.1.9

**Added**

- **Jarvis > Licence...** shows the terms, read from the LICENSE.txt inside the installed
  extension rather than from a copy in the code, so the menu can never say something the package
  does not. It leads with the two lines that matter: free to use, including at work; not to be
  sold.

## 2026.903.1.8

**Changed**

- **The licence is no longer MIT.** It is still free to use for anything, including commercially,
  and free to pass on unmodified — but it may no longer be sold, charged for, or included in
  anything that is sold. The no-warranty terms are unchanged, and the terms are summarised in the
  README as well as in `LICENSE.txt`.

## 2026.903.1.7

**Changed**

- The package is now **Jarvis SSMS Extension**. The name says what it is and where it runs; the
  menu, the Options page and the output pane are still just **Jarvis**.

## 2026.903.1.6

**Supersedes 2026.903.1.5**, whose `install.ps1` could not install anything. If you downloaded
that one, take this instead.

**Fixed**

- `install.ps1` could not find the package when run from the release repository. It looked for a
  `.vsix` beside itself, but a release keeps packages under `releases/<version>/` so older ones
  stay downloadable — so a fresh download reported "No .vsix found". It now searches there too
  and picks the newest, ordered by parsed version rather than by name.

## 2026.903.1.4

**Changed**

- **About** is a real window instead of a message box. The shell's box silently truncates a long
  body, so everything below the first heading was being cut off with no sign it was missing.
- About now reports **what Jarvis is doing right now** — active style, terminators, format on
  save, IntelliSense, the connected database, what the catalogue holds, whether the history is
  recording — rather than reciting features. Values are selectable and there is a **Copy
  details** button, because that is what belongs in a bug report.
- One version shown, not two. The build stamp said the same thing as the date stamped version.

## 2026.903.1.2

**Added**

- The **snippet file** and the **query history file** each get a **...** button in Options,
  opening a file dialog on wherever the setting currently resolves to.

**Changed**

- The extension is now **Jarvis for SSMS** rather than Jarvis SQL Formatter — it has not been
  only a formatter for some time. The Options page, the output pane and the status messages all
  say Jarvis.
- Snippets moved from `%APPDATA%\Jarvis SQL Formatter\` to `%APPDATA%\Jarvis\`, beside the query
  history. **An existing snippet file is moved across automatically** the first time Jarvis looks
  for it; it is copied and then the original deleted, so a file that cannot be deleted still
  leaves the snippets readable.

## 2026.903.1.1

**Changed**

- README rewritten for what the product actually is, and corrected where it had drifted: it
  claimed three `sys.*` queries when there are four, and that only Jarvis Gold terminated
  statements when that is now a setting that holds across every style.

## 2026.902.1.8

**Fixed**

- The semicolon on a generated procedure call went on a line of its own. It now goes on the last
  parameter's line, after the value and **before** its comment — where a semicolon after the
  comment would be inside the comment and do nothing at all.

## 2026.902.1.7

**Fixed**

- **Procedure parameters were never written.** Committing a completion reset the session before
  building the call template, which cleared the catalogue it needed, so it silently produced
  nothing every time. Input parameters, OUTPUT declarations and the trailing SELECT all now
  appear as intended.

## 2026.902.1.6

**Added**

- **F12** is now Jarvis's own command with its own key binding. SSMS binds nothing to F12 in a
  query window, so hooking the shell's Go To Definition meant no command was ever dispatched and
  the key did nothing. Also on **Jarvis ▸ IntelliSense ▸ Go To Definition**, and it says on the
  status bar when it declines.

## 2026.902.1.5

**Fixed**

- Switching database left the first completion reporting "Reading `<database>`…" and offering
  nothing, because the catalogue loads on demand. Jarvis now notices the switch when the editor
  takes focus and starts reading straight away.

## 2026.902.1.4

**Changed**

- **Refresh Column Metadata** is now **Refresh Metadata** — it re-reads tables, columns, keys,
  procedures and parameters, not just columns — and has a shortcut, **Ctrl+K, Ctrl+R**.

## 2026.902.1.3

**Fixed**

- The completion list stayed open when switching between query tabs. Switching tabs does not
  deactivate SSMS, so nothing else noticed; the list now closes when its editor loses focus, and
  when the caret moves to another line.

## 2026.902.1.2

**Fixed**

- The completion list could appear outside SSMS, over the desktop, and followed you onto another
  virtual desktop. It was a top level window with no owner. SSMS now owns it, and it closes when
  SSMS stops being the active application.

## 2026.902.1.1

**Added**

- **Date stamped versions.** `publish.ps1 -Date -Major 1` produces `yyyy.MMdd.<major>.<minor>`
  and works the minor out from what is already published.
- **Terminate statements with ;** in Options, on by default, holding whichever style is picked.

## 1.5.0

**Added**

- **Choosing a procedure writes the call**, not just the name: every parameter on its own line as
  a named argument, types shown, optional ones marked. **OUTPUT parameters** bring their `DECLARE`
  lines above and a `SELECT` below, since a call that omits the keyword fails silently and one
  naming an undeclared variable does not run at all.
- **F12** opens the definition of the procedure, function, view or trigger under the caret.
- Routine parameters are read into the catalogue, from a fourth `sys.*` query.

## 1.4.1

**Fixed**

- The IntelliSense list appeared far from the caret on a scaled display: the DPI came from
  `Application.Current.MainWindow`, which is often null in SSMS, and the fallback was wrong by
  exactly the scale factor. It now comes from the editor's own monitor, and the list is clamped
  to that monitor.
- **Snippets now win on Tab.** With the list open, `ssf` + Tab committed whatever the list had
  highlighted instead of expanding the snippet.

## 1.4.0

**Added**

- The **snippet file** can be moved — a shared folder for a team, or a repository.

**Changed**

- Options renamed from **Jarvis SQL Formatter** to **Jarvis**.

## 1.3.6

**Changed**

- The query history window opens about twice as tall, with wider columns.

## 1.3.5

**Fixed**

- **Open in editor** failed with `E_FAIL`. It called one command name that SSMS may not have and
  that is disabled while focus is in a tool window. It now hands focus back first, tries several
  names, and falls back to opening the query as a file, then the clipboard. It also verifies a
  new window actually opened before writing, so the query can never land in the middle of the
  script you already had open.
- Choosing a query now closes the history window.

## 1.3.4

**Added**

- The **query history file** can be moved, and falls back to the default when the path cannot be
  written to rather than silently dropping every query.

**Fixed**

- The history window failed to open at all with "Catastrophic failure": a tool window's content
  has to exist before the shell builds the frame around it.

## 1.3.3

**Fixed**

- The **Query** column in the history was always blank — it bound to a method rather than a
  property, which WPF renders as an empty cell without complaining.
- An empty history now says which kind of empty it is, rather than looking broken.

## 1.3.2

**Fixed**

- Splitting an export by size produced wildly uneven files — a 464 KB file next to a 41 MB one —
  because each file was planned by splitting the whole result set again, which moved every
  boundary. Files are now planned forward from where the export has reached, and each one is
  measured after it is written: anything over the limit is written again smaller, so the maximum
  is a real maximum.

**Changed**

- The size split is a single **maximum** rather than a minimum and maximum.

## 1.3.1

**Added**

- A long export runs on a **background thread** with a **progress window** and a **Cancel**
  button, instead of freezing SSMS.

**Fixed**

- `.xlsx` files came out about a fifth of the size asked for, because the split was planned from
  the uncompressed size and a workbook is a compressed zip.

## 1.3.0

**Added**

- **Every export asks how to split it**, because the answer depends on the result set: one file,
  a number of rows, or a maximum size. It shows the total size before you choose and what your
  choice will produce.

## 1.2.1

**Added**

- Exports split into files of 500,000 rows by default, for Excel and CSV alike. Every file
  carries the header row, and a worksheet is capped at Excel's own 1,048,575 row limit.

## 1.2.0

**Added**

- **Query history.** Every query you run is recorded with the server, database and time, and
  searchable by text, server and date range.

## 1.1.3

**Fixed**

- Exporting a large result set failed with "capacity was less than the current size". Both
  writers built the whole file as one string first; they now stream, so there is no size ceiling
  and half the peak memory.
- A trailing dot in the suggested file name, which Windows silently drops.

## 1.1.0

**Added**

- **Export the results grid** to a real `.xlsx` workbook or to pipe delimited CSV, from the
  grid's right click menu or **Jarvis ▸ Results**. Headers included, numbers written as numbers,
  and anything that only looks like a number — `007`, a leading zero phone number — kept as text.
