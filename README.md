# 🏨 Hostel Management Database System (`Hostel_DB_01909`)

[![LibreOffice Base](https://img.shields.io/badge/LibreOffice_Base-7.x%2F24.x-blue?logo=libreoffice&logoColor=white)](https://www.libreoffice.org/)
[![Database](https://img.shields.io/badge/Database-Embedded_HSQLDB_1.8-orange?logo=databricks&logoColor=white)](https://hsqldb.org/)
[![Language](https://img.shields.io/badge/Language-SQL-green?logo=postgresql&logoColor=white)](schema.sql)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

A relational database management system designed to streamline and automate hostel operations, including student profile records, room inventory, capacity management, accommodation bookings, and payment status tracking.

Built with **LibreOffice Base** using an embedded **HSQLDB** relational database engine.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Entity-Relationship Diagram (ERD)](#-entity-relationship-diagram-erd)
- [Database Schema & Data Dictionary](#-database-schema--data-dictionary)
- [Populated Sample Data](#-populated-sample-data)
- [Forms, Queries & Reports](#-forms-queries--reports)
- [SQL Scripts](#-sql-scripts)
  - [DDL & DML](#ddl--dml)
  - [Reporting Join Query](#reporting-join-query)
  - [Management Analytics Queries](#management-analytics-queries)
- [Screenshots & UI Showcase](#-screenshots--ui-showcase)
- [Getting Started & Installation](#-getting-started--installation)
- [GitHub Upload Guide](#-github-upload-guide)
- [Repository File Structure](#-repository-file-structure)
- [Author](#-author)

---

## 🌟 Overview

The **Hostel Management Database System** provides a structured relational architecture to manage day-to-day operations in a student residence or hostel. It eliminates redundant record-keeping, maintains referential integrity between students and rooms, facilitates real-time reservation tracking, and provides multi-table reports with printable document generation.

---

## ✨ Key Features

- 👤 **Student Information Management:** Stores comprehensive personal and contact details (Student ID, Name, NIC, Contact Number, Gender).
- 🛏️ **Room Inventory & Availability:** Categorizes rooms by type (`Single`, `Double`, `Triple`, `Shared`), tracks capacity, monthly fees, and real-time status (`Available`, `Occupied`, `Maintenance`).
- 📅 **Reservation Lifecycle:** Records check-in dates, scheduled checkout dates, and payment states (`Paid`, `Pending`, `Advance`).
- 🔗 **Referential Integrity:** Enforces foreign key constraints between reservations, students, and rooms to ensure data consistency.
- 📋 **User-Friendly Data Entry Form:** Interactive graphical form with navigation controls and record action buttons (`Add New`, `Save`).
- 📊 **Multi-Table Reporting:** Automated SQL queries that perform multi-table `INNER JOIN` operations to generate formatted reports.

---

## 📐 Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    STUDENT_DETAILS ||--o{ RESERVATION_DETAILS : "makes"
    ROOM ||--o{ RESERVATION_DETAILS : "allocated_in"

    STUDENT_DETAILS {
        VARCHAR(10) StudentID PK "Unique Student ID (e.g. S1001)"
        VARCHAR(50) FirstName "Student First Name"
        VARCHAR(50) LastName "Student Last Name"
        VARCHAR(12) NIC "National Identity Card No"
        VARCHAR(10) ContactNumber "Contact Phone Number"
        VARCHAR(6) Gender "Male / Female"
    }

    ROOM {
        VARCHAR(10) RoomID PK "Unique Room ID (e.g. R101)"
        VARCHAR(15) RoomType "Single / Double / Triple / Shared"
        DECIMAL(10_2) MonthlyFee "Monthly Room Rent"
        INTEGER Capacity "Maximum Occupancy Limit"
        VARCHAR(15) Status "Available / Occupied / Maintenance"
    }

    RESERVATION_DETAILS {
        INTEGER ReservationID PK "Auto-generated ID (0, 1, 2...)"
        VARCHAR(10) StudentID FK "References Student_Details(StudentID)"
        VARCHAR(10) RoomID FK "References Room(RoomID)"
        DATE CheckInDate "Check-In Date"
        DATE CheckOutDate "Check-Out Date"
        VARCHAR(10) PaymentStatus "Paid / Pending / Advance"
    }
```

### Relationship Summary
1. **One-to-Many (`1:N`) between `Student_Details_01909` and `Reservation_Details_01909`**:
   - One student can make one or more room reservations over time.
   - Each reservation corresponds to exactly one student (`StudentID` Foreign Key).
2. **One-to-Many (`1:N`) between `Room_01909` and `Reservation_Details_01909`**:
   - One room can have multiple reservations across different terms/dates.
   - Each reservation specifies one assigned room (`RoomID` Foreign Key).

---

## 🗄️ Database Schema & Data Dictionary

### 1. `Student_Details_01909` (Student Master Table)
| Column Name | Data Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `StudentID` | `VARCHAR(10)` | **PRIMARY KEY**, `NOT NULL` | Unique identifier assigned to each student (e.g., `S1001`) |
| `FirstName` | `VARCHAR(50)` | `NOT NULL` | Student's first name |
| `LastName` | `VARCHAR(50)` | `NOT NULL` | Student's last name |
| `NIC` | `VARCHAR(12)` | `NOT NULL` | National Identity Card number |
| `ContactNumber` | `VARCHAR(10)` | `NOT NULL` | 10-digit primary phone contact |
| `Gender` | `VARCHAR(6)` | `NOT NULL` | Gender (`Male` / `Female`) |

### 2. `Room_01909` (Room Master Table)
| Column Name | Data Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `RoomID` | `VARCHAR(10)` | **PRIMARY KEY**, `NOT NULL` | Unique identifier assigned to each room (e.g., `R101`) |
| `RoomType` | `VARCHAR(15)` | `NOT NULL` | Category (`Single`, `Double`, `Triple`, `Shared`) |
| `MonthlyFee` | `DECIMAL(10,2)`| `NOT NULL` | Monthly rental charge in LKR |
| `Capacity` | `INTEGER` | `NOT NULL` | Max number of student occupants permitted |
| `Status` | `VARCHAR(15)` | `NOT NULL` | Operational status (`Available`, `Occupied`, `Maintenance`) |

### 3. `Reservation_Details_01909` (Transaction Table)
| Column Name | Data Type | Key / Constraint | Description |
| :--- | :--- | :--- | :--- |
| `ReservationID` | `INTEGER` | **PRIMARY KEY**, `IDENTITY` | Auto-incrementing reservation transaction ID |
| `StudentID` | `VARCHAR(10)` | **FOREIGN KEY**, `NOT NULL` | Foreign key referencing `Student_Details_01909(StudentID)` |
| `RoomID` | `VARCHAR(10)` | **FOREIGN KEY**, `NOT NULL` | Foreign key referencing `Room_01909(RoomID)` |
| `CheckInDate` | `DATE` | `NOT NULL` | Student accommodation check-in date |
| `CheckOutDate` | `DATE` | `NULLABLE` | Student accommodation departure/checkout date |
| `PaymentStatus`| `VARCHAR(10)` | `NOT NULL` | Status of rent payment (`Paid`, `Pending`, `Advance`) |

---

## 📊 Populated Sample Data

### Table 1: `Student_Details_01909`
| StudentID | FirstName | LastName | NIC | ContactNumber | Gender |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `S1001` | Kasun | Perera | 200012345678 | 0771234567 | Male |
| `S1002` | Nimal | Silva | 199987654321 | 0712345678 | Male |
| `S1003` | Sanduni | Fernando | 200156789012 | 0763456789 | Female |
| `S1004` | Kamal | Jayasinghe | 199834567890 | 0784567890 | Male |
| `S1005` | Dilani | Bandara | 200267890123 | 0705678901 | Female |
| `S1006` | Ruwan | Kumara | 200023456789 | 0756789012 | Male |
| `S1007` | Chathuri | Wickramasinghe | 200178901234 | 0727890123 | Female |
| `S1008` | Nuwan | Gunawardena | 199945678901 | 0748901234 | Male |
| `S1009` | Ishani | Senanayake | 200289012345 | 0779012345 | Female |
| `S1010` | Amal | Dissanayake | 200056789012 | 0710123456 | Male |

### Table 2: `Room_01909`
| RoomID | RoomType | MonthlyFee (LKR) | Capacity | Status |
| :--- | :--- | :--- | :--- | :--- |
| `R101` | Single | 15,000.00 | 1 | Occupied |
| `R102` | Single | 15,000.00 | 1 | Occupied |
| `R103` | Double | 22,000.00 | 2 | Occupied |
| `R104` | Double | 22,000.00 | 2 | Occupied |
| `R105` | Triple | 30,000.00 | 3 | Occupied |
| `R106` | Triple | 30,000.00 | 3 | Available |
| `R107` | Shared | 8,000.00 | 4 | Occupied |
| `R108` | Shared | 8,000.00 | 4 | Available |
| `R109` | Single | 16,000.00 | 1 | Maintenance |
| `R110` | Double | 24,000.00 | 2 | Occupied |

### Table 3: `Reservation_Details_01909`
| ReservationID | StudentID | RoomID | CheckInDate | CheckOutDate | PaymentStatus |
| :---: | :--- | :--- | :---: | :---: | :--- |
| 0 | `S1001` | `R101` | 2026-01-10 | 2026-06-30 | Paid |
| 1 | `S1002` | `R102` | 2026-01-15 | 2026-07-15 | Paid |
| 2 | `S1003` | `R103` | 2026-02-01 | 2026-08-01 | Pending |
| 3 | `S1004` | `R103` | 2026-02-01 | 2026-08-01 | Paid |
| 4 | `S1005` | `R104` | 2026-02-10 | 2026-07-30 | Advance |
| 5 | `S1006` | `R105` | 2026-03-01 | 2026-09-01 | Paid |
| 6 | `S1007` | `R105` | 2026-03-01 | 2026-09-01 | Pending |
| 7 | `S1008` | `R107` | 2026-03-15 | 2026-10-15 | Paid |
| 8 | `S1009` | `R107` | 2026-03-15 | 2026-10-15 | Paid |
| 9 | `S1010` | `R110` | 2026-04-01 | 2026-11-01 | Advance |

---

## 🖥️ Forms, Queries & Reports

### 1. Form: `Reservation_Form_01909`
- **Purpose:** Allows hostel administrators to easily view, insert, and update reservation records.
- **Controls Included:**
  - **Table Grid Control:** Displays all reservation columns in an editable tabular format.
  - **Navigation Bar:** Browse first, previous, next, and last records.
  - **Action Button: `Add New`** (calls `.uno:FormController/moveToNew` to create a blank row).
  - **Action Button: `Save`** (calls `.uno:FormController/saveRecord` to commit entries).

### 2. Query: `Reservation_Report_Query_01909`
- **Purpose:** Joins data from all three tables to construct a complete reservation overview suitable for reporting and financial audits.

### 3. Report: `Reservation_Report_01909`
- **Purpose:** A structured, printable document designed with the LibreOffice Base Report Builder.
- **Report Columns:** `StudentID`, `FirstName`, `ContactNumber`, `RoomID`, `RoomType`, `MonthlyFee`, `ReservationID`, `PaymentStatus`.

---

## 💻 SQL Scripts

### DDL & DML
The entire database schema and seed dataset are also available in [`schema.sql`](schema.sql).

```sql
-- Student Table
CREATE CACHED TABLE "Student_Details_01909" (
    "StudentID" VARCHAR(10) NOT NULL PRIMARY KEY,
    "FirstName" VARCHAR(50) NOT NULL,
    "LastName" VARCHAR(50) NOT NULL,
    "NIC" VARCHAR(12) NOT NULL,
    "ContactNumber" VARCHAR(10) NOT NULL,
    "Gender" VARCHAR(6) NOT NULL
);

-- Room Table
CREATE CACHED TABLE "Room_01909" (
    "RoomID" VARCHAR(10) NOT NULL PRIMARY KEY,
    "RoomType" VARCHAR(15) NOT NULL,
    "MonthlyFee" DECIMAL(10,2) NOT NULL,
    "Capacity" INTEGER NOT NULL,
    "Status" VARCHAR(15) NOT NULL
);

-- Reservation Table with Foreign Key Constraints
CREATE CACHED TABLE "Reservation_Details_01909" (
    "ReservationID" INTEGER GENERATED BY DEFAULT AS IDENTITY(START WITH 0) NOT NULL PRIMARY KEY,
    "StudentID" VARCHAR(10) NOT NULL,
    "RoomID" VARCHAR(10) NOT NULL,
    "CheckInDate" DATE NOT NULL,
    "CheckOutDate" DATE,
    "PaymentStatus" VARCHAR(10) NOT NULL,
    CONSTRAINT SYS_FK_50 FOREIGN KEY ("StudentID") REFERENCES "Student_Details_01909"("StudentID"),
    CONSTRAINT SYS_FK_51 FOREIGN KEY ("RoomID") REFERENCES "Room_01909"("RoomID")
);
```

### Reporting Join Query

```sql
SELECT 
    "Student_Details_01909"."StudentID" AS "StudentID", 
    "Student_Details_01909"."FirstName" AS "FirstName", 
    "Student_Details_01909"."ContactNumber" AS "ContactNumber", 
    "Room_01909"."RoomID" AS "RoomID", 
    "Room_01909"."RoomType" AS "RoomType", 
    "Room_01909"."MonthlyFee" AS "MonthlyFee", 
    "Reservation_Details_01909"."ReservationID" AS "ReservationID", 
    "Reservation_Details_01909"."PaymentStatus" AS "PaymentStatus" 
FROM "Reservation_Details_01909" 
INNER JOIN "Student_Details_01909" 
    ON "Reservation_Details_01909"."StudentID" = "Student_Details_01909"."StudentID" 
INNER JOIN "Room_01909" 
    ON "Reservation_Details_01909"."RoomID" = "Room_01909"."RoomID";
```

### Management Analytics Queries

#### A. Find All Currently Available Rooms
```sql
SELECT "RoomID", "RoomType", "MonthlyFee", "Capacity"
FROM "Room_01909"
WHERE "Status" = 'Available';
```

#### B. List Students with Pending Payments
```sql
SELECT 
    S."StudentID", 
    S."FirstName", 
    S."LastName", 
    S."ContactNumber", 
    R."RoomID", 
    R."MonthlyFee"
FROM "Reservation_Details_01909" Res
JOIN "Student_Details_01909" S ON Res."StudentID" = S."StudentID"
JOIN "Room_01909" R ON Res."RoomID" = R."RoomID"
WHERE Res."PaymentStatus" = 'Pending';
```

#### C. Calculate Total Expected Monthly Revenue from Occupied Rooms
```sql
SELECT SUM("MonthlyFee") AS "TotalMonthlyRevenue"
FROM "Room_01909"
WHERE "Status" = 'Occupied';
```

---

## 📸 Screenshots & UI Showcase

### 1. Database Tables View
> Overview of the relational tables created in LibreOffice Base.

![Database Tables](screenshots/database_tables.png)

---

### 2. Reservation Management Form (`Reservation_Form_01909`)
> Interactive data entry form with table grid, navigation bar, and action buttons (`Add New`, `Save`).

![Reservation Form](screenshots/reservation_form.png)

---

### 3. SQL Query Builder & Execution
> Multi-table JOIN query linking reservation details with student profiles and room specifications.

![Query Design](screenshots/query_design.png)

---

### 4. Formatted Reservation Report
> Auto-generated, formatted summary report ready for export or printing.

![Reservation Report](screenshots/reservation_report.png)

---

## 🚀 Getting Started & Installation

### Prerequisites
1. **LibreOffice** (Version 7.0 or higher) — includes LibreOffice Base & Report Builder.
   - [Download LibreOffice](https://www.libreoffice.org/download/download-libreoffice/)
2. **Java Runtime Environment (JRE)** (Required for embedded HSQLDB support):
   - **Windows/macOS:** [Adoptium Temurin / Oracle JRE](https://adoptium.net/)
   - **Linux (Ubuntu/Debian):** `sudo apt install default-jre libreoffice-base`
   - **Linux (Fedora/RHEL):** `sudo dnf install java-latest-openjdk libreoffice-base`
   - *Ensure JRE is enabled in LibreOffice:* `Tools` → `Options` → `LibreOffice` → `Advanced` → Check **"Use a Java runtime environment"**.

### Opening the Project
1. **Clone or Download** the repository to your local computer:
   ```bash
   git clone https://github.com/sharada-marasinghe/hostel-management-database-system.git
   cd hostel-management-database-system
   ```
2. Double-click **`Hostel_DB_01909.odb`** to open it directly in LibreOffice Base.
3. **Explore Components:**
   - **Tables:** Double-click `Student_Details_01909`, `Room_01909`, or `Reservation_Details_01909` to browse records.
   - **Forms:** Double-click `Reservation_Form_01909` to test record creation and saving.
   - **Queries:** Double-click `Reservation_Report_Query_01909` to execute the join query.
   - **Reports:** Double-click `Reservation_Report_01909` to view and print the generated report.

---

## 📤 GitHub Upload Guide

Follow these steps to initialize git and push your repository to GitHub:

```bash
# 1. Open your terminal in this project directory
cd /path/to/Student_Details_0123StudentID

# 2. Initialize a new Git repository
git init

# 3. Add all files to staging
git add .

# 4. Commit your files
git commit -m "feat: initial commit for Hostel Management Database System"

# 5. Rename default branch to main
git branch -M main

# 6. Add your GitHub remote URL
git remote add origin https://github.com/sharada-marasinghe/hostel-management-database-system.git

# 7. Push the code to GitHub
git push -u origin main
```

---

## 📁 Repository File Structure

```
├── Hostel_DB_01909.odb          # Main LibreOffice Base database file (Embedded HSQLDB)
├── Hostel_DB_01909.zip          # Compressed database backup archive
├── schema.sql                   # Standalone SQL script (DDL schemas, DML records, Queries)
├── .gitignore                   # Ignores LibreOffice temporary lock files (*.lck, .~lock*)
├── README.md                    # Comprehensive documentation and setup guide
└── screenshots/                 # UI screenshots and visual artifacts
    ├── database_tables.png      # Tables view in LibreOffice Base
    ├── form_design_view.png     # Form designer interface
    ├── query_design.png         # Query designer with SQL JOIN
    ├── reservation_form.png     # Interactive reservation form
    └── reservation_report.png   # Final formatted report
```

---

## 👨‍💻 Author

- **Author:** [Sharada Marasinghe](https://github.com/sharada-marasinghe)
- **Project:** Hostel Management Database System
- **Database Engine:** LibreOffice Base & Embedded HSQLDB
- **GitHub Repository:** [hostel-management-database-system](https://github.com/sharada-marasinghe/hostel-management-database-system)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE) — feel free to use and adapt it for learning and academic reference.
