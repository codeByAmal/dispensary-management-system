# 🏥 Dispensary Management System

A full-stack web application built with **Python and Django** to digitize and streamline dispensary operations—connecting **Admins, Doctors, Patients, and Diagnostic Labs** on a single platform to manage appointments, digital prescriptions, lab test reports, and patient support.

---

## ✨ Key Features & User Roles

### 🔐 Role-Based Authentication (`tbl_login`)
* Multi-user login system supporting distinct workflows and approval statuses for **Admin**, **Doctor**, **Patient**, and **Lab** accounts.

### 👨‍💼 Admin Module
* **Account Verification:** Approve or manage registered Doctors, Patients, and Diagnostic Labs.
* **Master Data Management:** Configure medical specialities (`tbl_medical_speciality`), insurance providers (`tbl_insurance`), and location hierarchies (States & Districts).
* **Support & Quality Control:** Review and respond to user complaints (`tbl_complaint`) and feedback (`tbl_feedback`).

### 🩺 Doctor Module
* **Profile Management:** Maintain qualifications, medical speciality, contact details, and profile photo (`tbl_doctor`).
* **Appointment Management:** View scheduled patient appointments (`tbl_appointment`) and update consultation statuses (*Not Consulted* → *Consulted*).
* **Digital Prescriptions:** Record patient symptoms, prescribed medicines, dosage/uses, and clinical notes linked directly to each appointment (`tbl_prescription`).
* **Diagnostic Requests:** Recommend lab tests during consultations and review uploaded test results.

### 🧪 Diagnostic Lab Module
* **Test Catalog Management:** Define and manage available diagnostic test types (`tbl_lab_test_type`).
* **Report Processing:** View ordered lab tests (`tbl_lab_test`), update test status (*Result is not Prepared* → *Completed*), and upload results and clinical descriptions.

### 🧑‍🤝‍🧑 Patient Module
* **Registration & Profile:** Self-register with demographic and location details (`tbl_patient`).
* **Appointment Booking:** Search doctors by medical speciality and schedule consultations.
* **Medical Records Access:** View past prescriptions, medicine usage instructions, and diagnostic lab test results.
* **Insurance & Support:** Browse supported insurance providers and submit feedback or complaints with admin replies.

---

## 🛠️ Tech Stack
* **Backend Framework:** Python, Django
* **Frontend:** HTML5, CSS3, Bootstrap, JavaScript (Django Templates)
* **Database:** MySQL / SQLite (Django ORM)

---

## 🗄️ Database Architecture

The application uses a relational database structure consisting of **14 core tables**:

| Table Name | Model | Purpose |
| :--- | :--- | :--- |
| `tbl_login` | `Login` | Stores credentials, `Usertype` (Admin/Doctor/Patient/Lab), and account `status` |
| `tbl_patient` | `Patients` | Patient demographics, DOB, address, and location mapping |
| `tbl_doctor` | `Doctor` | Doctor profiles, qualifications, photos, and speciality links |
| `tbl_lab` | `Lab` | Diagnostic laboratory profiles and contact information |
| `tbl_medical_speciality` | `MedicalSpeciality` | Master list of medical departments/specialities |
| `tbl_appointment` | `Appointment` | Links patients and doctors with appointment dates and consultation status |
| `tbl_prescription` | `prescription` | Stores symptoms, prescribed medicines, usage instructions, and notes |
| `tbl_lab_test_type` | `lab_test_type` | Catalog of diagnostic tests offered by registered labs |
| `tbl_lab_test` | `lab_test` | Tracks ordered tests per appointment, result status, and diagnostic findings |
| `tbl_insurance` | `Insurance` | Supported health insurance companies and plan descriptions |
| `tbl_complaint` | `Complaint` | User-submitted complaints and admin resolution replies |
| `tbl_feedback` | `Feedback` | User feedback and administrative responses |
| `tbl_state` / `tbl_district` | `State` / `District` | Geographic master tables for address normalization |

---

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com[your-repo-name].git
   cd [your-repo-name]
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Django and database dependencies:**
   ```bash
   pip install django mysqlclient
   ```
   *(Note: If using SQLite, only `pip install django` is needed.)*

4. **Configure the database & run migrations:**
   * Update `DATABASES` in `settings.py` with your database credentials (if using MySQL).
   * Apply migrations:
     ```bash
     python manage.py makemigrations
     python manage.py migrate
     ```

5. **Start the development server:**
   ```bash
   python manage.py runserver
   ```
   Open your browser and go to `http://127.0.0`.

---


* GitHub: [@codeByAmal](https://github.com)
* LinkedIn: [Amal Aravind](https://linkedin.com)
