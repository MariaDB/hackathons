# Constructor University, autumn 2026: 47 MariaDB tutorials

From September to December 2026 the MariaDB Foundation ran a tutorial assignment inside two existing courses at
Constructor University in Bremen, Germany: a bachelor course and a master's capstone. Each team picked one of twenty
MariaDB feature areas and wrote a tutorial that someone else could follow. 47 repositories were handed in by 43 teams,
covering 14 of the areas.

The assignment itself — the twenty area briefs and the evaluation prompt — is at
[mariadb.org/bachelor_hackathon_2026-09](https://mariadb.org/bachelor_hackathon_2026-09/), ready to hand out in
another course. The write-up of what came out of it is at [From Students to
Contributors](https://mariadb.org/students-learned-mariadb-and-contributed-back/).

These are the students' own repositories, linked as they stood at the final evaluation on 8 December 2026. They belong
to their authors, who may change or remove them. **B** marks a project from the bachelor course and **M** one from the
master's capstone; a star ★ marks the ones we thought were outstanding. Where one repository covers two areas it is
listed under both; [submissions.csv](submissions.csv) has one row per repository.

## Where to start: editor's highlights

Forty-seven repositories is a lot, so here are the ten we kept open in a tab.

- [FRANtastic](https://github.com/rmoraru26/DB_Project_2026) — writing a MariaDB Server plugin
- [ONEByte](https://github.com/corruptedbigmacbook/projectblaze-mariadb) — InnoDB and DuckDB together
- [MMM](https://github.com/muradaxc/DB_Project26) — thirteen SQL features in one application
- [Golden Record](https://github.com/Vedant-Bhagat/capstone-project-1-primary) — vector index tuning
- [team14](https://github.com/SaraGaire/DBMS-Oracle) — Oracle compatibility
- [QVS](https://github.com/rebekacaka/-mariadb-quant-vector-rag) — combining vector search and relational filtering
- [The Software Pioneers](https://github.com/AdnanSN/wikipedia-time-machine) — Wikipedia Time Machine
- [Team IV](https://github.com/ayoublabrinssi/Capstone-MariaDB-time-machine) — system-versioned tables
- [RTO](https://github.com/toghrultech/CU-Databases-Project) — FLASHBACK limitations
- [Forge](https://github.com/Sakayxshi/TTRPGCharacterCreation) — database-centric access control
## Area 1: SQL that saves you work

Thirteen small SQL features that remove work you would otherwise do in application code: `INET4` and `INET6`, a real
`UUID` type, `RETURNING`, `CREATE SEQUENCE`, `INTERSECT` and `EXCEPT`, `CREATE OR REPLACE`, `IS JSON`, invisible
columns, the `ROW` type, instant column changes, progress reporting, global temporary tables, and `UPDATE` and
`DELETE` reading from CTEs. The area asks for at least two of them, used where they belong, alongside the old way of
doing the same job.

### 1.1 Covering all thirteen features

- MMM ([muradaxc/DB_Project26](https://github.com/muradaxc/DB_Project26) B ★) built a link shortener twice, on the new
  features and the old way, measured pair by pair. Read it for what each of the thirteen features actually saves you —
  queries, bytes, seconds.
- Mighty Coders ([tstukalin1/mighty_coders_capstone](https://github.com/tstukalin1/mighty_coders_capstone) M) covered
  the same thirteen on airline routes. Go for the table in their README: what each feature replaces, and which release
  you need — `IS JSON` 12.3.1, CTE-driven `UPDATE` 12.3, global temporary tables none at all.
### 1.2 The same application, built twice

- Data Titans ([aya-hassen/cu-database-fall2026](https://github.com/aya-hassen/cu-database-fall2026) B) compared
  `INET4` against `VARCHAR(15)` and `RETURNING` against a separate `SELECT`. Read it for numbers you can defend: the
  baseline is fair rather than easy to beat, and it says when a feature is not worth using.
- team 15 ([Ayham352/Project](https://github.com/Ayham352/Project) B) used a two-player Snakes and Ladders game. The
  one that tells you where these features do not help: the findings table puts what each feature cost next to what it
  saved.
- team wk ([kwoiso1/mariadb-workbench](https://github.com/kwoiso1/mariadb-workbench) B) wrote the old way out in full:
  464 lines of `CHAR(36)` UUIDs, Python set arithmetic and extra round trips. Read it to see, line by line, what
  moving them into the server deletes.
- Team 1 ([Khana400/mariadb-network-device-registry](https://github.com/Khana400/mariadb-network-device-registry) B)
  built a network device registry and compared it at 10,000 and 100,000 records. Start here if you have never set any
  of this up: six numbered steps that work as written.
### 1.3 A deliberately narrow scope

- Team Omega ([saadkchaou/capstone-1-mariadb](https://github.com/saadkchaou/capstone-1-mariadb) M) took two features,
  `INSERT ... RETURNING` and the native `UUID` type. A model of how to report a database measurement without
  overclaiming: a statement count stays a statement count, not a speed gain.
## Area 2: Custom aggregate functions in SQL

`[CREATE AGGREGATE FUNCTION](https://mariadb.com/docs/server/server-usage/stored-routines/stored-functions/stored-
aggregate-functions)` with `FETCH GROUP NEXT ROW` lets you write an aggregate in SQL. MySQL has no equivalent at the
SQL level: there you write a C UDF or do without. The teams here implemented the aggregates SQL is famous for lacking,
each showing the window function, correlated subquery or application loop it replaces.

### 2.1 Aggregates on real outside data

- Team IV ([ayoublabrinssi/Capstone-Starter-MariaDB-custom-aggregates](https://github.com/ayoublabrinssi/Capstone-
  Starter-MariaDB-custom-aggregates) M ★) wrote four aggregates on real OpenFlights data, each beside the query you
  would write without it. Read it for where stored aggregates go wrong: our own median example breaks three ways,
  every limit with a JIRA number.
- The Software Pioneers ([AdnanSN/The-Software-Pioneers](https://github.com/AdnanSN/The-Software-Pioneers) M ★) wrote
  eleven aggregates, then said which four were not worth writing because a built-in does the job. Read it to decide
  whether you need a custom aggregate at all — and for slopes that land within 0.05 ppm of NOAA’s own published
  figures.
### 2.2 Aggregates, and what the server does underneath

- Golden Record ([Vedant-Bhagat/capstone-project-1](https://github.com/Vedant-Bhagat/capstone-project-1) M)
  implemented a buffered median at roughly 0.02 ms per row and 0.16 ms per group. Read it before buffering rows in an
  aggregate: the server can abandon an invocation before your cleanup runs, so any state you keep leaks.
- Middle Ground ([freakgeronim0/mariadb-custom-aggregates](https://github.com/freakgeronim0/mariadb-custom-aggregates)
  B) is a function library rather than a demo. Take aggregates from here if you want ones you can drop into your own
  schema: checked against window functions, correlated subqueries and MariaDB’s own `MEDIAN`.
## Area 3: Automatic history with system-versioned tables

`[WITH SYSTEM VERSIONING](https://mariadb.com/reference/sql-structure/temporal-tables/system-versioned-tables)` makes
a table keep its own history, queryable with `FOR SYSTEM_TIME`. The area asks for a time machine over real Wikipedia
revisions, and it has a trap built in: system versioning stamps a row when the transaction runs, so a naive import
gives you a perfect history of your own loading script and nothing about the article. How each team handled that is
the interesting part.

### 3.1 Where Wikipedia’s dates live: building the rival designs

- The ACID Society ([zakariaderaoui-polimi/databases_project_cu_2026](https://github.com/zakariaderaoui-
  polimi/databases_project_cu_2026) B ★) built all four designs, measured them against each other, and kept the
  rejected ones in the repository. The four options sit side by side with the reasoning, rather than one presented as
  obvious.
- WikiTime ([nooor360/wikitime-mariadb-2026](https://github.com/nooor360/wikitime-mariadb-2026) B ★) measured the two
  rival import models alongside their own on the same 72 revisions. The widest tour of the feature’s limits, with a
  reproducer for each: overlapping history periods, and a default dump silently losing all history.
- The Software Pioneers ([AdnanSN/wikipedia-time-machine](https://github.com/AdnanSN/wikipedia-time-machine) M ★)
  built all four ways of giving imported history its real dates and showed they agree. The clearest answer to how you
  load existing history and trust the result, checked against MediaWiki’s own query for 622 article-years.
- Lag ([NicksZone/Databases-Project](https://github.com/NicksZone/Databases-Project) B) compared the same four
  approaches on load time, size and query time. The shortest read in this area if you just want the recommendation:
  system_versioning_insert_history, twice as fast as replaying revisions and atomic per article.
- Team Omega ([saadkchaou/capstone-1-mariadb](https://github.com/saadkchaou/capstone-1-mariadb) M) built the three
  date representations rather than discussing them, each verified with PASS/FAIL SQL. Read it for the cost of
  partitioning before you reach for it: their partitioned table allocated 1.6 MB more than the plain versioned one.
### 3.2 What it costs, and where the boundaries are

- Team IV ([ayoublabrinssi/Capstone-MariaDB-time-machine](https://github.com/ayoublabrinssi/Capstone-MariaDB-time-
  machine) M ★) wrote their seven findings up as pages aimed at a newcomer. Read it for what a time-travel query
  actually costs: `AS OF` 2005 reads 1,845 of one article’s 1,878 versions to return one row, where walking the key
  reads one.
- Last Minute ([Sami-Mountassir/Database-Project](https://github.com/Sami-Mountassir/Database-Project) B) queried 7
  revisions at 16 carefully chosen moments. The edge-case checklist for the area: two revisions a microsecond apart,
  the boundary instants themselves, and the same clock text from another time zone.
- wikimachine ([iAbdurahmon/wiki_machine](https://github.com/iAbdurahmon/wiki_machine) B) loaded 84,710 rows, almost
  all of them history, with a loader that backfills Wikipedia’s real timestamps. The lesson most people meet too late:
  partitioning by year does nothing until the timestamps are real.
## Area 4: Vector search and RAG, natively

MariaDB 11.8 LTS shipped a native `[VECTOR](https://mariadb.com/docs/server/reference/sql-structure/vectors/vector-
overview)` type with HNSW indexing inside the transactional database. The area asks for retrieval over real Wikipedia
text, for semantic search and ordinary SQL predicates in the same statement, and for recall and latency against a
ground-truth set the team builds itself.

### 4.1 Measured against outside ground truth

- WikiLens ([ylli-00/WikiLens](https://github.com/ylli-00/WikiLens) B ★) measured recall and latency against the
  FEVEROUS benchmark’s gold evidence rather than their own questions. The best place to start in this area: a single-
  question section at the top shows the feature working in a minute.
- MVF ([vasifism/mvf-databases-cu](https://github.com/vasifism/mvf-databases-cu) B ★) reported Recall@10 of 92.5%
  against a committed ground-truth set, 169 times faster than brute force. Go here to choose your own index
  parameters: a sweep over M and search width, repeated on two processor architectures.
- Citehop ([danialeyz/citehop](https://github.com/danialeyz/citehop) B ★) compares keyword `FULLTEXT`, HNSW and exact
  cosine on one corpus. Read it if you have to report retrieval quality honestly: recall per article rather than per
  chunk, and the tuning rule fixed in writing before any tuning.
- AstroQuery ([nlakew-create/wikipedia-vector-search-rag](https://github.com/nlakew-create/wikipedia-vector-search-
  rag) B ★) indexed 291 astronomy articles pinned by revision and evaluated against a 102-question labelled set. The
  one to read if you want the SQL and nothing else: one file of example queries ranks by cosine distance while
  filtering on category, length, edit date and links.
### 4.2 Tuning the index, and what the shipped defaults cost

- UEZA ([uhuseynov/UEZA-databases-project](https://github.com/uhuseynov/UEZA-databases-project) B ★) embedded 262
  articles and finished with a recommendation: M=16 at a search width of 40, because M=32 buys four more neighbours
  per hundred and costs 4.5 times as long to build. Read it to pick index settings with the trade-off spelled out.
- Golden Record ([Vedant-Bhagat/capstone-project-1-primary](https://github.com/Vedant-Bhagat/capstone-
  project-1-primary) M ★) indexed 18,651 chunks. Their shipped default of M=6 cannot reach 98% recall at any search
  width, while M=16 reaches 99.4% at the default — so do not assume the defaults are tuned for your data. The index
  earns its keep at 18,651 chunks and did not at 2,000.
- MTZ ([melsayed-eg/MariaDB-Vector-Search-And-RAG](https://github.com/melsayed-eg/MariaDB-Vector-Search-And-RAG) B)
  went looking for the ways a vector query quietly stops using the index. Wrap your cosine distance in another
  expression, or ask for Euclidean against a cosine index, and the server ignores the index entirely without a
  warning.
- Mighty Coders ([yosiefgw/mighty_coders](https://github.com/yosiefgw/mighty_coders) M) pushed the index until it
  failed. Read this before you put a real corpus in: at 100,000 vectors recall@10 sat at one or two percent whatever
  the search width, until the index cache was raised from 16 MB to 1 GB.
- M-wik ([ma7920810-cmd/mariadb-vector-rag](https://github.com/ma7920810-cmd/mariadb-vector-rag) B) swept sixteen
  index configurations against exact-neighbour ground truth, with build time and latency for each. Useful as a lookup
  table before you run your own sweep — and it sweeps on a copy of the table, not the live one.
### 4.3 Semantic search and SQL predicates in one statement

- QVS ([rebekacaka/-mariadb-quant-vector-rag](https://github.com/rebekacaka/-mariadb-quant-vector-rag) B ★) chose
  finance text, full of near-synonyms a search engine confuses. The clearest answer to why you want vectors inside
  your database rather than beside it: the filter in the same statement gives recall@5 of 1.000, where the oversample-
  then-filter workaround drops to 0.12.
- mariadb-vector-rag ([kolleshikevin-ux/mariadb-vector-rag](https://github.com/kolleshikevin-ux/mariadb-vector-rag) B)
  built a hybrid search combining vector distance with a relational filter. A short, orderly README if you want the
  shape of the thing without a research project attached, and it checks with `EXPLAIN` that the index is used.
## Area 5: Authentication and access control

TLS on by default, ED25519 and PARSEC elliptic-curve authentication, unix socket authentication, roles, and
`[DENY](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/migrating-to-mariadb/migrating-
to-mariadb-from-sql-server/mariadb-authorization-and-permissions-for-sql-server-users)`, the negative grant MariaDB
13.1 adds and neither MySQL nor PostgreSQL has. The area asks you to build a real access-control model and then attack
it, to show what each control actually prevents. Five teams did, and between them they gave `DENY` its first serious
workout outside the server’s own tests.

### 5.1 The database decides, not the application

- DHE inc. ([Gar1tt/The-best-DB-project](https://github.com/Gar1tt/The-best-DB-project) B ★) built a keycard door
  system where one command gives four different answers to four logins, with no rules in the application. Read it for
  which of your controls is actually doing the work: their attack suite lifts one control at a time and prints both
  outcomes.
- Forge ([Sakayxshi/TTRPGCharacterCreation](https://github.com/Sakayxshi/TTRPGCharacterCreation) B ★) keeps the whole
  model inside the database: ED25519 accounts requiring TLS, `DENY` on eleven tables, twelve definer views filtering
  on `USER()`. The pattern worth copying: the backend holds no privileged account but connects as the person logging
  in.
### 5.2 DENY, given its first serious workout

- JAMA ([julymichy14/CU-DB—Auth-Access-Control-Project](https://github.com/julymichy14/CU-DB---Auth-Access-Control-
  Project) B ★) reproduced twelve findings on 13.1.2. The list to read before relying on `DENY` in production: a
  `DENY` on an inherited role is not enforced until `FLUSH PRIVILEGES`, a pattern `DENY` can silently match nothing,
  and `DENYs` outlive `DROP DATABASE`.
- SB ([Sarperdgn/Database-Project-CO-560](https://github.com/Sarperdgn/Database-Project-CO-560) B) wrote the hands-on
  tutorial, with worked examples labelled as meant to fail. The best place to learn the feature by typing it: `DENY`
  beating a conflicting `GRANT` either way round, read back from `mysql.global_priv` as JSON.
- TTT ([Thandolwethu777/Authentication-and-access-control-
  Project-2026](https://github.com/Thandolwethu777/Authentication-and-access-control-Project-2026) B) built a
  university portal on 13.1. The single clearest illustration of what `DENY` is for: grant a role `SELECT` across a
  whole schema, deny one table, and the screenshot shows error 1142 on that table alone.
## Area 6: Choosing the right storage engine

- Digital Crew ([majdsl/CU-Databases-Project](https://github.com/majdsl/CU-Databases-Project) B ★) compared [InnoDB,
  Aria, MyISAM, MEMORY and RocksDB](https://mariadb.com/docs/server/server-usage/storage-engines/storage-engines-
  storage-engines-overview) on one workload. Read it to answer “which engine should this table use” with a ranking you
  can defend: each engine runs once in each of five positions across five rounds, so the result is not warm-up order.
## Area 7: The optimizer, opened up

- MJS ([MKIUREGIAN/mjs-database_project](https://github.com/MKIUREGIAN/mjs-database_project) B) is a workbench rather
  than a demo: the data is generated with correlations on purpose, so the optimizer faces real choices. Read it to
  diagnose a bad plan instead of guessing — a 171-row estimate against 485,010 rows actually read, and neither a
  histogram nor a cost setting fixes it.
## Area 8: Online schema change, without external tools

- MyLYMB ([hacizadal/MyLYMB_database_project](https://github.com/hacizadal/MyLYMB_database_project) B) ran 126 `[ALTER
  TABLE](https://mariadb.com/docs/server/reference/sql-statements/data-definition/alter/alter-table)` requests across
  all four algorithms and every lock level. The reference for whether a schema change will block your application, and
  by how much: 37 ms of worst write wait against 1,677 ms, and 11,659 statements getting through against 37.
## Area 9: FLASHBACK — undo without a restore

- RTO ([toghrultech/CU-Databases-Project](https://github.com/toghrultech/CU-Databases-Project) B) staged a disaster,
  watched the flashback report success, and did not believe it. Read this before trusting
  `[FLASHBACK](https://mariadb.com/docs/server/server-management/server-monitoring-logs/binary-log/flashback)` with
  anything you care about: 100,000 child rows were still missing, because InnoDB does `ON DELETE CASCADE` inside the
  engine and writes no row events.
- TR ([compiledbybrian/FlashBack-Project](https://github.com/compiledbybrian/FlashBack-Project) B) reproduces the
  mistake everyone has made — an `UPDATE` with the `WHERE` forgotten — on 20,000 orders, and undoes it with `mariadb-
  binlog --flashback`. The walkthrough to follow if you want to practise the recovery once before you need it.
## Area 10: Encryption and key management

- Axion team ([ClaudiaNicolae1/CU-Database-Project](https://github.com/ClaudiaNicolae1/CU-Database-Project) B) hit a
  93% throughput collapse with [encryption](https://mariadb.com/docs/server/security/encryption/data-at-rest-
  encryption/data-at-rest-encryption-tde-fundamentals) on and worked out why. Read it if encryption has made your
  server slow and you are about to blame the cipher: they ruled out the cipher and the redo log, and the cause was the
  key cache timeout.
- ALDZ ([aaryachavan4/Database_Project](https://github.com/aaryachavan4/Database_Project) B) ran HashiCorp Vault end
  to end and proved the encryption by reading the raw files: 0 of 114 sensitive values recoverable, against 77 of 77
  from an unencrypted copy. Read it for the failure case nobody tests: refused a key, the server aborts on an InnoDB
  assertion.
## Area 11: Write a server plugin

- FRANtastic ([rmoraru26/DB_Project_2026](https://github.com/rmoraru26/DB_Project_2026) B ★) built a working [audit
  plugin](https://mariadb.com/docs/server/reference/plugins/plugin-overview), compiled inside the image against the
  exact server headers. Start here if you have ever wanted to write one: they ship a fifty-line skeleton plugin
  alongside the real one, purely so you can read it.
## Area 14: Parallel replication and replication lag

- ReplicaLab ([The-Creator16/mariadb-parallel-replication-lab](https://github.com/The-Creator16/mariadb-parallel-
  replication-lab) B) runs a primary and a replica in Compose and measures lag across 150 runs. Read it before you
  raise the worker count to fix replication lag: it finds the two workloads where that makes things worse, a shared
  counter and MyISAM tables.
## Area 18: Oracle compatibility and incremental migration

- team14 ([SaraGaire/DBMS-Oracle](https://github.com/SaraGaire/DBMS-Oracle) B ★) replayed 142 behavioural cases on
  MariaDB 11.8 and 13.0 and on Oracle Database Free, with every difference marked. They re-run all 142 with
  `[sql_mode=ORACLE](https://mariadb.com/docs/server/editions-and-compatibility/comparisons-with-other-
  databases/sql_modeoracle)` as the only change, isolating the thirteen that quietly return a plausible wrong answer.
- QuerySync ([Vrindapvt16/QuerySync](https://github.com/Vrindapvt16/QuerySync) B) wrote the migration guide rather
  than an application: Oracle construct, what MariaDB does with it, the fix, the evidence. The document to keep open
  in a tab while you migrate, with the warning that a script loading without errors can still be wrong.
## Area 20: An application that proves the two-engine pattern

- X ([WikiPoah/mariadb-two-engine-pattern](https://github.com/WikiPoah/mariadb-two-engine-pattern) B) runs InnoDB and
  DuckDB in one server with a clear ownership split, checkout stays transactional and analytics go on the column
  store. Read it to decide which of your own tables belong on which engine: the split is argued per table, and it
  reports where plain indexed InnoDB still wins.
- ONEByte ([corruptedbigmacbook/projectblaze-mariadb](https://github.com/corruptedbigmacbook/projectblaze-mariadb) B)
  puts streetlight readings on DuckDB next to poles and locations on InnoDB. The clearest demonstration that this is
  one server doing the work: a single `SELECT` joins across the engine boundary, while a simulator writes to both
  engines in one transaction.
