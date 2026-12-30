# Building-a-Student-Database-Part-2

A Bash script that queries a PostgreSQL database of students, majors and courses. It is part of the freeCodeCamp Relational Databases certification.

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
- Join several tables (`INNER JOIN ... USING`) to relate students, majors and courses.
- Use `GROUP BY`, `HAVING` and `COUNT` to list courses by how many students are linked to them.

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

## Technologies

- Bash
- PostgreSQL
- SQL (joins, aggregate functions)

## Notes

This project was completed as part of the freeCodeCamp Relational Databases curriculum. It contains no credentials or personal data.
