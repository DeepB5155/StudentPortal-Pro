# Student Portal - Full Stack Web Application

Enterprise-grade Academic Information Management System. A decoupled full-stack application leveraging .NET 8, React, and SQL Server to streamline student enrollment, faculty assignments, and grading workflows.

## 🚀 Features

- **Dashboard**: Real-time overview of stats.
- **Student Management**: Profiles, subject enrollment, and grade history.
- **Faculty Dashboard**: Subject assignment and student grading.
- **Exam Management**: Start/stop exams and automated result processing.
- **Secure Authentication**: Built with OpenIddict (OIDC) and JWT.
- **Modern UI**: Fully responsive design using React, Tailwind CSS, and Bootstrap.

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
