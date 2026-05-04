# 🎓 Student Portal - Enterprise Management System

[![.NET](https://img.shields.io/badge/.NET-8.0%2B-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React-18.0%2B-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0%2B-646CFF?style=for-the-badge&logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.0%2B-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE.txt)

A sophisticated, full-stack **Student Information System (SIS)** designed to revolutionize academic administration. This platform provides a seamless, secure, and intuitive experience for Administrators, Faculty, and Students.

---

## 📑 Table of Contents
- [📖 Project Overview](#-project-overview)
- [✨ Key Features](#-key-features)
- [🏗️ System Architecture](#-system-architecture)
- [🛠️ Tech Stack](#️-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Quick Start](#-quick-start)
- [🔒 Security & Authentication](#-security--authentication)
- [📄 License](#-license)

---

## 📖 Project Overview

The **Student Portal** is an enterprise-grade solution built to handle the complexities of modern educational institutions. It bridges the gap between administrative oversight and student engagement through a centralized, high-performance web application.

### User Roles & Permissions
| Role | Permissions |
| :--- | :--- |
| **Admin** | Manage users, assign faculty to subjects, monitor audit logs, system configuration. |
| **Faculty** | Conduct exams, manage student grades, view enrolled rosters for assigned subjects. |
| **Student** | Subject enrollment, online examination, real-time grade tracking, profile management. |

---

## ✨ Key Features

- **Interactive Dashboard**: Real-time analytics and status updates for all user types.
- **Role-Based Access Control (RBAC)**: Fine-grained security using OIDC and JWT.
- **Automated Exam Workflow**: Start/Stop exam sessions with instant availability for enrolled students.
- **Grading System**: Seamless grade entry for faculty and historical tracking for students.
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices.
- **Swagger Documentation**: Interactive API testing environment out-of-the-box.

---

## 🏗️ System Architecture

The application follows a decoupled **Client-Server architecture**:

- **Backend**: Built with **ASP.NET Core 8**, leveraging **OpenIddict** for OAuth2/OIDC. It uses a **Repository Pattern** and **Service Layer** for clean separation of concerns.
- **Frontend**: A high-speed **React** SPA powered by **Vite**, utilizing **TypeScript** for type safety and **Tailwind CSS** for a premium look and feel.
- **Database**: **SQL Server** managed via **Entity Framework Core**, providing a reliable and scalable data foundation.

---

## 🛠️ Tech Stack

### Backend
- **Framework**: .NET 8.0
- **Security**: OpenIddict (OIDC), Identity Core
- **ORM**: Entity Framework Core
- **Database**: MS SQL Server

### Frontend
- **Library**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS, Bootstrap 5
- **State/Logic**: React Hook Form, Axios, JWT-Decode

---

## 📂 Project Structure

```bash
├── 📁 QuickApp8.0.Server   # ASP.NET Core Web API
│   ├── 📁 Controllers      # API Endpoints
│   ├── 📁 Core             # Entities, Interfaces, and Services
│   ├── 📁 Migrations       # Database Schema History
│   └── Program.cs          # App Entry & Service Configuration
├── 📁 quickapp8.0.client   # React TypeScript Frontend
│   ├── 📁 src              # Source Code
│   │   ├── 📁 components   # Reusable UI Components
│   │   ├── 📁 pages        # Dashboard & Feature Pages
│   │   └── 📁 auth         # Security Logic
│   └── vite.config.ts      # Vite Configuration
└── QuickApp8.0.sln         # Visual Studio Solution
```

---

## 🚀 Quick Start

### 📋 Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Node.js](https://nodejs.org/) (v18 or later)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)

### ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/DeepB5155/StudentPortal-Pro.git
   ```

2. **Database Setup**
   ```powershell
   cd QuickApp8.0.Server
   dotnet ef database update
   ```

3. **Start Backend**
   ```powershell
   dotnet run
   ```

4. **Start Frontend**
   ```bash
   cd ../quickapp8.0.client
   npm install
   npm run dev
   ```

---

## 🔒 Security & Authentication
This project uses **OpenIddict** for enterprise-level security. Authentication is handled via JWT tokens, ensuring stateless and secure communication between the React client and the .NET API.

## 📄 License
This project is licensed under the MIT License - see the [LICENSE.txt](LICENSE.txt) file for details.
