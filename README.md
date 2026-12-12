# 🌱 Navjeevan – Orphanage & Child Welfare Management System

**Every Child Deserves a Better Tomorrow.**

Navjeevan is a web-based Orphanage & Child Welfare Management System developed to simplify and organize the management of children's information, education, healthcare, nutrition, sponsorships and progress updates.

The system provides separate dashboards for Admin, Staff and Sponsors, with role-based access to different functionalities.

---

## 📌 Project Overview

Managing children's records and daily activities manually can be time-consuming and difficult to maintain.

Navjeevan provides a centralized platform where administrators and staff can manage records efficiently, while sponsors can view information about the children they support.

## ✨ Features

### 👨‍💼 Admin Module
- Admin dashboard with important statistics.
- Add, edit, activate, deactivate and delete user accounts.
- Manage children's records.
- Manage sponsorships.
- Review and approve or reject progress updates.
- Generate reports related to children, sponsorships, education, health and nutrition.

### 👩‍💻 Staff Module
- Staff dashboard.
- Manage children's education records.
- Maintain health records.
- Manage nutrition records.
- Submit children's progress updates.
- Track submitted updates.

### ❤️ Sponsor Module
- Sponsor dashboard.
- View sponsored children.
- Access approved progress updates.
- Stay informed about children's development.

### 🌐 Public Website
- Homepage introducing Navjeevan.
- About Us section.
- Services section.
- Impact and statistics section.
- How You Can Help section.
- Contact section.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Client-side interactivity |
| PHP | Server-side development |
| MySQL | Database management |
| XAMPP | Local development environment |
| phpMyAdmin | Database administration |
| VS Code | Code editor |

---

## 📂 Project Structure

```text
child_welfare_portal/
│
├── admin/
│   ├── dashboard.php
│   ├── users.php
│   ├── children.php
│   ├── sponsorship.php
│   ├── progress_updates.php
│   └── reports.php
│
├── staff/
│   ├── dashboard.php
│   ├── education.php
│   ├── health.php
│   ├── nutrition.php
│   └── progress.php
│
├── sponsor/
│   ├── dashboard.php
│   ├── children.php
│   └── progress.php
│
├── assets/
│   ├── css/
│   │   ├── style.css
│   │   ├── login.css
│   │   └── dashboard.css
│   │
│   ├── js/
│   │   ├── script.js
│   │   └── validation.js
│   │
│   └── images/
│
├── config/
│   └── database.php
│
├── database/
│   └── child_welfare.sql
│
├── includes/
│   ├── auth.php
│   ├── header.php
│   ├── navbar.php
│   └── footer.php
│
├── index.php
├── login.php
├── logout.php
└── process_login.php
```

---

## ⚙️ Installation and Setup

Follow these steps to run Navjeevan locally.

### 1. Install XAMPP

Download and install XAMPP.

Start the following services:
- Apache
- MySQL

### 2. Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/YOUR-USERNAME/navjeevan-child-welfare-management-system.git
```

### 3. Move the Project

Place the downloaded project folder inside the XAMPP `htdocs` directory.

Example:

```text
C:\xampp\htdocs\child_welfare_portal
```

### 4. Create the Database

1. Open phpMyAdmin.
2. Create a database named:

```sql
child_welfare
```

3. Import the SQL file from:

```text
database/child_welfare.sql
```

**Note:** The included SQL schema should be synchronized with the latest application version before a fresh installation. In particular, the progress updates table requires the `created_by` field used by the staff progress workflow.

### 5. Configure Database Connection

Open:

```text
config/database.php
```

Update the connection settings according to your MySQL configuration.

```php
$host = "127.0.0.1";
$username = "root";
$password = "";
$database = "child_welfare";
$port = 3306;
```

Change the port if your MySQL server uses a different port.

### 6. Run the Project

Open your browser and visit:

```text
http://localhost/child_welfare_portal/
```

---

## 🔐 Security Features

- Password hashing using PHP password functions.
- Prepared statements for database operations.
- Session-based authentication.
- Role-based access control.
- CSRF protection on supported form submissions.
- Account activation and deactivation.
- Access restrictions for Admin, Staff and Sponsors.

---

## 🗄️ Database Tables

The project uses the following eight main database tables:

| Table | Description |
|---|---|
| users | Stores user accounts and roles |
| children | Stores children's basic information |
| sponsors | Stores sponsor information |
| sponsorships | Maintains sponsor-child relationships |
| education_records | Stores educational information |
| health_records | Stores health information |
| nutrition_records | Stores nutrition information |
| progress_updates | Stores children's progress updates |

---

## 🎯 Project Objective

The objective of Navjeevan is to demonstrate how web technologies can be used to develop a centralized management system for child welfare activities.

It aims to improve record management, organize sponsorship information and make progress updates accessible to authorized users.

---

## 👨‍💻 Developer

Developed as a B.Sc. Computer Science project.

**Project Name:** Navjeevan  
**Project Type:** Web-Based Management System  
**Domain:** Orphanage & Child Welfare Management

---

## 📄 License

This project is developed for educational purposes.
