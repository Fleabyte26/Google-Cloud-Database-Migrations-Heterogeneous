# Google Cloud Database Migrations: Heterogeneous

Answers for the module quizzes of this course, and a tutorial for its lab.

## Read first

1. The Module 1 Quiz key works. The answers below scored 100% on the first attempt (Dec 24, 2026).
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

## More module quizzes

Coming.

## Lab

Coming.
