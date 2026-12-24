# Google Cloud Database Migrations: Heterogeneous

Answers for the module quizzes of this course, and a tutorial for its lab.

## Read first

1. The quiz keys work. The answers below scored 100% on the first attempt in every quiz (Dec 24, 2026).
2. Judge each question by the color of its feedback box, not by the words in it. Blue means it was counted as correct. Red means it was counted as wrong.
3. Questions 3 and 7 of the Module 1 Quiz say "Select two". Pick both listed options.
4. Google may change a quiz. If a result is different, use the method under "If your result is different".

## Module 1 Quiz

Scored 100% on Dec 24, 2026.

1. First option: "PL/SQL Packages that group related procedures and variables into a single namespace."
   PostgreSQL has no package object. Packages are usually rebuilt as schemas with separate functions.
2. Second option: "PostgreSQL does not natively execute Microsoft .NET CLR assemblies, requiring the logic to be completely rewritten."
   CLR code runs inside SQL Server only. It must be rewritten in the database or moved to the application.
3. Select two. First option: "SQL Server's default case-insensitive collation for string comparisons." Third option: "SQL Server's lack of support for multi-version concurrency control (MVCC)."
   PostgreSQL compares strings case-sensitively by default and always uses MVCC. SQL Server uses locking by default.
4. Second option: "To eliminate punitive licensing costs and vendor lock-in associated with commercial database engines."
   The business reason for the move is cost and freedom from one vendor.
5. Third option: "The overall Code Conversion Rate percentage."
   It shows how much code converts automatically, so the rest is the work to fund.
6. First option: "Automatic"
   Objects that convert with no errors need no manual work.
7. Select two. First option: "Highly complex, nested T-SQL stored procedures with undocumented proprietary logic." Second option: "Legacy compiled C++ binaries executing directly within the database engine."
   Both need a person to understand and rewrite them. Simple columns, keys and views convert automatically.
8. Third option: "Triage them into the "AI-assisted" bucket to leverage Gemini for accelerated refactoring."
   Code that converts with warnings is the middle bucket, between automatic and manual.
9. Second option: "PostgreSQL does not support database-level event triggers for user logon, meaning the auditing architecture must be redesigned."
   The logon auditing must be rebuilt another way, for example with connection logging or an audit extension.
10. Second option: "While automation handles the vast majority of the schema, the team must allocate dedicated engineering sprints to manually remediate the critical 2%."
    The last 2% is the core business logic, so it needs planned engineering time.

### If your result is different

1. Take a screenshot of the result page. Copy and paste loses the colors.
2. Keep every answer that has a blue box.
3. On each question with a red box, change to an option you have not tried yet.
4. Each question has four or five options, so the answer is found by elimination within a few attempts.

## Module 2 Quiz

Scored 100% on Dec 24, 2026.

1. Second option: "Whether the AI-generated logic efficiently leverages PostgreSQL's specific execution engine, rather than just being syntactically correct."
   Code that compiles is not the same as code that runs well on PostgreSQL.
2. Third option: "Literal translations of cursor loops can introduce severe performance bottlenecks; set-based operations are often more optimized for PL/pgSQL."
   A row-by-row loop is slow. One set-based statement usually does the same work faster.
3. First option: "Reject the literal translation and refactor the logic using Common Table Expressions (CTEs) to optimize for PostgreSQL."
   Heavy use of temporary tables is an Oracle habit. CTEs are the PostgreSQL way.
4. Second option: "It provides a syntactically correct baseline, allowing engineers to focus on optimizing the PL/pgSQL logic rather than writing from scratch."
   The AI gives a starting point. Engineers still review and tune it.
5. Third option: "PostgreSQL handles trigger execution differently than SQL Server; a literal translation might result in infinite loops or performance degradation."
   SQL Server triggers fire once per statement. PostgreSQL triggers often fire once per row.
6. Third option: "Refactor the embedded SQL within the application codebase to use standard ANSI LEFT OUTER JOIN syntax."
   PostgreSQL does not accept the Oracle (+) join operator.
7. First option: "They must replace the legacy driver with a standard PostgreSQL JDBC/ODBC driver and rewrite the application connection strings."
   A SQL Server driver cannot talk to PostgreSQL.
8. Second option: "Update the application's Object-Relational Mapper (ORM) to explicitly cast variables to strict PostgreSQL data types."
   PostgreSQL is strict about types and does not convert them silently as Oracle does.
9. Fourth option: "Implement a modern, PostgreSQL-compatible connection pooler like PgBouncer within the application architecture."
   Each PostgreSQL connection is costly, so a pooler is needed.
10. First option: "Refactor the dynamic SQL generation logic in the application to reference the newly standardized public schema in PostgreSQL."
    The dbo schema is a SQL Server name. The application must use the new schema name.

## Module 3 Quiz

Scored 100% on Dec 24, 2026.

1. Second option: "Implement a DMS mapping rule to explicitly cast the legacy VARCHAR values to the target ENUM type."
   The type change is done by a mapping rule while the data moves.
2. Fourth option: "Architect a systemic DMS mapping rule to forcefully convert all schema, table, and column names to lowercase during the migration."
   PostgreSQL names are lowercase by default, so one rule converts them all.
