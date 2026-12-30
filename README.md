
# 🌍 CleanConnect — Intelligent Cleanliness Management Platform

A PHP and MySQL-based civic cleanliness management platform designed to connect citizens and authorities through location-based issue reporting and complaint management.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)

![Status](https://img.shields.io/badge/Status-Prototype-orange)

---

## 🎯 Project Overview

CleanConnect aims to improve public cleanliness by providing a centralized platform where citizens can report sanitation issues and authorities can review complaints and update their resolution status.

The project demonstrates full-stack web development, database integration, session-based authentication and interactive geographic interfaces.

## ❗ Problem Statement

Public cleanliness issues such as littering, overflowing garbage bins and illegal dumping can be difficult to report and monitor effectively.

CleanConnect explores a digital solution for organizing these reports and improving communication between citizens and responsible authorities.

## ✨ Key Features

### 👤 Citizen Module

- Citizen registration and login
- Personal profile management
- Cleanliness issue submission
- Issue description and category selection
- Optional photographic evidence
- Map-based location selection
- Prototype dashboard for reports and notifications

### 🏛️ Authority Module

- Authority registration and login
- Centralized issue dashboard
- Review submitted cleanliness complaints
- View issue details and geographic coordinates
- Update complaint resolution status

### 📍 Geographic Reporting

- Interactive maps using Leaflet.js
- Latitude and longitude collection
- Location-based cleanliness complaints
- Visual identification of reported areas

### 🔐 Authentication

- Session-based authentication
- Citizen and authority account types
- Password hashing and verification
- Prepared SQL statements in key database operations
- User profile and password management

## 🗑️ Supported Issue Categories

| Category | Description |
|---|---|
| Litter | Public waste and littering |
| Overflowing Bins | Garbage bins requiring attention |
| Illegal Dumping | Unauthorized waste disposal |

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP |
| Database | MySQL |
| Database Connectivity | PDO, MySQLi |
| Mapping | Leaflet.js |
| Authentication | PHP Sessions |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Citizen] --> B[Registration and Login]
    B --> C[Citizen Dashboard]
    C --> D[Report Cleanliness Issue]
    D --> E[Photo and Location]
    E --> F[(MySQL Database)]
    G[Authority] --> H[Authority Login]
    H --> I[Authority Dashboard]
    F --> I
    I --> J[Review Issue]
    J --> K[Update Issue Status]
    K --> F
```

## 🔄 Complaint Management Workflow

1. A citizen submits a cleanliness complaint.
2. The application collects the issue category, description and coordinates.
3. An optional image accompanies the report.
4. The complaint is stored in the database.
5. Authorities review submitted issues.
6. The complaint status can be updated.

### Issue Lifecycle

```mermaid
flowchart LR
    A[Submitted] --> B[In Progress]
    B --> C[Resolved]
```

## 🗄️ Database Design

The existing PHP implementation references three principal database tables.

| Table | Purpose |
|---|---|
| citizens | Citizen accounts and profile information |
| authorities | Authority accounts and profile information |
| issues | Cleanliness complaints, photographs, locations and status |

## 📂 Project Structure

```text
INTELLIGENT-CLEANLINESS-MANAGEMENT-PLATFORM/
├── CC/
│   ├── uploads/
│   ├── index.php
│   ├── login.php
│   ├── signup.php
│   ├── dashboard.php
│   ├── authority_dashboard.php
│   ├── report_issue.php
│   ├── issue_details.php
│   ├── profile.php
│   ├── admin.html
│   ├── about.html
│   ├── contact.html
│   ├── resources.html
│   ├── privacy.html
│   └── terms.html
└── README.md
```

## 🚀 Local Development

### Prerequisites

- PHP
- MySQL Server
- Apache or a compatible PHP development server
- Web browser
- XAMPP or an equivalent local environment

### Setup

Clone the repository:

```bash
git clone https://github.com/Saiyaswin/INTELLIGENT-CLEANLINESS-MANAGEMENT-PLATFORM.git
```

1. Place the project inside your local web server's document root.
2. Start Apache and MySQL.
3. Create the required database and tables.
4. Configure local database connectivity securely.
5. Configure the writable image upload directory.
6. Open the application through your local web server.

Example for XAMPP:

```text
http://localhost/INTELLIGENT-CLEANLINESS-MANAGEMENT-PLATFORM/CC/
```

A complete database initialization script is not currently included in the repository, so additional database setup is required.

## 📊 Current Project Status

This project is a functional-development prototype and is not production-ready.

| Module | Status |
|---|---|
| Registration and login implementation | Available |
| Issue submission implementation | Available |
| Map-based location reporting | Available |
| Authority complaint management | Available |
| Profile management implementation | Available |
| Citizen dashboard | Partially implemented |
| Dynamic citizen notifications | Pending |
| Database initialization script | Pending |
| Production security testing | Pending |
| Public deployment | Not verified |

## ⚠️ Known Limitations

- Citizen dashboard currently contains example reports and notifications.
- Database configuration requires consolidation.
- Database initialization scripts are not included.
- Authority registration and authorization require further security hardening.
- Upload validation and access control require additional testing.
- End-to-end functionality has not been independently verified.

## 🔮 Future Enhancements

- Real-time complaint tracking
- Verified authority account approval
- Dynamic citizen notifications
- Administrative analytics dashboard
- AI-assisted waste image classification
- Automated complaint categorization
- Mobile-friendly user experience
- Secure cloud deployment

## 👨‍💻 Skills Demonstrated

- Full-stack web development
- Relational database integration
- Authentication workflows
- Geographic information integration
- CRUD operations
- Web application architecture
- Civic technology development

## 👨‍💻 Author

**Sai Yashwin**

- [GitHub](https://github.com/Saiyaswin)
- [LinkedIn](https://www.linkedin.com/in/vechhamsaiyaswin/)
