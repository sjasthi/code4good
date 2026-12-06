<p align="center"><img src="https://www.learnandhelp.com/images/supported_by/learn_n_help_logo.png" alt="Learn and Help Logo" width="220"><br><strong><em>Empowering Minds, Inspiring Generosity!</em></strong><br><a href="https://www.learnandhelp.com">www.learnandhelp.com</a></p>

# 🌟 Code for Good — Week 10

## XAMPP, MySQL, and a Mini Full-Stack App

**Date:** Sunday, December 6, 2026

**Key outcomes:** Set up a local server and database; build a small full-stack TODO app.

So far our pages forget everything on refresh. Today we add a **backend** (PHP) and a **database** (MySQL) so data is saved, using XAMPP on our own computers.

**Stack:** Frontend — HTML, CSS, JavaScript, jQuery · Backend — PHP and/or JavaScript · Database — MySQL

---

## 📚 Topics & Resources

1. **Demonstration 1: Setting Up XAMPP and MySQL** — Install XAMPP, start Apache and MySQL, run a first PHP page, and create a database in phpMyAdmin.

   [Download XAMPP](https://www.apachefriends.org/)

2. **Demonstration 2: Mini Full-Stack TODO App** — Add, view, complete, and delete tasks stored in MySQL.

   [week-10-todo-app](https://github.com/sjasthi/code4good/tree/main/weekly-planner/week-10-todo-app)

| Demo step | What to explore |
| --- | --- |
| XAMPP | Control Panel, `htdocs`, `http://localhost` |
| phpMyAdmin | Create a database and table, run SQL |
| Frontend | Form and list with HTML, CSS, jQuery |
| Backend | PHP receives requests and returns JSON |
| CRUD | Create, Read, Update, Delete ↔ INSERT, SELECT, UPDATE, DELETE |

**Tip:** Open PHP pages through `http://localhost/...`, not by double-clicking the file.

## 🛠️ In-Class Practice

| Task | Practice |
| --- | --- |
| Set up | Get Apache and MySQL running in XAMPP |
| Database | Create the `todo_app` database and `tasks` table |
| Run the demo | Open the TODO app at `http://localhost/todo/` |
| Trace a request | Follow one task from form → PHP → MySQL → page |

**Suggested 60-minute flow:** 5 minutes why a backend; 20 minutes XAMPP and MySQL setup; 25 minutes TODO app demo; 10 minutes assignment and Q&A.

**Structured prompt to try with GitHub Copilot or Claude:**

```text
Act as a patient full-stack tutor for a middle or high school student.
I have XAMPP running with Apache and MySQL.
Help me build a TODO list app using HTML, CSS, jQuery, PHP, and MySQL.
Go one small step at a time and tell me which file each change goes in.
Use prepared statements for SQL. Give hints before full solutions.
```

## ✅ Assignment — Full-Stack TODO App

Build your own TODO list app that runs on XAMPP:

1. Frontend with HTML, CSS, JavaScript, and jQuery.
2. Backend with PHP and/or JavaScript; data stored in MySQL.
3. Add, view, mark done, and delete tasks; tasks stay after refresh.
4. Add one feature of your own (due date, priority, edit, or filter).

Submit your GitHub repository link and a screenshot of the app running on `localhost` to **Google Classroom by Sunday, December 13, 2026**.

## 📌 Summary

| Resource / activity | Action / due |
| --- | --- |
| XAMPP and MySQL setup | Follow along in class |
| TODO app demo | Run it on your computer |
| Full-Stack TODO App | **Submit by Sunday, December 13, 2026** |
