# Doctor Appointment System
A full stack college mini-project built with React + Spring Boot.

---

## Folder Structure

```
doctorsystem/
├── backend/
│   ├── pom.xml
│   └── src/main/java/com/doctorsystem/
│       ├── DoctorSystemApplication.java
│       ├── DataInitializer.java
│       ├── entity/
│       │   ├── User.java
│       │   ├── Doctor.java
│       │   └── Appointment.java
│       ├── repository/
│       │   ├── UserRepository.java
│       │   ├── DoctorRepository.java
│       │   └── AppointmentRepository.java
│       ├── dto/
│       │   ├── RegisterRequest.java
│       │   ├── LoginRequest.java
│       │   ├── AuthResponse.java
│       │   ├── DoctorRequest.java
│       │   └── AppointmentRequest.java
│       ├── service/
│       │   ├── AuthService.java
│       │   ├── DoctorService.java
│       │   └── AppointmentService.java
│       ├── controller/
│       │   ├── AuthController.java
│       │   ├── DoctorController.java
│       │   └── AppointmentController.java
│       └── security/
│           ├── JwtUtil.java
│           ├── JwtFilter.java
│           └── SecurityConfig.java
│
├── frontend/
│   └── src/
│       ├── api.js
│       ├── App.jsx
│       ├── main.jsx
│       ├── components/
│       │   └── Navbar.jsx
│       └── pages/
│           ├── Home.jsx
│           ├── Login.jsx
│           ├── Register.jsx
│           ├── DoctorsList.jsx
│           ├── PatientDashboard.jsx
│           ├── BookAppointment.jsx
│           ├── AppointmentHistory.jsx
│           ├── DoctorDashboard.jsx
│           └── AdminDashboard.jsx
│
├── setup.sql
└── README.md
```

---

## Tech Stack
- **Frontend**: React (Vite), React Router, Axios, Bootstrap 5
- **Backend**: Spring Boot, Spring Data JPA, Spring Security, JWT
- **Database**: PostgreSQL

---

## How to Run

### Step 1: Database Setup
1. Open pgAdmin or psql
2. Create a database called `doctorsystem`
   ```sql
   CREATE DATABASE doctorsystem;
   ```
3. Tables will be auto-created by Spring Boot on startup

### Step 2: Run Backend
```bash
cd backend
mvn spring-boot:run
```
Backend runs on: http://localhost:8080

### Step 3: Run Frontend
```bash
cd frontend
npm install
npm run dev
```
Frontend runs on: http://localhost:5173

---

## Sample Login Credentials

| Role    | Email                    | Password   |
|---------|--------------------------|------------|
| Admin   | admin@hospital.com       | admin123   |
| Doctor  | dr.john@hospital.com     | doctor123  |
| Doctor  | dr.sarah@hospital.com    | doctor123  |
| Patient | Register from /register  | your choice|

---

## API Endpoints

### Auth
| Method | Endpoint            | Description       |
|--------|---------------------|-------------------|
| POST   | /api/auth/register  | Patient register  |
| POST   | /api/auth/login     | Login (all roles) |

### Doctors
| Method | Endpoint                | Access  | Description     |
|--------|-------------------------|---------|-----------------|
| GET    | /api/doctors            | Public  | List all doctors|
| POST   | /api/admin/doctors      | Admin   | Add doctor      |
| PUT    | /api/admin/doctors/{id} | Admin   | Update doctor   |
| DELETE | /api/admin/doctors/{id} | Admin   | Delete doctor   |

### Appointments
| Method | Endpoint                              | Access  | Description             |
|--------|---------------------------------------|---------|-------------------------|
| POST   | /api/patient/appointments             | Patient | Book appointment        |
| GET    | /api/patient/appointments             | Patient | My appointments         |
| PUT    | /api/patient/appointments/{id}/cancel | Patient | Cancel appointment      |
| GET    | /api/doctor/appointments              | Doctor  | Doctor's appointments   |
| PUT    | /api/doctor/appointments/{id}/status  | Doctor  | Approve/Reject          |
| GET    | /api/admin/appointments               | Admin   | All appointments        |

---

## Features

### Patient
- Register and login
- View all available doctors
- Book appointment with a doctor
- View appointment history with status
- Cancel pending appointments

### Doctor
- Login
- View all appointments from patients
- Approve or Reject pending appointments

### Admin
- Login
- Add, update, delete doctors
- View all appointments across the system
