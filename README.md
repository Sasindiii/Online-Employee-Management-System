# Online Employee Management System

A simple Java web application (Servlets + JSP) for managing employees, attendance, notices and salary records. The project was developed as an Eclipse web project and uses a MySQL database for persistence.

## Repository structure

- `database/` — SQL scripts used by the application (employees, attendance, salary, notices).
- `project/src/main/java/Employeepackages/` — Java source files (Servlets, controllers, models).
- `project/src/main/webapp/` — JSP pages, images and `WEB-INF` resources.
- `project/build/` — compiled class files (build output).

## Description

This project provides basic CRUD functionality for employees, attendance, notices and salary management. It was built as a Java EE web application using Servlets and JSP and intended to run on a servlet container such as Apache Tomcat.

## Getting started

1. Import the `project` folder into Eclipse as an "Existing Dynamic Web Project" or "Existing Maven/Java EE project" (depending on your setup).
2. Ensure you have a MySQL server available.
3. Run the SQL scripts in the `database/` folder to create the necessary tables and sample data.
4. Configure the database connection in `project/src/main/java/Employeepackages/DBconnection.java` (update URL, username, password as needed).
5. Add the project to a Tomcat server in Eclipse and start the server.

## Notes and recommended cleanup

- The repository currently contains IDE metadata (`project/.metadata`), compiled classes (`project/build/classes`) and third-party JARs under `project/src/main/webapp/WEB-INF/lib/`). These are usually not tracked in source control. Consider adding a `.gitignore` and removing build outputs and IDE workspace files from Git (keep them locally) to keep the repo clean.
- If you want, I can add a `.gitignore` and remove the tracked build/IDE files in a follow-up commit.

## Contact

If you want me to make the `.gitignore` changes and clean up the repo history (or keep only source), tell me and I'll apply them and push the cleanup commit.

---
Generated on 2025-12-17
