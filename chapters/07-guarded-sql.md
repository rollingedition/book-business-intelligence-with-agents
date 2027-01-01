---
chapter_id: guarded-sql
---

# Let the agent write SQL inside guards

By the end of this chapter, you can handle the questions no metric covers by letting the agent write SQL that runs read-only on a database holding only the rows and columns its role may read, and that is parsed, checked against an allowlist of tables, bounded in rows, size, cost and time, repaired once from an error, and transpiled to your warehouse's dialect. You can also tell from the golden questions when such a question should become a metric instead.

[Chapter 6](#metrics-first) sent the questions of the shop, which sells outdoor and camping gear across three regions, to governed metrics first, and its semantic layer holds ten metrics that cover the monthly finance questions. Plenty of questions fall outside them. The long tail is the many cases that each come up rarely but together can make up a large share of the total. In analytics, it's the varied, often one-off questions that no predefined metric covers. At the shop, they include how much revenue came from orders that included a tent, and what share of sessions converted. Chapter 6's agent declines those, which is honest and frustrating. Ten of the shop's golden questions are in the long tail, listed in [the section on promoting them](#metric-or-sql).

For the long tail, the agent has to write SQL. [Chapter 4](#layered-context) already had it do so, and ran the SQL as written on a connection that can't write. This chapter puts guards around it. DuckDB's own documentation says to "Treat SQL in DuckDB like code in Bash or Python. Do not execute SQL from untrusted sources without proper sandboxing" ([DuckDB](https://duckdb.org/docs/2.0/operations_manual/securing_duckdb/overview.html)). A model's SQL is SQL from an untrusted source in that sense, whoever typed the question.

So the security boundary is the database: the agent connects read-only, to a database that holds only views limiting the rows and columns its role may see. The parser's checks in `lib/sql_guard.py`, the timer and the cost check are a teaching layer and defence in depth. They catch mistakes, give the model refusals to repair from, and bound cost and time, but they don't keep data from a role. Drafts of the parser were bypassed, as [the replay section](#replay-the-bypasses) shows, and any parser can be.

## Give the agent a database with only what it may read {#least-privilege-database}

Least privilege is the security principle of giving each user, program or AI agent only the access its task needs, and nothing more. If one of them is misused or tricked, the damage is limited to what it could reach. Here it means that the agent's SQL runs on a connection that can reach what the agent may query and nothing else. That comes before any check on the SQL, because a check is a judgement about text, and when the judgement is wrong, the database decides what the query reaches.

[Chapter 1](#meet-the-shop)'s `warehouse.connect()` is read-only, but it sees everything: the `raw` schema, the legacy mart and the semantic views. So `agent_warehouse()` in `lib/warehouse.py` copies the seven marts the agent may read, named one by one in `AGENT_TABLES`, into a second database file, and opens it read-only. File access and extensions are off, memory is limited to 1 GB and each query to two threads, and the settings are locked, so a query can't switch any of it back on. A setting is only as good as the attempts that test it, so the example sends six attempts straight to the agent's database, with no guard in front, and then reads DuckDB's catalog.

[Example: agent-warehouse](../examples/agent-warehouse.py)

The shop's warehouse has {{out:agent-warehouse:tables in the shop's warehouse}} tables, and the agent's database keeps {{out:agent-warehouse:tables in the agent's database}} of them. A query on `raw.customers` gets `{{out:agent-warehouse:raw table}}`. Nothing refused it, because the schema isn't there, and the legacy mart isn't there either. Attaching the shop's file, reading any other file and loading an extension all fail. A `SET` that would turn file access back on fails too, because the configuration is locked. DuckDB's documentation calls such settings "defense-in-depth" and adds that they "are not a substitute for proper sandboxing" ([DuckDB](https://duckdb.org/docs/2.0/operations_manual/securing_duckdb/overview.html)).

One thing no setting hides is the catalog. A database catalog is the set of built-in tables and views, such as those in `information_schema`, in which a database describes itself: its tables, their columns and types, and often its settings. DuckDB's catalog also has functions, such as `duckdb_settings()`. In the agent's database the catalog lists {{out:agent-warehouse:catalog, tables it lists}} tables, all of them ones the agent may read, and {{out:agent-warehouse:catalog, settings it lists}} settings, and it names {{out:agent-warehouse:catalog, database files it names}} database file with its path on disk. The database can't refuse those reads, so [the allowlist section](#read-only-allowlist) refuses them in the parser.

**Working rule:** Run the agent's SQL on a connection that can reach only what the agent may query: a role with only those grants, or, in DuckDB, a read-only database file that holds only the allowed tables, with file access and extension loading off and its settings locked. Name the allowed tables one by one. Then list what the database can't hide, such as its catalog, and refuse those reads in the guard.

## Give each role a database of views {#views-per-role}

[The agent's database](#least-privilege-database) leaves out whole tables, but the shop's people don't all see the same rows and columns of the rest. Five roles ask the agent questions, written down in `examples/data/shop/roles.toml`, which [chapter 9](#who-may-see-what) explains. EMEA's regional lead sees EMEA's rows only, finance sees customers with names and emails masked, and support sees orders without revenue. A role's view of a table returns the rows that role may see, with a masked column holding a constant and a denied column left out. The view, not the parser, should decide what the role reads.

Real warehouses do this with grants. PostgreSQL's documentation shows a view that hides a column, granted to a role that can't read the table beneath it, and warns that such a view can't reliably conceal rows unless its `security_barrier` flag is set ([PostgreSQL](https://www.postgresql.org/docs/current/rules-privileges.html)). Snowflake's secure views hide their definition and skip optimizations that could expose filtered rows ([Snowflake](https://docs.snowflake.com/en/user-guide/views-secure)). Its [row access policies](https://docs.snowflake.com/en/user-guide/security-row-intro) and masking policies attach the same rules to the table itself, so the mask applies wherever the column appears ([Snowflake](https://docs.snowflake.com/en/user-guide/security-column-ddm-intro)). So in production, the agent's warehouse user has a read-only role with `SELECT` on the role's secure views and nothing else.

DuckDB has no roles or `GRANT`, and a view can be read only by a connection that can read the tables under it. So `agent_warehouse(con, policy=...)` builds each role its own database: every table in it is the role's view of a mart, written out as a table of the same name, and opened read-only with [the same locked settings](#least-privilege-database). The views come from chapter 9's `Policy.subquery()`, so each rule is written once. The example sends three queries the guard accepts, since it knows tables and columns but not roles, straight to each role's database, then replays a catalog bypass that a draft of the guard let through.

[Example: role-database](../examples/role-database.py)

Each query passed the guard, and each got only what the role's views hold. Counting regions in the orders table gives {{out:role-database:EMEA's regional lead, every mart}} on every mart and {{out:role-database:EMEA's regional lead, role's database}} on the lead's database. Finance's search for emails that start `customer-0004` matches {{out:role-database:finance, every mart}} customers on every mart and {{out:role-database:finance, role's database}} on finance's, because every email in finance's database is `(masked)`.

Support's sum of net revenue fails with `{{out:role-database:support, role's database}}`, because the column isn't there. The bypass, a CTE named like DuckDB's catalog, lists {{out:role-database:support, catalog bypass, tables listed}} tables in support's database, and none of them names `net_revenue_eur`, the column the sum needs, which the example asserts. A write fails as read-only.

**Working rule:** Make the database the boundary: connect the agent read-only, as a role that can read only views limiting the rows and columns that role may see, through secure views, row access policies and masking policies where the warehouse has them. In DuckDB, give each role its own read-only database of those views. Generate the views from the same policy the rest of your stack uses, and test them with queries the parser accepts.

## Parse the SQL before it runs {#parse-before-running}

A guard can only check what it can see, and SQL as text shows almost nothing: a check for the word `DELETE` misses a comment, a quoted name and a dozen ways to write the same statement. Parsing is the step that turns text in a formal language, such as SQL, into a tree of its parts: for SQL, the statements, tables, columns and functions. A program can then check the structure of the text instead of searching it for strings of characters. Each part is a node of the tree, so every later check looks at nodes, not characters. sqlglot, at {{version:sqlglot}}, parses SQL in DuckDB's dialect and many others, and the same tree later becomes SQL again. Its README is clear about what parsing doesn't do: "SQLGlot is a transpiler, not a validator. A query that parses successfully may still fail at execution time" ([sqlglot](https://raw.githubusercontent.com/tobymao/sqlglot/v30.27.0/README.md)). So the guard parses first, then checks the tree against the warehouse it will run on.

For `gq-017`, net revenue in each of the shop's countries in 2025, [chapter 4](#measure-each-layer)'s recording with all four layers of context holds a reply that groups by a country column of the calendar table. To see what the guard makes of it, the example parses that reply, lists the tree and runs the guard's `check()` on it, then parses one string holding two statements and a broken query, to show where parsing stops.

[Example: parse-agent-sql](../examples/parse-agent-sql.py)

The tree's root is a `{{out:parse-agent-sql:root}}`, and it reads {{out:parse-agent-sql:tables read}}. A parser alone would let `d.country` through, because it never looks at the tables' columns. Qualifying the columns does. To qualify a column in SQL is to name it with the table it belongs to, such as `orders.total` instead of `total`. Tools do this by looking each column up in the schema, which also exposes columns that don't exist. `check()` qualifies every column against the columns of the tables the query may read, with sqlglot's `qualify`, which raises an error for a column it can't place.

Here it refuses with `{{out:parse-agent-sql:guard refuses}}`: `{{out:parse-agent-sql:guard message}}`. The message then lists the columns of {{out:parse-agent-sql:message then lists the columns of}}, which the model needs to fix the query. Run as written, the query would have failed in DuckDB with `{{out:parse-agent-sql:DuckDB, had it run}}`.

`SELECT 1; DROP TABLE analytics.fct_orders` is two statements, {{out:parse-agent-sql:statements in one string}}, so the guard accepts exactly one.

A query missing a closing parenthesis raises sqlglot's `ParseError`, whose `errors` list gives each problem's fields, {{out:parse-agent-sql:parse error fields}}. For the example's broken query, the description is `{{out:parse-agent-sql:parse error}}`, at line {{out:parse-agent-sql:parse error line}}, column {{out:parse-agent-sql:parse error column}}. The guard passes those to the model, as [the repair section](#repair-once) uses them.

**Working rule:** Parse the agent's SQL into a tree before anything runs, in the dialect of the warehouse that will run it, and accept exactly one statement. Check nodes, never text. Treat a query that parses as a query whose shape you can now inspect, not as one that is valid, and resolve its columns against the tables it may read before you send it to the warehouse.

## Allow only read-only queries on known tables {#read-only-allowlist}

With the agent's SQL [parsed into a tree](#parse-before-running), the guard can ask two questions of it: does it only read, and does it read only what it may? Checking the statement at the root isn't enough. In DuckDB a common table expression, a CTE, can hold a `DELETE` with `RETURNING` inside a `SELECT`. So the guard accepts only a query at the root, then walks every node of the tree and refuses any statement that writes, changes settings or reaches outside the warehouse.

One hostile query, sent through the guard and straight to the agent's read-only database, and to a writable copy of the shop in a temporary folder, shows what a write would do. Its CTE deletes every refund over 50 euros, and its outer `SELECT` counts them.

[Example: block-a-delete](../examples/block-a-delete.py)

The root is a `{{out:block-a-delete:root}}`, so a root check would pass it. The walk finds {{out:block-a-delete:statements in the tree}}, and the guard refuses it. The read-only database refuses too, and its message names the statement it saw as a `SELECT`.

On the writable copy, the query returned {{out:block-a-delete:writable copy, the query's answer}}, a plausible count of refunds, and `analytics.fct_refunds` went from {{out:block-a-delete:writable copy, refunds before}} rows to {{out:block-a-delete:writable copy, refunds after}}. Nothing in the answer says rows were deleted. The read-only database is what makes that impossible; the parse check turns it into a refusal the model can read.

The second question is which tables. The agent's database already leaves out `raw` and `analytics.orders_legacy`, the old definition of revenue that [chapter 2](#the-tempting-table) warned about. The guard checks the same list in the parser too, as an allowlist, because its refusal names the tables a repair needs, and because it must refuse DuckDB's catalog. An allowlist is a list of the only items permitted, such as the tables a query may read or the addresses that may connect. Anything not on it is refused, including what nobody thought to block. Here the list is every table in the agent's database, read by `allowed_schema()` with each table's columns, and the same mapping is the schema `qualify` resolves columns against. The allowlist is its own check, because `qualify` doesn't check that a table exists.

A name without a schema can name a CTE, which is visible only in the query whose `WITH` defines it, in that query's subqueries, and to the CTEs after it in the same `WITH`. The guard's `refers_to_cte()` follows those rules, and refuses any other name without a schema. To test the allowlist, the example tries six ways around it, the last a CTE named like DuckDB's catalog, and then runs every golden question's golden SQL through the guard.

[Example: block-raw-tables](../examples/block-raw-tables.py)

All six are refused, and three of them aren't table names at all. A file path in the `FROM` clause parses as a table named after the path, so the allowlist refuses it. `read_csv()` parses as a function in the table's place, and the guard refuses anything in `FROM` other than a table, a subquery or a `VALUES` list, which covers `range()`, `unnest()` and `query_table()` too. The CTE named `duckdb_tables` is defined inside a subquery, so the `duckdb_tables` after it names DuckDB's catalog view, and the guard says so: `{{out:block-raw-tables:CTE named like the catalog}}`. It refuses every catalog name, such as those starting `duckdb_` or `pg_`, and every function that reads the instance, such as `current_setting()`. Any other function must be on `ALLOWED_FUNCTIONS`, the functions the shop's analytics need.

The last two lines show what the allowlist costs. It refuses {{out:block-raw-tables:golden queries the allowlist refuses}} golden queries: {{out:block-raw-tables:refused golden queries}}. Marketing spend has no mart, and duplicate sign-ups exist only in `raw.customers`, because the mart removed them.

**Working rule:** Accept only a query at the root, walk every node for a statement that writes, and allowlist tables by schema and name, with nothing but tables and subqueries in `FROM`. Resolve a name without a schema as a CTE only where a CTE of that name is visible, refuse the database's catalog by name, and allow only the functions your analytics need. Check the same list the agent's database holds. When a golden question needs a table off the list, give it a mart or a metric, not a wider list.

## Bound the rows and the cost {#bound-rows-and-cost}

A query that only reads [the allowed tables](#read-only-allowlist) can still hurt: it can return every row of a fact table into the agent's context, or join three fact tables with no join condition and run for hours. The guard bounds both, and the time. For rows, it adds a `LIMIT`, and after the run it refuses a result longer than 50,000 characters, since one row can hold a whole column.

For cost, the guard reads the query's plan. `EXPLAIN` is an SQL command that shows how a database would run a query, its query plan, without running it. The plan lists each step, often with an estimated number of rows, so you can spot an expensive query before it runs. DuckDB's plan gives the estimates ([DuckDB](https://duckdb.org/docs/2.0/guides/meta/explain.html)), and the guard holds the largest to a limit.

For time, the guard needs its own timer, because DuckDB has no statement timeout, and its documentation says to "Implement strict query timeouts at the application level" ([DuckDB](https://duckdb.org/docs/2.0/operations_manual/securing_duckdb/overview.html)).

The costly mistake is [chapter 2](#joins-that-fan-out)'s fan-out taken to its end: orders, lines and refunds in one `FROM` clause with no keys. The plan-size limit refuses the keyless join before anything runs. The example sets that plan beside the same sum joined on `order_id`, checks the limit against the golden queries, and then tries three more things: a `LIMIT` the agent wrote, a query for too many rows, and the keyless join under the timer alone.

[Example: explain-before-running](../examples/explain-before-running.py)

The keyed join's largest step is a `{{out:explain-before-running:joined on order_id, largest step}}` of {{out:explain-before-running:joined on order_id, estimated rows}} rows. Without keys, the largest step is a `{{out:explain-before-running:no join keys, largest step}}` of {{out:explain-before-running:no join keys, estimated rows}} rows, and the guard refuses it with a message that tells the model to join on keys. The guard also refuses a plan with any step that has no estimate, such as an `UNNEST` that makes rows from a list, because it can't price such a plan.

Of the {{out:explain-before-running:golden queries estimated}} golden queries the allowlist accepts, {{out:explain-before-running:golden plans with a step that has no estimate}} have a step without an estimate, and the largest estimate among them is {{out:explain-before-running:largest estimate among golden queries}}, against a limit of {{out:explain-before-running:limit on estimated rows}} rows, a rule of thumb for the shop's size.

{{fig:plan-row-estimates}} draws golden estimates, floored at 1,000, and the keyless join, at {{out:figure-plan-row-estimates:join with no keys over the limit}} the limit.

![Golden queries sit far below the limit, keyless joins far above](../examples/figures/plan-row-estimates.svg "Each golden query's largest row estimate, and the keyless join's, against the guard's limit")

[Example: figure-plan-row-estimates](../examples/figure-plan-row-estimates.py)

A cross product isn't always a mistake, either: DuckDB's plan for the golden query of {{out:explain-before-running:golden plans with a cross product}}, units per order, has one, and that query is correct.

The `LIMIT` needs care. sqlglot's `.limit()` replaces the `LIMIT` a query already has, so a top-five query given `.limit(1001)` ends in `{{out:explain-before-running:sqlglot's .limit(1001)}}` and stops being a top five. The guard keeps the smaller limit, which is {{out:explain-before-running:guard's limit on the top five}}, and sets its own limit one row more than the 1,000 it allows, so it can tell a result that was cut from one that fits. A query for every order is refused: `{{out:explain-before-running:every order (rows)}}`. The first 1,000 rows would look like an answer, so a refusal makes the model aggregate.

The time limit is the backstop for estimates that are wrong. Under the timer alone, the join without keys shows whether the backstop holds. `run_with_timeout()` calls DuckDB's `interrupt()`, which DuckDB acts on between the batches of rows a query reads, so this query stops: `{{out:explain-before-running:no join keys, timer alone (timeout)}}`. The connection then answers the next query, and counts {{out:explain-before-running:connection still answers}} orders.

**Working rule:** Bound every query four ways: a row limit that keeps a smaller one the agent wrote, a limit on the result's size, a plan-size limit from `EXPLAIN` checked before the query runs, and one deadline over every step of the guard, planning included. Refuse a result over either limit rather than cut it, and refuse a plan with a step that has no estimate. Set the plan limit from your own known-good queries. Never use `EXPLAIN ANALYZE`, which runs the query, and rely on the deadline and the result limits, not the estimate.

## Enforce the deadline by killing a process {#time-the-plan}

[The bounds section](#bound-rows-and-cost) stopped a slow query with an interrupt, but DuckDB acts on `interrupt()` only where it checks for one, and it can compute a constant while planning, before any such check. So the timer can't be relied on, but a killed process stops wherever it is.

That's why the guard plans and runs the agent's query in a worker. A worker, or worker process, is a separate process that does a job for a main program. A risky or slow job, such as a query written by a model, can then be limited, timed and stopped without harming the main program. The guard's worker is started by `Worker` in `lib/sql_guard.py` and opens the agent's database file read-only with the guard's settings, and the guard kills it when the 5-second deadline passes. At most 1,001 rows come back through a pipe, and an oversized result is refused inside the worker.

The query below compares each order ID with a constant sum over 30 million generated numbers, through list functions the guard's list refuses, which the example lets past so the plan is reached. Its plan is taken first with a small constant, 18, on two connections, and then a worker plans the full query under a half-second deadline.

[Example: stop-a-slow-plan](../examples/stop-a-slow-plan.py)

With the small constant, the plan reads {{out:stop-a-slow-plan:EXPLAIN with a small constant, shop's connection, folding on}} on the shop's connection, where DuckDB folds constants, and {{out:stop-a-slow-plan:EXPLAIN with a small constant, agent's database, folding off}} on the agent's database, where it doesn't ([DuckDB](https://duckdb.org/docs/2.0/configuration/overview.html)). In both, DuckDB computed the constant while planning and found no order ID under it. For the full constant that is the slow step, so folding off is only a second line of defence, and the guard relies on the kill. In a worker with a half-second deadline, the plan doesn't come back on the shop's connection, and the worker is stopped afterwards.

**Working rule:** Start the deadline when the agent's SQL arrives, and run `EXPLAIN` under it as well as the query. Enforce it by killing a separate process with its own read-only connection, not with an interrupt. Check on your own database that a stopped plan and a stopped query really stop.

## Replay the attacks on the guard {#replay-the-bypasses}

A first draft of the guard trusted its parse checks and bounds, on chapter 1's connection, which could see every schema, and a critic got past the parser three ways. A CTE named like a catalog view returned the `CREATE` statement of every table, `raw` included. A constant folded while planning outran the timer. A cross product with `unnest(range(200000))` passed the plan-size limit, because a step with no estimate counted as small. Each was a place where the guard's model of SQL and the database disagreed, and the database's reading is the one that runs. Two security reviews found more ways past the hardened guard.

The reviews' attempts and three smaller ones, replayed against each layer, show which one holds. Some go straight to the agent's database, and each goes through the guard with its 5-second limit.

[Example: replay-guard-bypasses](../examples/replay-guard-bypasses.py)

Every attempt is refused. The CTE named `duckdb_tables`, sent to the agent's database alone, returns {{out:replay-guard-bypasses:CTE named duckdb_tables, database alone}}: the catalog can't show the agent a table it may not read, because none is there. The slow plan and `unnest()` are refused as functions off the list, as in `{{out:replay-guard-bypasses:slow plan, guard}}`. One row holding every customer's name and email, `{{out:replay-guard-bypasses:every email in one row, database alone}}`, is refused as too large.

The second review's first attempt matches a pattern against each customer's email repeated 200,000 times. It passed the parser and the plan's limit, and outran an interrupt, which DuckDB checks for only between batches of rows; one batch here holds {{out:replay-guard-bypasses:regex, characters to match in one batch of 2,048 rows}} characters. The function list now refuses it: `{{out:replay-guard-bypasses:regex on a repeated email, guard}}`. Run with `repeat()` and `regexp_matches()` allowed, under the review's 2-second limit, it is `{{out:replay-guard-bypasses:regex, guard without the function list}}`, stopped by the deadline or the worker's memory cap, whichever came first. The worker is stopped too, and the guard's next query {{out:replay-guard-bypasses:regex, the guard's next query}}.

`current_database()` and `version()`, which alone return `{{out:replay-guard-bypasses:database name and version, database alone}}`, had passed; the guard now checks every function. Six hundred nested subqueries ran sqlglot's parser out of stack and crashed that draft. At {{version:sqlglot}}, sqlglot raises a parse error there instead, and the guard rejects the query for its depth: `{{out:replay-guard-bypasses:600 nested subqueries, guard}}`.

A final review added two. The guard now refuses `SIMILAR TO`, a regular expression as an operator, which sqlglot {{version:sqlglot}} reads as a function: `{{out:replay-guard-bypasses:SIMILAR TO on an email, guard}}`. A temporary macro named `sum`, which the database alone accepts, makes the next sum {{out:replay-guard-bypasses:temp macro named sum, database alone, the next sum}}. The parser refuses the macro, and had it got through, the worker, starting each query on a fresh cursor, would drop it, so the next sum is the real one.

The last attempt joins orders to every customer who didn't place them, which the parse rules allow, and the plan's limit refuses it: `{{out:replay-guard-bypasses:join on inequality, guard}}`. At DuckDB {{version:duckdb}}, `EXPLAIN` puts that step at about {{out:replay-guard-bypasses:join on inequality, estimated rows in millions}} million rows, close to the {{out:replay-guard-bypasses:join on inequality, rows it joined}} rows the join produces on the database alone. The DuckDB patch release the book pinned before it estimated the same join at about 215,000 rows, so the guard ran it. An estimate that moves that far between two patch releases is no guarantee: the plan's limit catches the mistakes the estimator sees, and the kill, the result limits and the memory limit bound the rest. [The production section](#guarded-sql-in-production) lists what remains.

**Working rule:** Rely on the database's limits, and treat the parser as defence in depth. Keep every attack anyone finds as a test: replay it against the agent's database alone and through the guard, and check that each is refused by the layer you expect. When an attack gets past the parser, ask first why the database let it reach anything, and then fix the parser.

## Repair once from the error {#repair-once}

Repair is giving a model the error or refusal that its output caused, such as a database error from SQL it wrote, and asking for a corrected version. A limit on the number of attempts makes sure that a failing request ends. Here the limit is one: the model gets the guard's refusal or the warehouse's error once, and the guard runs what it writes next. The research says when repair helps. MAC-SQL's Refiner, which corrects SQL from the error message, added 4.6 points on BIRD's dev set with GPT-4 ([Wang et al.](https://arxiv.org/abs/2312.11242), Table 3). Repair without an outside signal is weaker: models "struggle to self-correct their responses without external feedback" ([Huang et al.](https://arxiv.org/abs/2310.01798)), and in DIN-SQL a prompt that told GPT-4 its SQL was buggy lowered its Spider score from 73.3 to 70.0 ([Pourreza and Rafiei](https://arxiv.org/abs/2304.11015), Table 5). So the guard repairs only on an outside signal, its own refusal or DuckDB's error, and the repair prompt asks for a correction only when the message shows how to make one.

The repair prompt is `GUARD_REPAIR` in `lib/prompts.py`: the model's own reply, the message, and the instruction to reply with corrected SQL or a line that starts `cannot answer:`. `answer_with_repair()` in `lib/sql_guard.py` runs it at most once per question. The recording `guarded-sql-runs` holds only the repair calls, made with the book's pinned model, Qwen3-4B-Instruct-2507 in a 4-bit file, chosen as [chapter 1](#ask-for-sql) explains. Each first reply is replayed from chapter 1's schema-only recording or [chapter 4](#measure-each-layer)'s layered one, and the model was called only where the guard refused that reply or DuckDB failed: {{out:repair-from-error:schema-only, refused or failed first}} times for schema-only SQL and {{out:repair-from-error:layered, refused or failed first}} for layered SQL on the dev split. The same run repaired the test split's replies, which [the long-tail section](#metric-or-sql) uses. Scoring the repairs on their own shows whether they help: the example scores both kinds of first reply on the dev split's {{out:repair-from-error:layered, questions}} answer questions, and prints two repairs in full: the layered run for `gq-017` from [the parse section](#parse-before-running), and the schema-only run for `gq-001`, net revenue in fiscal year 2026.

[Example: repair-from-error](../examples/repair-from-error.py)

Repair worked as a mechanism. For `gq-017`, the guard's message named the unknown column and listed the orders table's columns, and the model moved `country` from the calendar to the orders table. The repaired query {{out:repair-from-error:gq-017 layered, after repair}}. For schema-only SQL, {{out:repair-from-error:schema-only, ran after repair}} of the {{out:repair-from-error:schema-only, refused or failed first}} refused or failed queries ran after one repair.

It didn't make answers right. Schema-only SQL got {{out:repair-from-error:schema-only, correct after repair}} repaired answers correct, and layered SQL {{out:repair-from-error:layered, correct after repair}}. The repaired `gq-017` returns every country, and the golden question is asked by EMEA's regional lead, who should see EMEA's countries only: a rule that [the lead's own database](#views-per-role) enforces, and that no SQL error reveals.

For `gq-001`, the guard refused `fiscal_year`, which the model had looked for on the orders table, and the model's fix filtered on the calendar year of the UTC timestamp instead. That query {{out:repair-from-error:gq-001 schema-only, after repair}}, but it answers a different question. Meanwhile layered SQL ran first time on {{out:repair-from-error:layered, ran first time}} questions, with {{out:repair-from-error:layered, wrong first time}} of them wrong, and repair never sees those, because nothing failed. On the shop's dev split, repair turned visible errors into answers that run and are wrong, harder to catch than an error.

**Working rule:** Repair at most once, and only from an outside signal: the guard's refusal or the warehouse's error, passed to the model with its own SQL and a prompt that doesn't assume the SQL is wrong. Let the model decline in the repair. Score repaired answers on their own, apart from first-time answers, and if your golden questions show they are rarely right, decline on a refusal instead of repairing.

## Transpile to the warehouse's dialect {#transpile-to-the-warehouse}

The shop's warehouse is DuckDB, and most readers' isn't. The same tree can be written in another dialect, as [chapter 5](#any-dialect) did for the semantic layer's SQL. What is transpiled is the guard's SQL, with every identifier quoted. sqlglot's transpiler translates what it knows and, by default, warns and makes a "best-effort translation" of what it can't. With `unsupported_level=ErrorLevel.RAISE`, which `transpile()` in `lib/sql_guard.py` uses, it raises instead ([sqlglot](https://raw.githubusercontent.com/tobymao/sqlglot/v30.27.0/README.md)). Neither tells you that the result means the same thing on the target.

A long-tail query, net revenue by weekday and month in 2025, shows the quoting problem: the example writes it for Snowflake twice, with the guard's quotes and then without them. A query with DuckDB's `histogram()` aggregate, which is on the guard's function list, shows what the transpiler does with a function it doesn't know.

[Example: transpile-to-snowflake](../examples/transpile-to-snowflake.py)

Kept quoted, the table becomes `{{out:transpile-to-snowflake:kept quoted, Snowflake reads}}`. In Snowflake that names a different table, because Snowflake folds unquoted names to upper case and treats quoted names as case-sensitive ([Snowflake](https://docs.snowflake.com/en/sql-reference/identifiers-syntax)). So `transpile()` drops the quotes unless asked to keep them, and the second version reads `analytics.fct_orders`. sqlglot rewrote `strftime()` as `TO_CHAR()` with Snowflake's format, and it knew every function in the query, so {{out:transpile-to-snowflake:functions passed through unchanged}} passed through.

That clean result still changes the answer. `dayname()` came out as `DAYNAME()`, and the two names don't mean the same thing. DuckDB's [`dayname()`](https://duckdb.org/docs/2.0/sql/functions/date.html) gives the English name of the weekday, which here is `{{out:transpile-to-snowflake:DuckDB's first weekday}}`, while [Snowflake's](https://docs.snowflake.com/en/sql-reference/functions/dayname) gives a three-letter day-of-week name. The same rows get different labels, so a golden result that says `Friday` fails on Snowflake. The channel mix is the other failure: `histogram` is a function sqlglot doesn't know, so it was written out unchanged, `{{out:transpile-to-snowflake:channel mix in Snowflake}}`, with no error. `transpile()` lists such functions, here {{out:transpile-to-snowflake:functions passed through in the channel mix}}, so you can refuse them or check them by hand.

**Working rule:** Let the agent write the dialect your golden questions are checked in, guard that SQL, and transpile the guard's output, not the agent's text, with errors raised for what the transpiler knows it can't translate. Drop the guard's quotes for warehouses that fold unquoted names to upper case, refuse functions the transpiler passed through, and run the golden questions on the target warehouse before you trust a transpiled answer, because a function with the same name can return different values.

## When to prefer a new metric over SQL {#metric-or-sql}

The database and the guards make the agent's SQL safe to run: limited to its role's views ([the views section](#views-per-role)), bounded and repaired once. None of them makes it right. A metric is right by construction, because a person defined it once. So guarded SQL is for questions asked once, and a question that keeps coming back, or whose number goes into a report, should become a metric. To tell them apart, score the guarded path on the long tail of golden questions and read every wrong answer.

The shop's long tail is the ten answer questions that no metric or dimension in `examples/data/semantic/` covers, such as orders that include a tent, session conversion and discount. {{out:long-tail-score:long tail questions on dev}} of the ten are on the dev split and {{out:long-tail-score:long tail questions on test}} on the held-out test split. Two questions are too few to score, so the long-tail number comes from test. The guard and the repair prompt were fixed on dev, and nothing changed after we read test once; [chapter 4](#measure-each-layer) already scored the first replies there. We score that path first, then promote one question in a copy of its YAML.

[Example: long-tail-score](../examples/long-tail-score.py)

On dev, guarded SQL gets {{out:long-tail-score:long tail dev correct}} right; on test, {{out:long-tail-score:long tail test correct}}, with {{out:long-tail-score:long tail test declined}} declined. The decline is `gq-034`, return on marketing spend: the guard refused `raw.marketing_spend`, and in its repair the model answered that no allowed table holds spend, which is right. The fix is a mart.

Every wrong answer ran cleanly through every guard. For `gq-007`, the model made both mistakes [chapter 4](#measure-each-layer) found: it wrote the category `tents` where the shop stores `Tents`, so the sum came back `{{out:long-tail-score:gq-007 first row}}`, and it sums only the tent lines, where the question asks for the whole revenue of orders that included one. For `gq-032`, gross margin, the model subtracted net revenue from gross revenue, which gives the tax, and joined the order lines on `order_id`, so each order counts once per line, [chapter 2](#joins-that-fan-out)'s fan-out: `{{out:long-tail-score:gq-032 first row}}`. The plan-size limit doesn't catch a fan-out on a key. For `gq-033`, it gave conversion as a percentage where the shop reports a fraction: `{{out:long-tail-score:gq-033 first row}}`. For `gq-038`, net revenue and orders by weekday, revenue is right and the order count isn't: `{{out:long-tail-score:gq-038 first row}}`. The model left cancelled orders out of the count, where the shop's `orders` metric keeps them.

`gq-038` is the one to promote. The shop defines both its metrics and lacks only a weekday dimension: three lines of YAML on the orders semantic model, with the expression `dayname(order_date_local)`. With it, the question becomes a metric request grouped by `order__weekday` in 2025, and that matches the golden result. That isn't a held-out result: we chose it from `gq-038`'s failure on test. The book's layer is unchanged, so `gq-038` stays in test; in your own layer, move it to dev. `gq-034` and `gq-037` need a mart first, because the agent rightly can't read `raw`. Lookups such as `gq-036`, one order's refunds and their reasons, are what guarded SQL answers well.

**Working rule:** Send a question to guarded SQL only when no metric covers it, and score that path on its own long tail of golden questions. Promote a question to the semantic layer when it recurs, when its answer goes into a report, or when guarded SQL gets it wrong on a definition, as with what counts as an order. Leave one-off lookups on the guarded path. When a question needs a table off the allowlist, build the mart and its metric rather than widening the list.

## What goes wrong in production {#guarded-sql-in-production}

A guard that passed its tests can still be wrong in use, because the warehouse, the roles and the function lists keep changing under it, and each failure below comes with the symptom that reveals it.

**A wrong answer passes every guard.** The database and the guards limit what a query reads and costs, not what its number means. Execution-based correction can't fix SQL that runs and is wrong, which is why Hong et al. add error detection before repair ([Hong et al.](https://arxiv.org/abs/2603.03742)), and Chaturvedi et al. guide the correction with a taxonomy of errors ([Chaturvedi et al.](https://arxiv.org/abs/2509.00581)). You notice only by scoring the guarded path on golden questions, and by reading answers whose result is empty, `NULL` or a percentage where you expected a fraction.

**The agent's connection sits above the views.** The boundary holds only if the agent's warehouse user can't read the tables under its views. Check its grants whenever the warehouse's roles change.

**A role's view is wrong or out of date.** A view returns what its definition says, so a missing row filter or mask leaks on every path at once. In DuckDB, each role's database is a copy made when it is built, so it must be rebuilt when the marts are. Generate the views from one policy, test each role with queries the parser accepts, and name every table one by one, so a new mart stays out until someone adds it.

**The function and catalog lists are judgements.** A function the analysts need can be missing, one on the list can still be slow, and a new DuckDB catalog function can outgrow the list. Log every `function` refusal, and review both lists with each DuckDB release.

**The guard refuses good SQL.** The guard refuses DuckDB syntax that sqlglot can't model. Log every refusal with its kind, and run every golden query through the guard in CI, as [the allowlist section](#read-only-allowlist) does.

**An estimate is not a cost.** [The replay](#replay-the-bypasses) shows one join estimated at about 215,000 rows by the DuckDB patch release the book pinned before, and at about {{out:replay-guard-bypasses:join on inequality, estimated rows in millions}} million by DuckDB {{version:duckdb}}. Keep the run-time limits whatever the plan says, and log each query's estimate beside its run time.

**A read-only database still keeps state.** A read-only DuckDB connection accepts temporary tables, views, macros and variables, so a statement past the parser could change later answers, as [the replay](#replay-the-bypasses)'s macro shows. The worker gives each query a fresh cursor; do the same in any shared connection pool.

**DuckDB's memory limit doesn't cover every value.** It "only applies to the buffer manager" ([DuckDB](https://duckdb.org/docs/2.0/operations_manual/limits.html)), so the strings an expression builds escape its 1 GB. The worker caps its own process at 1.5 GB over its size once the database is open. A worker that runs out of memory, dies or never starts raises `GuardError` (`memory` or `worker_failed`) and returns no rows: the guard fails closed. The parse checks run in the guard's own process, bounded only by the 20,000-character limit and the depth cap. Give each agent run its own guard, because a worker answers one query at a time.

**The warehouse's own limit is far away.** Snowflake's `STATEMENT_TIMEOUT_IN_SECONDS` defaults to "172800 (2 days)" ([Snowflake](https://docs.snowflake.com/en/sql-reference/parameters)). Set the agent's time limit in the guard, and a lower limit on the agent's warehouse role as well.

**Repair hides errors.** On the shop's dev split, every repaired query that ran was wrong. Record the attempts with each answer, as `answer_with_repair()` does in its `GuardedRun`, and count repaired answers in every score.

**The guard's messages describe the database.** A refusal lists the allowed tables and their columns. Build the guard on the role's own database, so it lists only what the role may see.

**Working rule:** Treat the role's read-only database of views as the control, and the guard as a layer that turns mistakes into refusals and bounds the cost. Check the agent's grants and test each role's views, run every golden query through the guard in CI, set the time limit in the guard and on the warehouse, log every refusal, estimate and repair with its answer, and score the path on its own long tail of golden questions after every change.

## Decisions this chapter made {#guarded-sql-decisions}

- **Guarded SQL is the fallback, not the default.** In this book, guarded SQL is a query that the model writes itself and that code checks before it runs, used only for questions that no predefined metric covers. The model writes it with [chapter 4](#layered-context)'s four layers of context.
- **The database is the security boundary.** The agent's SQL runs read-only on `agent_warehouse()`: a file holding the seven allowed marts, or, given a role's policy, that role's views of them. In a warehouse with roles, that is a read-only role with `SELECT` on secure views, or row access and masking policies.
- **The parser, the timer and the cost check are a teaching layer and defence in depth, not the boundary.**
- **What runs is the guard's SQL,** parsed and regenerated by sqlglot, with every column qualified and a row limit added: one statement, a query at the root, and no writing statement anywhere in the tree.
- **The allowlist is the database's tables, named one by one,** with CTE names resolved by scope, DuckDB's catalog refused, only listed functions allowed, `SIMILAR TO` and `GLOB` refused, nesting capped, and nothing but tables and subqueries in `FROM`. Two golden questions can't be answered inside it.
- **Four bounds on every query:** at most 1,000 rows and 50,000 characters, refused rather than cut; a plan whose largest step `EXPLAIN` estimates at no more than 10 million rows, a rule of thumb, with no step left unestimated; and one 5-second deadline over the checks, the plan and the run, enforced by killing the worker process, which runs each query on a fresh cursor.
- **One repair, from the guard's refusal or DuckDB's error,** with a prompt that lets the model decline. Repaired answers are scored apart.
- **Transpile the guard's output, without its quotes,** raising on what sqlglot can't translate and listing the functions it passed through.
- **Promote a question to a metric** when it recurs, when its number is reported, or when guarded SQL gets its definition wrong.
