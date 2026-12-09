# CafeReview – Café Discovery and Review Web App

A web application where users can **discover cafés, browse menus, and read and post ratings and reviews**. Built as a mini project for the Full Stack Java Programming (FSJP) lab at APSIT, AY 2026-27.

🔗 **Front-end demo:** [Drive link](https://drive.google.com/file/d/1wzJBfaYPaOpaQIWntkkdmeKWGxIqskcu/view?usp=drivesdk)

![Screenshot](docs/screenshot.png)
<!-- Add screenshots of the home page, café page and review form -->

## Features
- Search and browse cafés
- View menus and café details
- Rate and review cafés
- Filter by price, food type and rating
<!-- Remove or edit anything you did not build -->

## Tech stack
| Layer | Technology |
|---|---|
| Front end | JSP, HTML, CSS, JavaScript |
| Back end | Java (Servlets/JSP), JDBC |
| Database | MySQL |
| Server | Apache Tomcat 9 |

## Project structure
```
cafereview/
├── src/            # Java source (servlets, DAO classes)
├── WebContent/     # JSP pages, CSS, JS
├── sql/            # schema.sql and sample data
└── README.md
```
<!-- Adjust to match your real folders -->

## Setup
1. Install JDK 8+, MySQL and Apache Tomcat 9.
2. Create the database: run `sql/schema.sql` in MySQL.
3. Update the database URL, username and password in your JDBC connection class.
4. Deploy the project to Tomcat and open `http://localhost:8080/CafeReview`.

## Team
<!-- Add teammates' names if they are happy to be listed -->

## Future work
- User login and profiles
- Photo uploads for reviews
- A recommendation feature based on ratings
