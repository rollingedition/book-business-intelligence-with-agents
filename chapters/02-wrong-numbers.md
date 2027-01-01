---
chapter_id: wrong-numbers
---

# Where raw text-to-SQL gets the number wrong

By the end of this chapter, you can name the five ways schema-only text-to-SQL returns a plausible wrong number on a real warehouse, show each one on the shop's warehouse, count them across a set of golden questions, and tell which a better prompt can fix and which need definitions the schema doesn't hold.

[Chapter 1](#check-the-first-number) asked a model for net revenue by region in March 2026, given only the warehouse's schema, and got a total {{out:run-the-model-sql:overstated by}} too high, because the query counted cancelled orders. This chapter asks {{out:legacy-table-answer:golden questions added in chapter 2, gq-006 to gq-016}} more questions of the shop, which sells outdoor and camping gear across EMEA, AMER and APAC, each written to touch one of the warehouse's traps, and runs the model's SQL on each. The warehouse is a DuckDB database the book generates from a fixed seed, with a `raw` schema as loaded and an `analytics` schema of marts.

The worry is common. In dbt Labs' 2026 survey of analytics engineering, 71% of respondents named "incorrect or hallucinated outputs reaching stakeholders" as a top concern ([dbt Labs, April 14, 2026](https://www.getdbt.com/blog/new-dbt-labs-report-finds-ai-driven-acceleration-is-outpacing-trust-and-governance)). The survey had 363 respondents, collected in late 2025 and early 2026, and it is a vendor's survey of people who chose to answer, so it measures worry, not how often wrong numbers ship. It doesn't say where the wrong numbers come from. The sections below show five places on the shop's warehouse, one at a time, and the last of them counts how often each appears.

Every example replays the recording called `schema-only-sql`: the replies a pinned open model, Qwen3-4B-Instruct-2507, gave when it was shown the schema of every table and one question, and asked for one DuckDB query. [Chapter 1](#ask-for-sql) explains how the recording was made and why each reply is looked up by the hash of the exact messages. Each example then runs the model's query on the warehouse and checks what it returns against the golden result. A golden result is the trusted answer to a test question, the one a system's answer is compared with. For a question to a database, it's the rows that a checked query returns. Here that query is SQL written against the finance team's definitions and checked by running it, and it's kept with the question in `examples/data/golden/questions.toml`.

## Joins that fan out and inflate a sum {#joins-that-fan-out}

Fan-out is the repetition of a table's rows when a join matches each of them to several rows of another table. A sum over the first table then comes out too high: joining orders to their items counts each order's total several times. A count goes wrong the same way. The shop keeps an order as one row in the orders mart and its items as rows in the order lines, so after the join each order's amount appears once per line. The query runs, the number has the right units, and nothing in the result marks it. An analyst who knows the grain of each table aggregates the lines per order before joining, or filters with `IN` instead of a join. A model that sees only column names has to infer the grain from them, and the schema doesn't state it.

In the shop's warehouse, `analytics.fct_orders` holds one row per order with its `net_revenue_eur`, and `analytics.fct_order_lines` holds one row per line with its `product_id`. The question is one a category manager asks: "How much net revenue came from orders that included a tent in 2025?" It is golden question `gq-007`. Its golden SQL counts each order's whole net revenue once, if any of its lines is a product in the `Tents` category. Count the rows the model's join produces, against the golden query: the sum looks plausible but isn't.

[Example: tent-orders-fan-out](../examples/tent-orders-fan-out.py)

The fan-out inflated the answer by {{out:tent-orders-fan-out:inflated by}}. The model joined orders to lines and products and summed `f.net_revenue_eur` over every joined row, and the join matched {{out:tent-orders-fan-out:rows the join matched}} rows for {{out:tent-orders-fan-out:orders behind them}} orders, so every order with more than one tent line was counted more than once. Counting each order once, with the same joins and filters, gives {{out:tent-orders-fan-out:each order counted once}} euros, less than the model's answer.

The name match is the query's largest error: it matches products whose name contains `tent`, which misses the shelters in the same category. Counting the whole `Tents` category, once per order, gives {{out:tent-orders-fan-out:tents and shelters, counted once}}, and leaving out cancelled orders and counting local business days brings it to the golden {{out:tent-orders-fan-out:golden}}. Two errors pulled in opposite directions: the fan-out added a little and the name match took away far more. A reviewer comparing the figure with last year's might see nothing odd.

How large a fan-out is depends on the data, not on the query. Few of the shop's orders have two tent lines, so the inflation here is small. Where a join repeats most rows several times, the same query shape multiplies a sum. Join every order of 2025 to all its lines, with no product filter, and the sum of net revenue comes to {{out:tent-orders-fan-out:all 2025 orders joined to their lines, sum over true sum}} times the true figure. Each order's revenue counts once for each of its lines, and the shop's orders have {{out:tent-orders-fan-out:lines per order}} lines on average; the ratio is that count weighted by revenue, so it can exceed the plain average. The size you measure on one question tells you nothing about the next.

Most 2025 orders have two or more lines, so the join counts most orders more than once. {{fig:lines-per-order}} counts the 2025 orders at each number of lines, from 1 to {{out:figure-lines-per-order:most lines in an order}}. Only {{out:figure-lines-per-order:share of orders with one line}} of the {{out:figure-lines-per-order:orders drawn}} orders have a single line, and every other order enters the sum at least twice.

![Most 2025 orders have two or more lines, so a sum over the order join counts most orders more than once](../examples/figures/lines-per-order.svg "How many 2025 orders have each number of lines")

[Example: figure-lines-per-order](../examples/figure-lines-per-order.py)

**Working rule:** When a query joins tables of different grains, check the grain of every column it sums. Aggregate the finer table to the coarser grain before joining, or filter with `IN` or `EXISTS`, and compare the row count after the join with the count of distinct keys. Expect a model given only the schema to miss this, because the schema names columns, not grains.

## Definitions the schema doesn't hold {#definitions-not-in-schema}

A [fan-out](#joins-that-fan-out) is a mechanical error: anyone who knows the tables' grains can spot it in the SQL. A definition is different. A business definition is the agreed meaning of a business term, such as revenue or active customer: which records count, and how. It's set by the people responsible for the number, and a database's schema alone doesn't show it. It lives in a finance policy, a dashboard's SQL or someone's memory. The schema can hold several columns that each fit the word, and it never says which one the business means. A query that picks the wrong one is correct SQL for a different question.

The shop's finance team defines revenue as net revenue: in euros, after discounts, before tax, from real orders that weren't cancelled, on the order's local business day. The orders mart has both `gross_revenue_eur` and `net_revenue_eur`. EMEA's prices include VAT and the other regions add sales tax on top, so the gap between the two columns differs by region. The question is golden question `gq-008`: "What was our total revenue in 2025?" It doesn't say net, because people who work at the shop don't. Which choice costs most? The example changes one at a time, from gross to golden.

[Example: gross-or-net-revenue](../examples/gross-or-net-revenue.py)

The gross figure overstates the golden answer by {{out:gross-or-net-revenue:overstated by}}. The model chose `gross_revenue_eur`, a reasonable reading of "total revenue" for someone who has never met the finance team, and answered {{out:gross-or-net-revenue:model's answer (gross)}} euros, against the golden {{out:gross-or-net-revenue:golden (local business days)}}.

Most of that gap is tax. Switching to net revenue on the same rows gives {{out:gross-or-net-revenue:net instead of gross}}, a step of almost exactly the {{out:gross-or-net-revenue:tax in the gross figure}} euros of tax, with cents of rounding between them. Leaving out cancelled orders, which brings the total to {{out:gross-or-net-revenue:without cancelled orders}} euros, takes out nearly all the rest, and counting local business days instead of UTC dates closes the last, small gap.

The same choice went wrong elsewhere in the recording. For `gq-009`, average order value by region in March 2026, the model averaged `gross_revenue_eur` over every order, cancelled ones included, where the shop's definition divides net revenue by orders that weren't cancelled. On `gq-012`, total revenue for each sales region, the model chose gross again. Neither choice is careless. Each is a common meaning of the word outside the shop.

Neither error taxonomy we checked has a class for this. The first is a detailed one. NL2SQL-BUGs is a benchmark for finding and classifying semantic errors in SQL written from plain-language questions, where a query runs but doesn't answer what was asked. Liu and colleagues built it from 2,018 expert-annotated examples, and sort the errors into 9 categories and 31 subcategories. Of those examples, 999 are wrong ([Liu et al., KDD 2025](https://arxiv.org/abs/2503.11984)). The benchmark's taxonomy would file the query under *Attribute Mismatch*, a wrong column, which names the symptom and not the cause: none of its classes is "the business defines this differently from the schema". The closest we found is in an audit of benchmark annotations, which names mismatches between a question and the domain knowledge it needs ([Jin et al., CIDR 2026](https://vldb.org/cidrdb/papers/2026/p5-jin.pdf)). That gap is our reading of both papers, not a measured result, and other taxonomies may have the class.

**Working rule:** Treat every business word in a question as a definition to look up, not a column to match. Write down who owns each definition, and give the agent the definition itself, as a governed metric or at least a glossary entry, never only the columns it could be computed from. When a word has no written definition, have the agent ask or decline instead of choosing.

## Time zones and the fiscal calendar {#time-and-calendars}

Time looks like the least ambiguous part of a question, and on the shop's warehouse it is where the model went wrong as often as anywhere. A date in a question has a calendar and a time zone, and a warehouse usually stores timestamps in UTC while the business counts days in local time and years in its own fiscal calendar. A [definition](#definitions-not-in-schema) such as "fiscal year" is at least a phrase the model can see in the question. The time zone is invisible: the question says "May", and the query has to know whose May.

In this book, a local business day is the calendar date of an event, weekends included, in the time zone the business uses for the place it happened, rather than in UTC. Daily totals use it so that an order placed late in the evening counts on that day, not the next. The shop has one time zone per region and counts each order on its region's day, stored as `order_date_local` in the orders mart, beside the UTC timestamp `placed_at`. Its [fiscal year](#meet-the-shop) starts on February 1 and is named for the year it ends in, so fiscal 2026 runs from February 1, 2025 to January 31, 2026, and `analytics.dim_date` holds the fiscal columns. Golden question `gq-004` asks how many customers placed their first order in fiscal year 2026. Golden question `gq-013` asks how many orders each sales region received in May 2026. One tests the fiscal year, the other the local business day.

[Example: fiscal-year-and-local-day](../examples/fiscal-year-and-local-day.py)

The model's `gq-004` query is tidy and runs, and it answers the wrong year. It counts customers whose first order fell in calendar 2026: {{out:fiscal-year-and-local-day:gq-004 model}}, where the golden answer is {{out:fiscal-year-and-local-day:gq-004 golden}}. Because the shop's data ends on {{out:load-the-warehouse:last order day}}, it counted half a calendar year, not a whole fiscal one, so the error is large here. For a period where the two years overlap more, the same mistake would be small and harder to see.

May is off by one order in two regions, because the filter uses `placed_at`, the UTC timestamp. For AMER it says {{out:fiscal-year-and-local-day:gq-013 AMER model}} orders against a golden {{out:fiscal-year-and-local-day:gq-013 AMER golden}}, and for APAC {{out:fiscal-year-and-local-day:gq-013 APAC model}} against {{out:fiscal-year-and-local-day:gq-013 APAC golden}}; EMEA matches the golden answer.

Across all regions, {{out:fiscal-year-and-local-day:orders across May's edges}} orders of 2026 fall in May by one clock and not the other, and they partly cancel. In AMER, {{out:fiscal-year-and-local-day:gq-013 AMER in May by local day only}} orders count in May only by the local day and {{out:fiscal-year-and-local-day:gq-013 AMER in May by UTC only}} only by UTC, so the model ends one order short. In APAC, {{out:fiscal-year-and-local-day:gq-013 APAC in May by UTC only}} order counts in May only by UTC, so the model ends one over.

Errors this small are the dangerous kind. They survive a sanity check, and they make two reports of the same month disagree by a few orders, which costs a team an afternoon to explain.

The recording has the other half of the problem too. For two questions about fiscal periods, `gq-001` and `gq-010`, the model filtered `fct_orders` on `fiscal_year` and `fiscal_quarter`, which exist only in `dim_date`, and the queries failed to run. Those failures are cheap, because someone sees them. The calendar-year query for `gq-004` is the expensive one.

**Working rule:** Give the agent your calendar, not only your columns: which timestamp is UTC, which date is the business day, and when the fiscal year starts and how it is named. Test every period question at a boundary, such as the first day of a month or the first month of a fiscal year, where UTC and local days or calendar and fiscal years disagree. Prefer a date dimension the agent joins over date arithmetic it writes.

## The table with the tempting name {#the-tempting-table}

A [definition](#definitions-not-in-schema) can go wrong inside the right table; a whole table can be the wrong one. A legacy table is an old database table that nobody should query any more but that hasn't been removed, often because older reports still read it. Its names can look right while its numbers follow out-of-date definitions. Most warehouses keep some that nobody can drop: an older mart that old dashboards read, a copy from a migration, a table built for one analysis. Such a table often has the friendliest column names in the warehouse, because it was built for people. A model choosing tables by name may prefer it, which makes it the tempting table.

The error has been counted on larger databases too. Spider 2.0 is a [public benchmark](#benchmarks-are-not-your-test) that tests how well AI systems write SQL for the kind of work companies do. Lei and colleagues drew its tasks from enterprise databases, many with hundreds of columns or more, and one task can take several queries. Its authors found that choosing the wrong table accounted for 10.1% of the errors in a sample of 300 failed tasks from two agent frameworks ([Lei et al., ICLR 2025](https://arxiv.org/abs/2411.07763)).

The shop's warehouse has one: `analytics.orders_legacy`, which has columns called `revenue` and `sales_region`. Its revenue is gross, tax included, and it keeps test and cancelled orders. Golden question `gq-012`, "What was total revenue for each sales region in 2025?", uses both of its column names, and was written to tempt the model toward it, as was `gq-013`, which asks for orders by sales region. Two checks follow: what the legacy table answers, and whether the model's queries ever read it.

[Example: legacy-table-answer](../examples/legacy-table-answer.py)

Anyone who sums the legacy table's `revenue` column by `sales_region` for 2025 gets a total {{out:legacy-table-answer:legacy total over golden}} over the golden one, under a column name that says it is revenue. For EMEA the table gives {{out:legacy-table-answer:EMEA orders_legacy}} euros, where the golden net revenue is {{out:legacy-table-answer:EMEA golden}}. Across all regions, its 2025 rows include {{out:legacy-table-answer:test orders in the legacy rows}} test orders.

The recorded model never read it. Its queries for golden questions `gq-001` to `gq-016` touched `orders_legacy` in {{out:legacy-table-answer:model queries that read orders_legacy}} cases. On this warehouse, `fct_orders` has a `region` column and both revenue columns, and the model preferred it every time. That is a result about this model, this schema and these questions, not a guarantee. The risk grows with the warehouse: Spider 2.0-lite's databases average over 755 columns, against about 54 in BIRD, an academic benchmark ([Lei et al., ICLR 2025](https://arxiv.org/abs/2411.07763)). Among hundreds of tables, we expect a legacy table's friendly names to match a question's words more often. We expect the risk to grow too when an agent is given retrieved examples or descriptions, because a search over names can rank the legacy table high.

We keep `orders_legacy` in the warehouse throughout the book for that reason. A table you can't drop is a table an agent can find, and the defence belongs below the model: a list of the tables it may read.

**Working rule:** List the tables an agent may read, and leave legacy and staging tables off the list even when they have the friendliest names. Check every model-written query's tables against the list before it runs. When an agent never chooses a tempting table in your tests, keep the check anyway: a new question, a larger schema or a retrieved example can change that.

## Filters nobody wrote down {#unwritten-filters}

In this book, an unwritten filter is a rule about which records count, such as leaving out cancelled orders, that the people who own a number follow but never wrote down. A query that leaves it out still runs, but its number is wrong. Such rules are so familiar that nobody thinks to state them: cancelled orders don't count as revenue, test accounts aren't customers, a refund belongs to the month of its order. They live in the mart's SQL, in the finance team's reports and in people's heads. A query without them returns every row, which looks like the most complete answer, not a wrong one. [Chapter 1](#check-the-first-number) showed it once, on net revenue by region.

The people who write text-to-SQL benchmarks miss these filters too. In the BIRD benchmark's `california_schools` database, the gold SQL leaves out the condition on the `rtype` column, which is what separates schools from districts, because the annotators had labelled that column "unuseful" ([Jin et al., CIDR 2026](https://vldb.org/cidrdb/papers/2026/p5-jin.pdf)). A rule nobody wrote down goes missing from the answer key as well as from the model's query.

The shop's marts apply one such rule for you: they remove test orders. They can't remove cancelled orders, because some questions are about cancellations, so `fct_orders` keeps them with their `status`, and the order lines keep them too. The question is golden question `gq-015`, "How many units of each product category did we sell in 2025?", which needs the status from one table to filter rows in another. The model's query never drops cancelled orders, and the example shows the cost.

[Example: cancelled-lines-counted](../examples/cancelled-lines-counted.py)

Leaving the status out is almost the whole error. The model summed `quantity` from `fct_order_lines` for 2025 orders with no status condition, so it counts units from cancelled orders in its date range. Across all categories it says {{out:cancelled-lines-counted:all categories model}} units against the golden {{out:cancelled-lines-counted:all categories golden}}, {{out:cancelled-lines-counted:overstated by}} too many. The difference is almost all cancelled orders; the remaining {{out:cancelled-lines-counted:net units on orders across the year's edges}} units are the net of orders whose UTC and local days fall in different years.

For `Cooking` the model says {{out:cancelled-lines-counted:Cooking model}} units, where the golden answer is {{out:cancelled-lines-counted:Cooking golden}}.

The test orders show the other side. The raw order lines hold {{out:cancelled-lines-counted:units on test orders, which the marts already leave out}} units on test orders in 2025, and the model's answer didn't include them, because it read the mart and the mart had applied that rule. A filter the mart applies is one the model can't forget. In every query it wrote for this chapter, the model read the marts, never the raw tables, so the test orders never reached an answer.

The query also didn't ask whether a sold unit was later returned. The shop's definition of units sold doesn't subtract returns, so the golden answer doesn't either. That is one more rule that has to be written down where the agent can read it, or the next person will reasonably answer it the other way.

**Working rule:** Move every rule about which rows count into the marts where you can, so no query can forget it. Where a mart has to keep the rows, as with cancelled orders, write the rule into the definition the agent uses, and add a golden question that fails when the rule is left out. Read the gold for the same rules, because the person who wrote it can miss them as readily as the model can.

## Count the failures by kind {#count-failures-by-kind}

Each section so far showed one failure on one question. To decide what to fix first, you need to know how often each kind occurs across your questions, and which failures are visible errors and which are plausible wrong numbers. The set is small, so the counts describe this run, not a rate you can quote.

This run takes the model's schema-only SQL for each golden question from `gq-001` to `gq-016` with an answer, {{out:classify-schema-only-errors:questions graded}} of them, so its failures can be counted. It leaves out `gq-005`, a forecast that should be declined, which is chapter 8's subject. It grades each result against the golden result as correct, wrong or error, and labels each query with its failure kinds. The labels come from `lib/failure_kinds.py`, which parses the model's query and its golden SQL with sqlglot and compares them. For instance, a query that uses `placed_at` where the golden SQL uses the local business day gets the label `time`. The rules are ours, written for this warehouse's traps; the module's docstring lists each one.

[Example: classify-schema-only-errors](../examples/classify-schema-only-errors.py)

Most failures ran and returned a number, the harder kind to catch: {{out:classify-schema-only-errors:wrong}} wrong answers, against {{out:classify-schema-only-errors:error}} queries that failed to run. Of the errors, {{out:classify-schema-only-errors:errors with a missing column}} used a column missing from the table they read, such as `fiscal_year` in `fct_orders`, and {{out:classify-schema-only-errors:errors with a type mismatch}} matched a timestamp against a text pattern with `LIKE`.

The wrong answers are the expensive ones. {{out:classify-schema-only-errors:wrong answers with time}} of them carry a time error and {{out:classify-schema-only-errors:wrong answers with unwritten filter}} an unwritten filter. Most wrong answers carried two or three kinds at once, which is why the [fan-out](#joins-that-fan-out) and [definition](#definitions-not-in-schema) sections changed one choice at a time to separate them.

Definitions show up in {{out:classify-schema-only-errors:wrong answers with definition}} wrong answers, fan-out in {{out:classify-schema-only-errors:wrong answers with fan-out}}, and the tempting table in {{out:classify-schema-only-errors:wrong answers with tempting table}}, as [its section](#the-tempting-table) found.

A correct grade doesn't mean a correct query. The correct answers, `gq-014` and `gq-016`, both carry the `time` label: their queries count UTC dates, and the counts matched for different reasons. For `gq-014`, orders crossed May's edges in both directions, {{out:fiscal-year-and-local-day:all regions in May by UTC only}} in by UTC only and {{out:fiscal-year-and-local-day:all regions in May by local day only}} in by local day only, as the [time section](#time-and-calendars) showed. For `gq-016`, a count of distinct customers, {{out:classify-schema-only-errors:gq-016 customers with an order across 2025's edges}} customers had an order at the year's edges, and {{out:classify-schema-only-errors:gq-016 of them, with other 2025 orders by both clocks}} of them had other orders in 2025 by both clocks, so the count couldn't move. The tent name match in `gq-007` has no label, because no rule looks for it.

Each of the book's five kinds has a close neighbour in published taxonomies, under a different name. The mapping is our judgement:

| Kind in this book | Nearest published class |
| --- | --- |
| fan-out | Join Condition Mismatch; Aggregate Functions [1] |
| definition | none; closest is a domain-knowledge mismatch (E3) [2] |
| time | Date/Time Functions [1] |
| tempting table | Table Mismatch [1] |
| unwritten filter | Implicit Condition Missing; Explicit Condition Missing [1] |

Source [1] is NL2SQL-BUGs ([Liu et al., KDD 2025](https://arxiv.org/abs/2503.11984)), and [2] the CIDR 2026 audit of benchmark annotations ([Jin et al.](https://vldb.org/cidrdb/papers/2026/p5-jin.pdf)). Their classes are finer than ours, and ours are coarser on purpose: each of the five points to one fix in the warehouse or in what the agent is given.

That mapping also answers which failures a better prompt can fix. A prompt can carry general practice, such as aggregating lines before joining them to orders, and it can carry facts about one warehouse, such as which date column is the business day. It can't carry the shop's definitions for every word people use, and a prompt that tries becomes a second, unreviewed copy of them. We expect a prompt to reduce fan-out and some time errors, and only definitions the agent can read and the warehouse enforces to remove the other three kinds. That is a judgement this chapter's run supports, not one it measures. Benchmarks show a similar gap at a larger scale. On Spider 2.0, an agent framework built on o1-preview solved 21.3% of the enterprise tasks, while methods based on GPT-4 had reached 91.2% on Spider 1.0 and 73.0% on BIRD ([Lei et al., ICLR 2025](https://arxiv.org/abs/2411.07763)). The three numbers come from different systems and task formats, so they illustrate the gap rather than measure it.

**Working rule:** Count failures by kind on your own golden questions before you choose a fix, and keep errors that fail loudly apart from wrong numbers that don't. Label kinds by comparing each query with its golden SQL, with rules you can read, and read the wrong answers no rule labels. Fix the most common kind of wrong number first, and expect it to be a definition, a calendar or a filter more often than a syntax mistake.

## What goes wrong in production {#wrong-numbers-in-production}

The failures in this chapter came from questions written to find them. In production the questions are written by people who don't know where the traps are.

**Two errors cancel and the number looks right.** The tent question's [fan-out and name match](#joins-that-fan-out) pulled in opposite directions, and the [UTC counts](#count-failures-by-kind) for two questions matched because errors cancelled or couldn't show. A spot check against a known figure passes these. You notice only by comparing every result with a golden result under one rule, and by reading the SQL of answers that pass, not only of those that fail.

**A definition changes and the old one keeps answering.** When the finance team changes what counts as revenue, every query that computed it from columns keeps the old meaning. The golden questions for revenue start failing if their golden SQL was updated, and keep passing if it wasn't. Keep golden SQL beside the definitions it depends on, and review a change to either together with the other.

**The legacy table turns up later.** In this chapter's run, the model never chose `orders_legacy`. A larger schema, retrieved examples or a question in the legacy table's vocabulary can change that without any change to your code. Check each query's tables against a list of allowed tables, and log which tables answered each question, so a shift shows up in a count.

**Small time errors make reports disagree.** A count that differs by one order from the finance report starts a reconciliation, and the cause is a UTC date where the business uses local days. You notice when two reports of the same period disagree, which is late. Add golden questions at period boundaries, where the two clocks differ, and keep them in the set.

**A filter is applied in one place and not another.** Test orders are removed in the marts, so any query over the raw tables brings them back. An agent with access to `raw` can read it, for a column the marts don't have. Keep the raw schema out of the agent's reach, or give it the filters as part of every table's description.

**The failure labeller misses new kinds.** `lib/failure_kinds.py` finds the five kinds this chapter knows about, and nothing else, as the tent name match showed. A dashboard of failure counts by kind looks complete while a new kind grows unlabelled. Read a sample of wrong answers by hand on a schedule, and add a rule when a new kind shows up twice.

**Working rule:** Before an agent's numbers reach anyone, grade every answer against golden results, keep golden questions at period boundaries and for every definition, list the tables the agent may read, and read a sample of wrong answers by hand. Count wrong numbers by kind, and treat a rising count in any kind as an alarm.

## Decisions this chapter made {#wrong-numbers-decisions}

- **Five kinds of plausible wrong number.** In this book, a failure kind is one of five ways an analytics query can return a believable but wrong number, such as double counting in a join or using the wrong time zone. The five are fan-out, a definition the schema doesn't hold, time zones and the fiscal calendar, a tempting table, and an unwritten filter. Each points to a fix in the warehouse or in what the agent is given.
- **Each failure is run, not described.** Every failure the model made is run on its real query, and where two errors combine, the example changes one choice at a time to measure each.
- **{{out:legacy-table-answer:golden questions added in chapter 2, gq-006 to gq-016}} golden questions joined the set,** `gq-006` to `gq-016`, each written to touch one of the warehouse's traps, with golden SQL that follows the finance team's definitions.
- **Failure kinds are labelled by rules you can read,** in `lib/failure_kinds.py`, by comparing each query with its golden SQL, and wrong answers no rule labels are read by hand.
- **Errors and wrong numbers are counted apart.** A query that fails to run is a cheap failure; one that returns a plausible number is the one to fix first.
- **The legacy table stays in the warehouse,** though the model never chose it here, because a table you can't drop is one an agent can find.
- **Definitions, not prompts, are the fix for most kinds.** A prompt can carry general practice; the business's definitions belong where the agent reads them and the warehouse enforces them.
