# Full-Stack Kanban Task Manager

[![Java](https://img.shields.io/badge/Java-17-orange.svg?logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Data JPA](https://img.shields.io/badge/Spring%20Data-JPA-blue.svg?logo=spring&logoColor=white)](https://spring.io/projects/spring-data-jpa)
[![H2 Database](https://img.shields.io/badge/H2-In--Memory%20DB-darkblue.svg)](https://www.h2database.com/)
[![HTML5 Drag & Drop](https://img.shields.io/badge/HTML5-Drag%20%26%20Drop-E34F26.svg?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

A production-styled, responsive Kanban task management application featuring native HTML5 drag-and-drop workflow progression, prioritized task scheduling, and atomic state transitions over a Spring Boot 3 REST backend.

---

## Architecture Overview

The system implements a decoupled client-server pattern designed for sub-millisecond status updates and fluid user interactions:

```mermaid
graph LR
    subgraph Client ["Frontend (Browser)"]
        UI["Kanban Board (HTML5 Drag & Drop)"]
        Modal["Task Modal (Create/Edit)"]
    end

    subgraph Backend ["Spring Boot 3 REST API"]
        TC["TaskController (/api/tasks)"]
        TR["TaskRepository (Spring Data JPA)"]
    end

    subgraph Storage ["Database"]
        H2[("H2 In-Memory DB")]
    end

    UI -->|GET /api/tasks| TC
    UI -->|PATCH /api/tasks/{id}/status| TC
    Modal -->|POST or PUT /api/tasks| TC
    TC --> TR
    TR --> H2
```

---

## Kanban Workflow & State Machine

Tasks transition dynamically between three discrete lifecycle states:

```mermaid
stateDiagram-v2
    [*] --> TODO: Create Task (POST /api/tasks)
    
    TODO --> IN_PROGRESS: Drag to In Progress (PATCH /api/tasks/{id}/status)
    IN_PROGRESS --> TODO: Revert to Backlog (PATCH)
    
    IN_PROGRESS --> DONE: Drag to Completed (PATCH /api/tasks/{id}/status)
    DONE --> IN_PROGRESS: Reopen Task (PATCH)
    
    TODO --> DONE: Direct Completion (PATCH)
    DONE --> TODO: Reset to Backlog (PATCH)

    TODO --> [*]: Delete (DELETE /api/tasks/{id})
    IN_PROGRESS --> [*]: Delete (DELETE)
    DONE --> [*]: Delete (DELETE)
```

### Drag-and-Drop Interaction Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Board as Kanban UI (DOM)
    participant API as Spring Boot Controller
    participant DB as H2 Database

    User->>Board: Drags task card to new column
    Board->>Board: Visual drop animation & state update
    Board->>API: PATCH /api/tasks/{id}/status {"status": "IN_PROGRESS"}
    API->>DB: UPDATE tasks SET status = 'IN_PROGRESS' WHERE id = ?
    DB-->>API: Updated Record
    API-->>Board: HTTP 200 OK (Updated Task DTO)
```

---

## Domain Model

```mermaid
classDiagram
    class Task {
        +Long id
        +String title
        +String description
        +Status status
        +LocalDate dueDate
        +String priority
    }
    class Status {
        <<enumeration>>
        TODO
        IN_PROGRESS
        DONE
    }
    Task --> Status
```

### Key Engineering Features
- **Targeted PATCH Endpoint:** Features a lightweight `/api/tasks/{id}/status` endpoint specifically designed for drag-and-drop operations, avoiding the payload overhead of sending full entity objects.
- **Jakarta Validation:** Enforces strict validation (`@NotBlank` title, valid `@Enumerated` status strings).
- **Priority Tiering:** Configurable task priorities (`LOW`, `MEDIUM`, `HIGH`) with visual color-coded badges in the UI.

---

## REST API Specification

| Method | Endpoint | Description | Payload Example |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tasks` | Retrieve all tasks | None |
| `GET` | `/api/tasks/{id}` | Retrieve single task by ID | None |
| `POST` | `/api/tasks` | Create new task | `{"title":"Refactor Auth","status":"TODO","priority":"HIGH"}` |
| `PUT` | `/api/tasks/{id}` | Full task update | Full `Task` JSON body |
| `PATCH` | `/api/tasks/{id}/status` | Drag-and-drop status update | `{"status": "DONE"}` |
| `DELETE` | `/api/tasks/{id}` | Remove task | None (Returns HTTP 204) |

#### Sample Task Creation Payload (`POST /api/tasks`)
```json
{
  "title": "Implement JWT Refresh Tokens",
  "description": "Add silent token refresh rotation before access token expiry",
  "status": "TODO",
  "dueDate": "2026-12-01",
  "priority": "HIGH"
}
```

---

## Quickstart & Local Installation

### Prerequisites
- **JDK 17** or higher
- **Maven 3.8+**
- Any modern web browser

### 1. Launch the Backend
```bash
# Clone the repository
git clone https://github.com/sricharanperala111-eng/Task_Manager.git
cd Task_Manager

# Start Spring Boot application
mvn clean spring-boot:run
```
The REST API will bind to `http://localhost:8080`.

### 2. Launch the Kanban Board
Open `frontend/index.html` in your browser:
```bash
# Windows
start frontend/index.html

# macOS
open frontend/index.html

# Linux
xdg-open frontend/index.html
```

### 3. Inspect In-Memory Database (H2 Console)
- **URL:** `http://localhost:8080/h2-console`
- **JDBC URL:** `jdbc:h2:mem:taskdb`
- **Username:** `sa`
- **Password:** *(empty)*

---

## License
This project is open-source and available under the [MIT License](LICENSE).
