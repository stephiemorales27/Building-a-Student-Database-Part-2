# Building-a-Student-Database-Part-2

## Overview

This project shows how I design, query and automate a relational database. I used PostgreSQL to store data about students, majors and courses, and wrote a Bash script that pulls useful insights from it, such as which courses are linked to the most students.

**Skills demonstrated:** SQL queries, table joins, data aggregation, Bash scripting, database backup and restore.

It is part of the freeCodeCamp Relational Databases certification.

## Files

- `student_info.sh`: Bash script that runs SQL queries against the `students` database and prints the results.
- `students.sql`: database dump (`pg_dump`) that recreates the `students` database with its tables and data.

## Database Structure

The `students` database has four tables:

- `students`: first name, last name, GPA and the student's major.
- `majors`: list of majors.
- `courses`: list of courses.
- `majors_courses`: links each major with its courses (many-to-many relationship).

## What the Script Does

`student_info.sh` uses a `PSQL` variable to run queries with `psql` and prints the results with `echo`. It includes queries that:

- Filter and sort students by name, GPA and major.
- Join several tables to relate students, majors and courses.
- Group and count data to list courses by how many students are linked to them.

Example of the last query's expected output:

```
Computer Networks
Computer Systems
Server Administration
UNIX
```

## How to Run

1. Restore the database:

   ```bash
   psql -U postgres < students.sql
   ```

2. Make the script executable and run it:

   ```bash
   chmod +x student_info.sh
   ./student_info.sh
   ```

## Skills and Tools

- **SQL / PostgreSQL:** querying and combining data across multiple tables
- **Bash scripting:** automating database tasks from the command line
- **Database backups:** exporting and restoring a database with `pg_dump`

## Notes

This project was completed as part of the freeCodeCamp Relational Databases curriculum. It contains no credentials or personal data.

