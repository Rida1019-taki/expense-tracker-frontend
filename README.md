<div align="center">

# 📊 Expense Tracker Web
### Modern Financial Ledger & Budget Dashboard powered by React 19 & Vite

[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8.x-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![React Router](https://img.shields.io/badge/React_Router-v7-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/)
[![Docker](https://img.shields.io/badge/Docker-Nginx_Alpine-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Axios](https://img.shields.io/badge/Axios-HTTP_Client-5A29E4?style=for-the-badge&logo=axios&logoColor=white)](https://axios-http.com/)
[![React Hook Form](https://img.shields.io/badge/Forms-React_Hook_Form_%2B_Yup-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)](https://react-hook-form.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<p align="center">
  A high-speed financial tracking dashboard engineered with React 19 and Vite. Connects with the Expense Tracker REST API to deliver instant budget visualizations, category filtering, transactional edits, and Dockerized Nginx deployment.
</p>

[Architecture](#-system-architecture) • [Features](#-features) • [Full-Stack Flow](#-full-stack-integration-flow) • [Docker Deployment](#-docker--quickstart) • [Author](#-author)

</div>

---

## 📌 Overview

Managing personal or organizational cash flow demands an intuitive, real-time interface with low latency and rigorous form validation.

**Expense Tracker Web** is the dedicated frontend interface for the [Expense Tracker API](https://github.com/Rida1019-taki/expense-tracker-api). Engineered with **React 19** and bundled with **Vite 8**, it provides full CRUD capabilities over recorded expenditures, category grouping, payment mode labeling, and instant client feedback.

---

## ✨ Features

- 💸 **Real-Time Ledger Management:** Dynamic table view tracking transactions with status tags for payment methods (`ESPECES`, `CARTE`, `VIREMENT`).
- 📊 **Spending Categorization:** Sort and filter financial entries across categories (`ALIMENTATION`, `TRANSPORT`, `SERVICES`, etc.).
- ✍️ **Validated Expense Entry:** Frictionless creation and inline updating forms powered by **React Hook Form** and **Yup** schema validation.
- 🔄 **REST API Integration:** Centralized Axios service layer managing RESTful calls to the Spring Boot backend with global error handling.
- 🐳 **Nginx Production Container:** Multi-stage `Dockerfile` and custom `nginx.conf` routing configuration ready for cloud hosting.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    User["End User / Finance Manager"]

    subgraph Presentation ["React 19 Frontend Shell"]
        Router["React Router v7 (router/)"]
        Pages["Views: Dashboard, Add Expense, Edit Record"]
        Validation["Yup Schema Validation (validations/)"]
        Components["UI Components: Navbar, ExpenseTable, Modal"]
    end

    subgraph Service ["Service Integration"]
        AxiosClient["Axios HTTP Service (services/)"]
    end

    subgraph Backend ["Backend API"]
        SpringAPI["Expense Tracker Spring Boot API (8080)"]
        Database[("MySQL Database")]
    end

    User --> Router
    Router --> Pages
    Pages --> Components
    Components --> Validation
    Components --> AxiosClient
    AxiosClient -->|JSON /api/expenses| SpringAPI
    SpringAPI --> Database
```

---

## 🔄 Full-Stack Integration Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant View as React Frontend (Vite)
    participant Form as React Hook Form + Yup
    participant Service as Axios Service
    participant API as Spring Boot API

    User->>View: Navigate to "Nouvelle Dépense"
    User->>Form: Enter Title, Amount, Category, Date
    Form->>Form: Validate Constraints (Amount > 0, Required Fields)
    alt Validation Failed
        Form-->>User: Display Inline Error Feedback
    else Validation Successful
        Form->>Service: Trigger `createExpense(payload)`
        Service->>API: POST /api/expenses (JSON)
        API-->>Service: 201 Created (Created Entity)
        Service-->>View: Optimistically Append New Expense
        View-->>User: Display Success Notification & Refresh Ledger
    end
```

---

## 📂 Project Structure

```text
expense-tracker-frontend/
│
├── Dockerfile              # Multi-stage container packaging
├── nginx.conf              # SPA routing rewrite configuration
└── Mini/
    ├── src/
    │   ├── assets/         # Graphic assets and icons
    │   ├── components/     # Modals, form fields, and table rows
    │   ├── pages/          # Dashboard, Expense List, Add/Edit Views
    │   ├── router/         # React Router v7 route declarations
    │   ├── services/       # Axios API client endpoints
    │   ├── validations/    # Yup validation schemas
    │   ├── App.jsx         # Root app wrapper
    │   └── main.jsx        # React 19 DOM entry point
    ├── package.json        # Dependencies (React 19, Vite 8, RHF)
    └── vite.config.js      # Vite build pipeline setup
```

---

## 🐳 Docker & Quickstart

### Method 1: Run with Docker & Nginx

```bash
# 1. Clone the repository
git clone https://github.com/Rida1019-taki/expense-tracker-frontend.git
cd expense-tracker-frontend

# 2. Build Docker container
docker build -t expense-frontend .

# 3. Launch container on port 80
docker run -d -p 80:80 --name expense-ui expense-frontend
```

Access the application on `http://localhost`.

---

### Method 2: Local Development Setup

```bash
cd Mini
npm install
npm run dev
```

Navigate to `http://localhost:5173`.

---

## 👨‍💻 Author

**Rida Taki**  
*Full Stack & Mobile Developer | Java, Spring Boot, React, Flutter*

- 🌐 **Portfolio:** [www.ridataki.dev](https://www.ridataki.dev/)
- 💼 **LinkedIn:** [linkedin.com/in/rida-taki-bb44a8350](https://www.linkedin.com/in/rida-taki-bb44a8350)
- 🐙 **GitHub:** [@Rida1019-taki](https://github.com/Rida1019-taki)
- ✉️ **Email:** [takirida72@gmail.com](mailto:takirida72@gmail.com)

---

<div align="center">
  <sub>Built with ❤️ by Rida Taki. If you found this repository useful, consider giving it a ⭐!</sub>
</div>
