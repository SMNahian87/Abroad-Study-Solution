# Abroad Study Solution — Study Abroad Management System

**Abroad Study Solution** is a desktop management application built with **C# (.NET Framework WinForms)**, **Guna UI2**, and **Microsoft SQL Server**. It streamlines international university admissions by connecting **Students**, **University Representatives (UR)**, and **System Administrators** through dedicated role-based portals.

---

## Key Features & Role-Based Portals

* **Authentication & Account Recovery (`Log_In_Form`, `Forget_Password`, `ValidationClass`):**
  * Centralized login routing users to their respective dashboards based on role permissions, paired with input validation and password recovery workflows.
* **Student Portal (`Dashboard`, `User_Student`, `Student_Course_Detail`, `Student_Application_Status`):**
  * Self-registration (`Studen_REG_Form`), profile management, browsing international university courses and admission requirements, submitting applications, and tracking real-time application statuses.
* **University Representative Portal (`UR/` Module):**
  * Dedicated representative registration (`UR_REG_Formcs`) and dashboard (`UniversityRepresentative`).
  * Full course lifecycle management (`AddNewCourseControl`, `CourseDetailsControl`, `FormCourseUpdate`).
  * Applicant review workflow (`ApplicationControl`, `FormStudentDetails`) to inspect student profiles and process admission decisions.
* **Administrator Panel (`Admin Pannel`, `Admin Management`, `User Management`, `UR Management`, `Access_Management`):**
  * System-wide oversight for managing student accounts, university representatives, administrative staff (`Admin_REG_Form`), and role-based access permissions.

---

## System Workflow

### End-to-End Application Lifecycle

```mermaid
flowchart TD
    A[Launch Application: Log_In_Form] --> B{User Account?}
    B -->|New User| C[Role-Based Registration: Student / UR / Admin]
    B -->|Existing User| D[Credential & Role Verification]
    C --> D
    D -->|Student| E[Browse University Courses & Details]
    D -->|University Representative| F[Publish & Update Courses]
    D -->|Administrator| G[Manage Users, URs & Access Controls]
    E --> H[Submit Course Application]
    F --> H
    H --> I[UR Reviews Student Details & Application]
    I --> J[Update Admission Decision]
    J --> K[Student Tracks Status in Dashboard]
```

### Step-by-Step Workflow
1. **Onboarding & Authentication:** Users register via their role-specific registration forms (`Studen_REG_Form`, `UR_REG_Formcs`, or `Admin_REG_Form`) and sign in through `Log_In_Form`.
2. **Course Publishing (University Representative):** Verified University Representatives add and maintain course listings (`AddNewCourseControl`, `FormCourseUpdate`) backed by SQL Server persistence (`DataAccess.cs`).
3. **Course Discovery & Application (Student):** Students explore available courses (`Student_Course_Detail`), submit applications, and monitor review progress (`Student_Application_Status`).
4. **Application Evaluation (University Representative):** Representatives inspect applicant records (`FormStudentDetails`) and update application statuses (`ApplicationControl`).
5. **Governance & Access Control (Admin):** Administrators oversee platform users, representative approvals, and module access (`Access_Management`).

---

## Tech Stack

* **Language & Runtime:** C# (.NET Framework 4.7.2)
* **UI Framework:** Windows Forms (WinForms), Guna UI2 (`Guna.UI2.WinForms`)
* **Database:** Microsoft SQL Server (`.bacpac` schema & data package included)
* **IDE:** Visual Studio (`Study Abroad Management.sln`)

---

## Project Structure

```text
Study-Abroad-Management-final/
├── Project(Database).bacpac                # SQL Server database backup (schema & tables)
├── Study Abroad Management.sln             # Visual Studio solution file
└── Study Abroad Management/
    ├── UR/                                 # University Representative user controls & data access
    │   ├── AddNewCourseControl.cs          # Add new university courses
    │   ├── ApplicationControl.cs           # Review & manage incoming student applications
    │   ├── CourseDetailsControl.cs         # View & manage listed courses
    │   ├── DataAccess.cs                   # SQL Server database connection & query helper
    │   ├── FormCourseUpdate.cs             # Edit existing course information
    │   ├── FormStudentDetails.cs           # Inspect applicant academic/profile details
    │   └── UniversityRepresentative.cs     # Main UR dashboard container
    ├── Admin Pannel.cs                     # Main Administrator dashboard
    ├── Admin Management.cs                 # Admin account controls
    ├── User Management.cs                  # Student user administration
    ├── UR Management.cs                    # University Representative administration
    ├── Access_Management.cs                # Role & system access permissions
    ├── Dashboard.cs                        # Student home dashboard
    ├── User_Student.cs                     # Student profile & portal controls
    ├── Student_Course_Detail.cs            # Course browsing & details view
    ├── Student_Application_Status.cs       # Application status tracker
    ├── Log_In_Form.cs                      # Entry point authentication form
    ├── Forget_Password.cs                  # Password recovery form
    ├── GlobalData.cs                       # Session state & shared user context
    ├── ValidationClass.cs                  # Form input validation helpers
    ├── App.config                          # Application & database configuration
    └── Program.cs                          # Main application entry point
```

---

## Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/SMNahian87/Abroad-Study-Solution.git](https://github.com/SMNahian87/Abroad-Study-Solution.git)
cd Abroad-Study-Solution
```

### 2. Restore the SQL Server Database
1. Open **SQL Server Management Studio (SSMS)** and connect to your local SQL Server instance.
2. Right-click **Databases** → select **Import Data-tier Application...**
3. Browse and select `Project(Database).bacpac` from the repository root and complete the import wizard.

### 3. Configure Connection String & Run
1. Open `Study Abroad Management.sln` in **Visual Studio**.
2. Update the SQL Server connection string in `Study Abroad Management/App.config` and `Study Abroad Management/UR/DataAccess.cs` to match your local SQL Server instance name.
3. Restore NuGet packages (`Guna.UI2.WinForms`) if prompted, then press **F5** (or click **Start**) to build and run the application.
