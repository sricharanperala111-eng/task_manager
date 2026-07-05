# Task Management Board (Kanban)

A full-stack task board with drag-and-drop status changes across To Do / In Progress / Done columns.

**Stack:** Java 17, Spring Boot 3, Spring Data JPA, H2 in-memory database, vanilla JS frontend.

## Features
- Create, edit, delete tasks (title, description, priority, due date)
- Drag-and-drop cards between columns (updates status via REST PATCH)
- REST API with full CRUD
- H2 in-memory DB — zero setup required

## How to run

### 1. Start the backend
```bash
cd task-manager
mvn spring-boot:run
```
Backend runs on **http://localhost:8080**
H2 console (optional, to inspect data): http://localhost:8080/h2-console
  - JDBC URL: `jdbc:h2:mem:taskdb`, user: `sa`, no password

### 2. Open the frontend
Just open `frontend/index.html` directly in your browser (double-click it, or right-click → Open with browser).
It talks to the backend at `localhost:8080`.

## API endpoints
| Method | Endpoint                  | Description               |
|--------|----------------------------|---------------------------|
| GET    | /api/tasks                 | List all tasks            |
| GET    | /api/tasks/{id}             | Get one task               |
| POST   | /api/tasks                 | Create a task              |
| PUT    | /api/tasks/{id}             | Update a task               |
| PATCH  | /api/tasks/{id}/status      | Update only the status (drag-drop) |
| DELETE | /api/tasks/{id}             | Delete a task               |

## Resume bullet point ideas
- Built a full-stack Kanban-style task management app with Spring Boot REST API and drag-and-drop UI, supporting real-time status transitions across workflow stages.
- Designed a normalized task data model with JPA/Hibernate and exposed a versioned REST API consumed by a decoupled JS frontend.

## Ideas to extend further (good for interview talking points)
- Add user authentication (Spring Security + JWT) so each user has their own board
- Swap H2 for PostgreSQL/MySQL for persistence
- Add due-date reminders / overdue task highlighting
- Add unit tests with JUnit + Mockito for the service/controller layer
