# Smart Task Manager Dashboard

This project is a simple full-stack task management application built as part of a technical assignment.
The goal was to create a working system where users can manage their daily tasks efficiently.


## What this project does

* Add new tasks with a title and description
* Mark tasks as completed or pending
* Edit existing tasks
* Delete tasks when no longer needed
* Search tasks instantly
* View total and completed task count

I also focused on improving the user experience by adding a clean UI and some extra features like task filtering and visual status indicators.


## Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **Backend:** Node.js, Express

No database is used — tasks are stored in memory for simplicity.


## Project Structure

task-manager/
│
├── backend/
│   └── server.js
│
├── frontend/
│   └── index.html
│
└── README.md


## How to run the project

### 1. Start backend

Go to backend folder:
cd backend

Install dependencies (if not already installed):
npm install

Run server:
node server.js

Server will run on:
http://localhost:5000


### 2. Run frontend

Go to frontend folder and open:
index.html

You can either:

* Double-click the file
* Or use Live Server (VS Code)


##  API Endpoints

* GET /tasks → Get all tasks
* POST /tasks → Create a new task
* PUT /tasks/:id → Update a task
* DELETE /tasks/:id → Delete a task


## Extra Improvements

Along with basic CRUD functionality, I added:

* Real-time search
* Task statistics (total & completed)
* Edit functionality
* Better UI design with status indicators


## Note

This project is designed to demonstrate full-stack basics and user interaction.
It can be extended further by adding a database (MongoDB), authentication, or more advanced features.


## Author

Prateeksha Shukla
