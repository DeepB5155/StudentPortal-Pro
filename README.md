# Student Portal - Full Stack Web Application

Enterprise-grade Academic Information Management System. A decoupled full-stack application leveraging .NET 8, React, and SQL Server to streamline student enrollment, faculty assignments, and grading workflows.

## 📖 Project Overview

This project is a modern, full-stack Student Information System (SIS) built to streamline academic management. It provides a centralized platform where administrators, faculty members, and students can interact seamlessly.

### Core Architecture
- **Frontend**: A high-performance Single Page Application (SPA) built with **React** and **Vite**. It uses **Tailwind CSS** for modern styling and **React Hook Form** for robust data entry.
- **Backend**: A scalable REST API built on **ASP.NET Core 8/10**. It follows clean architecture principles, separating business logic from the data access layer.
- **Security**: Implements the **OpenID Connect (OIDC)** protocol using **OpenIddict**. This ensures industry-standard security for login, token issuance, and resource protection.
- **Database**: Uses **SQL Server** with **Entity Framework Core (Migrations)**, ensuring a strongly-typed and version-controlled database schema.

### User Roles & Permissions
- **Administrator**: Full control over the system, including managing faculty assignments, adding subjects, and monitoring system logs.
- **Faculty**: Can manage assigned subjects, view enrolled students, conduct exams, and input grades.
- **Student**: Can view available subjects, enroll in courses, take online exams, and track their academic progress/grades.


## 🚀 Features

- **Dashboard**: Real-time overview of stats.
- **Student Management**: Profiles, subject enrollment, and grade history.
- **Faculty Dashboard**: Subject assignment and student grading.
- **Exam Management**: Start/stop exams and automated result processing.
- **Secure Authentication**: Built with OpenIddict (OIDC) and JWT.
- **Modern UI**: Fully responsive design using React, Tailwind CSS, and Bootstrap.

## 🔄 System Workflow

1. **Authentication**: Users log in using their credentials. The system issues a JWT via OpenIddict.
2. **Subject Management**: Admins add subjects and assign them to faculty members.
3. **Enrollment**: Students browse assigned subjects and enroll in their chosen courses.
4. **Examination & Grading**: Faculty members trigger exam windows. Students take exams, and faculty members record results, which are then visible in the student's grade history.

## 🛠️ API Documentation
The backend includes built-in **Swagger/OpenAPI** documentation. Once the server is running, you can explore and test the API endpoints at:
`https://localhost:7264/swagger`


## 🛠️ Tech Stack

- **Backend**: ASP.NET Core 8 Web API
- **Frontend**: React 18, TypeScript, Vite
- **Database**: SQL Server (Entity Framework Core)
- **Security**: OpenIddict, JWT Bearer Authentication
- **Styling**: Tailwind CSS, Bootstrap, React Icons

## 📋 Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) (v18 or later)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Express or LocalDB)

## ⚙️ Setup and Installation

### 1. Database Setup
The project uses SQL Server. By default, it is configured to use LocalDB.
- Navigate to the server directory: `cd QuickApp8.0.Server`
- Apply migrations to create the database:
  ```powershell
  dotnet ef database update
  ```

### 2. Run the Backend
- In the `QuickApp8.0.Server` directory:
  ```powershell
  dotnet run
  ```
- The Swagger documentation will be available at `https://localhost:7264/swagger`.

### 3. Run the Frontend
- Navigate to the client directory: `cd quickapp8.0.client`
- Install dependencies:
  ```bash
  npm install
  ```
- Start the development server:
  ```bash
  npm run dev
  ```
- Access the application at `https://localhost:5173`.

## 🔒 Security Note
This project uses a development-only JWT secret. For production deployments, ensure you update the `JWT:Secret` in `appsettings.json` and use environment variables for sensitive configuration.

## 📄 License
This project is licensed under the MIT License - see the [LICENSE.txt](LICENSE.txt) file for details.
