# ECFS – Course Feedback System

A Spring Boot web app for collecting course feedback. Users create feedback forms for courses, write feedback for a course and view what was submitted. Each new form also sends an email notification.

## Features

- Create a feedback form with a course name, date and topic
- List all feedback forms on a summary page
- Write feedback for a course
- View submitted feedback
- Email notification when a new feedback form is created
- Form-based login

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | Java 17, Spring Boot 3.3, Spring Security, Spring Data JPA, Bean Validation, Spring Mail |
| Views | JSP and JSTL, Bootstrap, jQuery, Bootstrap Datepicker (WebJars) |
| Database | H2 in-memory database |

## Getting started

### Prerequisites

- JDK 17
- An SMTP account for notification emails (the project is set up for [Mailtrap](https://mailtrap.io))

### Configuration

Mail settings are in `src/main/resources/application.properties`. Set `spring.mail.host` and `spring.mail.username` to your SMTP details, and provide the password through the `MAIL_PASSWORD` environment variable:

```bash
export MAIL_PASSWORD=your-smtp-password
```

The notification recipient is set in `FeedbackController`.

### Run

```bash
./mvnw spring-boot:run
```

Open `http://localhost:8080` and log in with one of the in-memory users defined in `SpringSecurityConfiguration` (for example `admin` / `1234`).

Because the database is in memory, data is reset each time the app restarts.

## Pages

| Path | Description |
| --- | --- |
| `/menu` | Main menu |
| `/createFeedback` | Create a new feedback form |
| `/feedbackSummaries` | List of feedback forms |
| `/writeFeedback` | Write feedback for a course |
| `/viewFeedback` | View submitted feedback |

## Project structure

```
src/main/java/com/omer/ecfs/
├── feedback/
│   ├── controller/   # FeedbackController
│   ├── entity/       # Feedback, FeedbackForm
│   ├── repository/   # JPA repositories
│   └── service/      # Feedback, form and email services
└── security/         # In-memory users and Spring Security setup
src/main/resources/
├── META-INF/resources/WEB-INF/jsp/   # JSP views
└── static/common/css/                # Page styles
```
