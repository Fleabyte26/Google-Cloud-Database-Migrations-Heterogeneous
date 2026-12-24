# Google Cloud Database Migrations: Heterogeneous

Answers for the module quizzes of this course, and a tutorial for its lab.

## Read first

1. The quiz keys work. The answers below scored 100% on the first attempt (Dec 24, 2026).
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

## More module quizzes

Coming.

## Lab

Coming.
