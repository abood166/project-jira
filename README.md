# Jira-Inspired Kanban Board

A frontend prototype of an agile project workspace, developed collaboratively by Abdullah Badwan and Feras Al-Akkad. The project explores how work can be organized visually into different stages and how task details can be presented in an interactive interface.

## Features

- Kanban board with three workflow columns: **To Do**, **QA**, and **Done**.
- Nine sample task cards, with titles, descriptions, assignees, priorities, and statuses.
- Bootstrap modal for viewing the selected task and its details.
- Priority indicators with different colors.
- A project timeline and progress indicator based on a predefined 30-day period.
- Responsive project navigation and a mobile sidebar design.
- Separate dashboard and UI/UX pages, currently serving as supporting interface prototypes.

## Technologies

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure and task-card metadata |
| CSS3 | Custom styling and responsive layouts |
| JavaScript (vanilla) | DOM interaction, task details, and timeline calculation |
| Bootstrap 5.0.2 | Layout, UI components, and modals |
| Font Awesome 6.2.1 | Interface icons |

The repository contains static frontend files. It does not include Angular, a backend service, or a database.

## Getting started

Clone the repository:

```bash
git clone https://github.com/abood166/project-jira.git
cd project-jira
```

Serve the project locally, for example with Python 3:

```bash
python -m http.server 5502
```

Open [http://localhost:5502/jira.html](http://localhost:5502/jira.html) in your browser to view the Kanban board. Select a card to inspect its details. No database or dependency installation is required.

> The sign-in screen is a visual prototype only. It does not authenticate users. Do not enter real credentials; open the board directly instead.

## Project structure

```text
project-jira/
├── index.html           # Sign-in interface prototype
├── jira.html            # Kanban board and task-detail interface
├── dashboard.html       # Dashboard prototype
├── ui_ux_desgner.html   # UI/UX page prototype
├── css/
│   ├── style.css        # Custom styles and responsive layouts
│   └── bootstrap.min.css
├── js/
│   ├── main.js          # Interface interactions and timeline logic
│   └── bootstrap.bundle.min.js
├── fonts/               # Font Awesome assets
└── images/              # Local interface images
```

## Project status and next steps

This is a frontend prototype with predefined sample data. Task creation, search, status persistence, comments, and authentication are not yet implemented as working workflows.

Possible next steps:

- Implement task creation, search, and status updates.
- Add persistent task and comment storage.
- Replace prototype sign-in with secure server-side authentication.
- Add automated tests for board interactions and improve keyboard accessibility.

## Contributors

- Abdullah Badwan
- Feras Al-Akkad

This learning project is inspired by Jira's Kanban interface and is not an official Atlassian product.
