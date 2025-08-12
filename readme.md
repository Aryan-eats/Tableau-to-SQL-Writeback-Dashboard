
# Update Database Table from Tableau Dashboard

## About This Project
This project is a hands-on solution I built to enable direct updates to a SQL Server database table from a Tableau dashboard. My main motivation was to bridge the gap between data visualization and real-time data management, making it easier for users to add or update records without leaving Tableau.

## What I Did
- Designed and implemented a SQL Server stored procedure to handle inserts from Tableau.
- Created a Tableau workbook that connects to the database and triggers the writeback using parameters and actions.
- Focused on making the process user-friendly, with clear feedback messages after each update.

## Why I Built It
I wanted to learn how to integrate Tableau with backend databases for real-time data operations, and this project gave me a chance to explore both SQL and Tableau's advanced features. I also wanted to make the workflow as smooth as possible for end users.


## How It Works
1. The user selects parameters and enters data in Tableau.
2. Tableau passes these values to a SQL stored procedure.
3. The procedure updates the database and returns a custom message.
4. The dashboard displays the result instantly.

## What I Learned
- How to use Tableau parameter actions for writeback.
- Writing robust SQL stored procedures for external triggers.
- Handling user feedback and error messages in dashboards.

---
This project is a result of my own research, experimentation, and learning. All code and configuration are written and customized by me.
