# Money Manager

**A full-stack personal finance management application built with React and Spring Boot.**

Money Manager helps users manage their personal finances by tracking income and expenses, organizing transactions with categories, reviewing financial summaries, and exporting transaction data.

The project uses a React frontend and a Spring Boot REST API. User authentication is secured with JWT, and PostgreSQL is used to persist application data.

> **Project status:** The application has been deployed with a React frontend on Vercel and a Spring Boot backend on Render. Deployment URLs and environment-specific settings may change.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Clone the Repository](#clone-the-repository)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Configuration](#environment-configuration)
- [API](#api)
- [Deployment](#deployment)
- [Security Notes](#security-notes)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Overview

Money Manager is a full-stack web application for keeping track of personal income and expenses in one place.

Users can create an account, sign in, record financial transactions, organize transactions by category, and view transaction information through the application dashboard. The backend exposes REST APIs for the frontend and uses JWT-based authentication to protect user-specific operations.

The application also supports exporting transaction data to an Excel file.

## Features

### Authentication and Account Management
- User registration and login.
- JWT-based authentication.
- Protected API endpoints for authenticated users.
- Account activation through an email activation link.

### Transaction Management
- Add income and expense transactions.
- View saved transactions.
- Manage transaction records.
- Associate transactions with categories.
- View transaction details such as name, amount, and date.

### Dashboard and Categories
- Dashboard for reviewing financial activity.
- Category-based transaction organization.
- Summary information to help understand income and expenses.

### Export
- Export transaction data to an Excel file.
- Download the generated file from the frontend.

### User Interface
- React-based single-page application.
- Responsive interface.
- Client-side routing.
- API communication using Axios.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React, JavaScript, Vite |
| Styling | CSS / frontend styling libraries used in the project |
| Routing | React Router |
| HTTP Client | Axios |
| Backend | Java, Spring Boot |
| API | Spring Boot REST APIs |
| Security | Spring Security, JWT |
| Database | PostgreSQL |
| ORM / Data Access | Spring Data JPA / Hibernate |
| Email | Spring Mail, Brevo SMTP configuration |
| Export | Excel file generation |
| Build Tool | Maven |
| Frontend Build Tool | Vite |
| Version Control | Git, GitHub |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |
| Database Hosting | Neon PostgreSQL |

---

## Architecture

```text
                 Money Manager
                       |
          +------------+------------+
          |                         |
     React Frontend            Spring Boot API
       (Vite)                  (/api/v1.0)
          |                         |
          |---- Axios requests -----|
          |                         |
          |                  +------+------+
          |                  |             |
          |              PostgreSQL    Email Service
          |                  |
          |             User and transaction
          |                  data
          |
       User Interface
```

### Component Responsibilities

- **React:** Renders the user interface and manages client-side navigation and interactions.
- **Spring Boot:** Provides REST endpoints, application logic, authentication, and transaction processing.
- **Spring Security and JWT:** Authenticate users and protect API resources.
- **PostgreSQL:** Stores application data.
- **Email service:** Sends account activation emails.
- **Excel export:** Generates transaction data for download.

---

## Project Structure

The repository contains separate frontend and backend applications:

```text
MoneyManager/
│
├── moneymanager/                  # Spring Boot backend
│
└── moneymanager-frontend/         # React frontend
```

The backend and frontend have their own dependency and run configurations.

---

## Getting Started

### Prerequisites

Install the following tools before running the application:

- Java Development Kit (JDK 21, if that is the version configured by your backend)
- Node.js and npm
- PostgreSQL database, or a PostgreSQL-compatible hosted database
- Maven
- Git
- A Brevo account with SMTP credentials if you want to test account activation emails

### Clone the Repository

```bash
git clone https://github.com/sundha-r/MoneyManager.git
cd MoneyManager
```

### Backend Setup

1. Open a terminal in the backend directory:

   ```bash
   cd moneymanager
   ```

2. Configure the database and other required environment variables.

3. Run the Spring Boot application using Maven:

   ```bash
   mvn spring-boot:run
   ```

   If the repository includes the Maven Wrapper, you can use:

   **Windows PowerShell**
   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

   **macOS / Linux**
   ```bash
   ./mvnw spring-boot:run
   ```

4. The backend is configured to use the application context path:

   ```text
   /api/v1.0
   ```

   Check the backend configuration for the actual local port.

### Frontend Setup

1. Open another terminal from the repository root:

   ```bash
   cd moneymanager-frontend
   ```

2. Install frontend dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file if the frontend configuration requires environment variables. Set the API base URL to your running backend.

   Example:

   ```env
   VITE_API_BASE_URL=http://localhost:8080/api/v1.0
   ```

   Use the exact variable name expected by the frontend source code. If the API URL is configured directly in a constants file, update that configuration instead.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL printed by Vite in your terminal.

---

## Environment Configuration

Do not commit passwords, database credentials, JWT secrets, Brevo SMTP credentials, or other private keys to GitHub.

Configure the backend using the environment variable names expected by `application.properties`.

Typical configuration values include:

| Configuration | Purpose |
|---|---|
| PostgreSQL JDBC URL | Database connection |
| Database username | Database authentication |
| Database password | Database authentication |
| JWT secret | Signing and validating authentication tokens |
| Brevo SMTP host | `smtp-relay.brevo.com` |
| Brevo SMTP port | `587` (STARTTLS) |
| Brevo SMTP login | SMTP login provided in your Brevo account |
| Brevo SMTP key | SMTP authentication password generated in Brevo |
| Sender email | Verified From address for activation emails |

Configure Spring Mail to use Brevo SMTP. Supply the Brevo SMTP host (`smtp-relay.brevo.com`), port (`587`), SMTP login, SMTP key, and a sender email address that is verified in your Brevo account. Use the SMTP key generated in Brevo's SMTP settings; do not use your Brevo API key as the SMTP password. Map these values to the environment-variable placeholders referenced by your `application.properties` (for example, the mail host, port, username, password, and sender address properties). Check `application.properties` before starting the backend and supply every required value.

For the frontend, make sure the API base URL points to the backend environment you intend to use. Vite only exposes environment variables prefixed with `VITE_` to frontend code. Never put private credentials in frontend variables.

---

## API

The backend API uses the `/api/v1.0` context path.

The application includes API functionality for areas such as:

- User registration and authentication.
- Account activation.
- Transaction creation and retrieval.
- Category and dashboard data.
- Excel transaction export.

For the exact HTTP methods, endpoint paths, request bodies, and response formats, refer to the controller classes in:

```text
moneymanager/src/main/java/
```

The backend also exposes a status endpoint at:

```text
/api/v1.0/status
```

---

## Deployment

The project has been deployed using the following services:

| Component | Hosting |
|---|---|
| Frontend | [Vercel](https://money-manager-pearl-two.vercel.app) |
| Backend | [Render](https://moneymanager-vrcn.onrender.com) |
| Database | Neon PostgreSQL |

- **Live frontend:** https://money-manager-pearl-two.vercel.app
- **Backend status endpoint:** https://moneymanager-vrcn.onrender.com/api/v1.0/status

Deployment environments require the correct API URL, CORS allowed origins, database credentials, JWT configuration, and email settings. Keep these values in the hosting provider's environment configuration rather than committing secrets to the repository.

---

## Security Notes

- Keep JWT secrets and database credentials outside source control.
- Protect user-specific transaction endpoints with authentication and authorization.
- Validate incoming request data on the backend.
- Configure CORS to allow only the frontend origins you trust.
- Use HTTPS for deployed environments.
- Keep Brevo SMTP credentials and other mail credentials private.

---

## Future Improvements

Potential improvements include:

- Add transaction search, filtering, and pagination.
- Add more detailed monthly and yearly financial charts.
- Improve dashboard insights and spending summaries.
- Add automated backend and frontend tests.
- Improve validation and error handling.
- Add recurring transactions and budget planning.
- Improve accessibility and mobile experience.

---

## Author

**Sundhara Pandi M**

- GitHub: https://github.com/sundha-r
- LinkedIn: https://www.linkedin.com/in/sundhara-pandi-m-aaa471316
