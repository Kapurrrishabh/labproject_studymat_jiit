# StudyMate JIIT, first version

The first version of StudyMate, a study-material website for students of Jaypee Institute of Information Technology (JIIT). It is a lab project from October 2024 and mostly static HTML.

> The finished project, with login, database and resource pages, is in [labproject_final_studymate](https://github.com/Kapurrrishabh/labproject_final_studymate).

## What is here

| Folder | Content |
|---|---|
| `homepage/` | Home page with courses and subjects. The most complete part |
| `signin/` | Sign-up form. `index.php` saves new users to MySQL, `index.html` is the static design |
| `sem1/physics1/` | Draft of a subject page |
| `CSE/` | Empty files for the Computer Science page |

**Stack:** HTML, CSS, JavaScript, Bootstrap 5, and PHP for the sign-up form

## Look at it

Open `homepage/index.html` in a browser.

The sign-up form needs PHP and MySQL, for example [XAMPP](https://www.apachefriends.org). It uses a database called `study_mate_jiit` with this table:

```sql
CREATE TABLE userlist (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100), username VARCHAR(50), password VARCHAR(255),
  branch VARCHAR(50), semester VARCHAR(20), email VARCHAR(100), contact VARCHAR(20)
);
```

The repository has no database file. This table is derived from the query in `signin/index.php`.

## Known issues

- The **Sign In** button on the home page opens `signin/signin.html`, which does not exist. Open `signin/index.php` instead.
- There is a sign-up, but no login.
