# Survey Project – Backend

A REST API for a multiple-choice survey and quiz app. Participants answer questions and the backend records which option they chose and how long they took. Teachers log in to manage questions and see results for each question: the share of correct answers and the average, fastest and slowest answer times.

Built with **Java 17**, **Spring Boot 3**, **Spring Data JPA**, **Spring Security** and **MySQL**.

The React frontend lives in [surveyProject-Frontend](https://github.com/wms198/surveyProject-Frontend).

## Features

- **Questions with options.** Create, read, update and delete multiple-choice questions. Each option can be marked as correct.
- **Answer recording.** Save each participant's chosen option and answer time. Participants are identified by a simple identifier and created automatically on their first answer.
- **Results.** Per-question statistics: percentage of correct answers, plus the average, minimum and maximum answer time.
- **Teacher login.** Managing questions and viewing results needs a login. Answering questions does not.
- **CORS** set up for the frontend running on `http://localhost:3000`.

## Tech stack

| Part | Technology |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3.3.1 (Web, Data JPA, Security, Actuator, DevTools) |
| Login page | Thymeleaf |
| Database | MySQL (via `mysql-connector-j`) |
| Build tool | Maven (wrapper included) |

## Getting started

### Prerequisites

- JDK 17 or later
- A running MySQL server on `localhost:3306`

### 1. Create the database

```sql
CREATE DATABASE lernSituation;
```

You only need to create the empty database. Hibernate creates and updates the tables automatically (`spring.jpa.hibernate.ddl-auto=update`).

The app connects as `root` with an empty password by default. To change this, edit [`src/main/resources/application.properties`](src/main/resources/application.properties).

### 2. Run the server

```bash
git clone https://github.com/wms198/surveyProject-Backend.git
cd surveyProject-Backend
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

The API runs on **http://localhost:8080**.

### 3. Log in as a teacher

Open http://localhost:8080/login and sign in with the username `teacher`. The login is defined in [`BasicAuthConfig.java`](src/main/java/com/code/java/lernSituation1_backend/config/BasicAuthConfig.java), where you can change the username and password. After you sign in, you are taken to the results.

## API

All endpoints start with `/api/v1`.

### Public (no login needed)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/questions` | List all questions with their options |
| `POST` | `/answer` | Save an answer |
| `GET` | `/user/{identifier}` | Get a participant by identifier |

Example body for `POST /answer` (`duration` is the time the participant took to answer):

```json
{
  "user": "student-42",
  "option": 3,
  "duration": 5200
}
```

### Teacher only (login needed)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/questions/{id}` | Get one question |
| `POST` | `/questions` | Create a question |
| `PUT` | `/questions/{id}` | Update a question and its options |
| `DELETE` | `/questions/{id}` | Delete a question |
| `POST` | `/options` | Add an option to a question |
| `DELETE` | `/options/{id}` | Delete an option |
| `GET` | `/answers` | List all answers |
| `GET` | `/results` | Statistics for each question |

To add a question, create the question first, then add each option to it.

`POST /questions`:

```json
{ "questionContent": "What is 2 + 2?" }
```

`POST /options` (use the `id` returned for the question):

```json
{ "value": "4", "isCorrect": true, "question": { "id": 1 } }
```

Example response from `GET /results`:

```json
[
  {
    "percentage": 75.0,
    "average": 4300,
    "minimum": 1200,
    "maximum": 9100,
    "question": { "id": 1, "questionContent": "What is 2 + 2?", "options": [ ... ] }
  }
]
```

## Data model

```
Question 1 ── * Option 1 ── * Answer * ── 1 Subject
```

| Table | Columns | Meaning |
| --- | --- | --- |
| `question` | `id`, `question_content` | A survey question |
| `option` | `id`, `value`, `is_correct`, `question_id` | A possible answer to a question |
| `subject` | `id`, `identifier` | A participant |
| `answer` | `id`, `duration`, `option_id`, `subject_id` | The option a participant chose and how long it took |

## Project structure

```
src/main/java/com/code/java/lernSituation1_backend/
├── api/controller/   # REST controllers (questions, answers, results)
├── config/           # Security, CORS and login page setup
├── model/            # JPA entities: Question, Option, Answer, Subject
│   └── repository/   # Spring Data repositories
├── request/          # Request body classes (AnswerRequest)
├── service/          # Business logic
└── Result.java       # Per-question statistics
src/main/resources/
├── application.properties
└── templates/login.html
```