3. First option: "Define a type casting rule within the DMS transformation pipeline to map numeric 0/1 to false/true."
   A casting rule turns the numbers into real BOOLEAN values.
4. Second option: "It can explicitly define character set translation logic, ensuring special characters are properly encoded to UTF-8 in-flight."
   The rule converts the old character set to UTF-8 as the data moves.
5. Third option: "To safely cast the naive legacy timestamps and explicitly append the required UTC offset during the replication flight."
   TIMESTAMPTZ needs a time zone, so the rule adds the offset.
6. First option: "Define schema-level renaming rules that map all legacy FIN_* namespaces directly into the target financials schema."
   Renaming rules at schema level merge many schemas into one.
7. Third option: "Architect a dropColumn mapping rule to explicitly filter out the deprecated columns mid-flight."
   A dropColumn rule leaves unused columns behind.
8. First option: "Construct a MappingRuleFilter to explicitly include tables matching the active_ prefix."
   A filter chooses which tables a rule applies to.
9. Second option: "Architect a singleEntityRename mapping rule to deterministically map the legacy name to the new target name."
   A singleEntityRename rule renames one object.
10. Third option: "The ruleOrder parameter, which strictly enforces the sequential execution of transformation logic."
    Rules run in the order set by ruleOrder, so they do not conflict.

## Module 4 Quiz

Scored 100% on Dec 24, 2026.

1. Second option: "Replication delay (lag)."
   It measures the time between a commit on the source and the insert on the target.
2. Third option: "It is transformation-induced latency; the computational overhead of the complex mapping rule is bottlenecking the pipeline mid-flight."
   The delay began with the new rule, so the rule is the cause.
3. First option: "Analyzing 'bytes processed' alongside 'replication delay'."
   If bytes keep moving, the job is working on a large table. If bytes stop, the job is stalled.
4. Third option: "Analyze the resource utilization (CPU and IOPS) metrics on the source database server itself."
   A bottleneck at extraction shows as load on the source server.
5. First option: "Heterogeneous migrations require in-flight data type casting and structural transformations, introducing expected computational latency."
   Converting data between engines takes processing time. A same-engine migration copies it as it is.
6. Third option: "Categorize it as a "false positive" caused by expected dialect differences, and define a custom DVT mapping configuration to treat the values as equivalent."
   0 and 1 in Oracle mean the same as false and true in PostgreSQL.
7. First option: "Distinguish this as an expected dialect difference due to floating-point precision tolerances across engines, and apply a numerical tolerance threshold in DVT."
   A difference at the 14th decimal place comes from how each engine stores floating-point numbers.
8. Third option: "As genuine data corruption or a pipeline failure, requiring immediate investigation into the CDC stream or mapping rule filters."
   Missing rows are real data loss, not a dialect difference.
9. Second option: "Classify it as an expected dialect difference caused by stricter VARCHAR handling on the target engine, and configure DVT to trim strings before comparison."
   Only trailing spaces differ, so trim both sides before comparing.
10. Third option: "Because heterogeneous migrations guarantee in-flight data transformations and type casting, creating a high volume of expected dialect differences that must be systematically distinguished from true corruption."
    Many expected differences appear, so a method is needed to find the real errors among them.

## Module 5 Quiz

Scored 100% on Dec 24, 2026.

1. Second option: "Because native replication tools cannot stream data backward from the open-source target into the proprietary legacy source format, stranding new transactions."
   Replication runs one way. Data written to the new database cannot flow back to the old one by itself.
2. Third option: "Application-level dual-writing"
   The application writes every change to both databases at the same time.
3. First option: "A custom reverse-ETL pipeline for data reconciliation."
   It carries new data from the target back to the old system.
4. Third option: "All transactions written to AlloyDB during the two-hour window are stranded and permanently lost upon rollback."
   With no way back, a rollback loses everything written after cutover.
5. Third option: "Stop application then sync (ensure replication lag is zero) then promote target."
   Stop the writes, wait until the target has every change, then promote.
6. Second option: "Query insights"
   It shows query plans and load in charts.
7. Third option: "Evaluate the automated, AI-driven recommendations provided by the AlloyDB index advisor based on their actual production workload."
   The index advisor studies the real workload and suggests indexes.
8. First option: "Rigorous performance baselines (e.g., query latency, CPU utilization) on the legacy source system."
   Without numbers from before, there is nothing to compare with after.
9. Third option: "The columnar engine."
   It speeds up analytical queries without manual indexes.
10. Second option: "Because adding an index optimizes the schema at the database layer without requiring risky, time-consuming code changes in the application layer."
    An index is a small change in the database. Rewriting application code is slower and riskier.

## Lab

GSP1341, Migrate from Cloud SQL for SQL Server to AlloyDB for PostgreSQL using Database Migration Service.

- [GSP1341.md](GSP1341.md): scripted version, Cloud Shell blocks in place of the wizard (ran 100/100 on Dec 24, 2026).
- [GSP1341-console.md](GSP1341-console.md): all-Console version (ran 100/100 on Nov 21, 2026).
