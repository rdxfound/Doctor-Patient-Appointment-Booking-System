# 🩺 Doctor Patient Appointment Booking System

A desktop-based **Doctor Patient Appointment Booking System** developed using **Java Swing**, **JDBC**, and **MySQL**. The application provides a user-friendly interface for managing patients, scheduling doctor appointments, and generating appointment bills. It is designed to simplify healthcare management by automating essential hospital workflows.

---

## 📖 Overview

The system enables users to register and log in securely, manage patient records, browse doctors by specialization, book appointments, and generate bills. It demonstrates the practical implementation of **Object-Oriented Programming (OOP)**, **Java Swing GUI Development**, **JDBC**, and **MySQL Database Management**.

---

## ✨ Features

### 🔐 User Authentication
- User Registration
- User Login
- Secure credential verification using MySQL

### 👤 Patient Management
- Add new patients
- View patient records
- Delete patient records
- Store patient details including:
  - Name
  - Age
  - Gender
  - Blood Group
  - Address
  - Phone Number
  - Aadhaar Number

### 👨‍⚕️ Doctor Management
- Browse doctors by specialization
- View doctor profile
- Doctor details include:
  - Qualification
  - Experience
  - Languages
  - Registration Number
  - Consultation Fee
  - Availability
  - Location

### 📅 Appointment Booking
- Search patient using Aadhaar Number
- Select medical department
- Choose doctor
- Select appointment day
- Select available time slot
- Confirm appointment booking

### 💳 Bill Generation
- Generate appointment bill
- Display patient information
- Display doctor details
- Calculate total consultation charges
- Delete booked appointments if required

---

## 🏥 Medical Departments

- ❤️ Cardiology
- 🧠 Neurology
- 👩 Gynecology
- 🩺 Urology
- 🍽️ Gastroenterology
- 🫘 Nephrology
- 🧴 Dermatology
- 🦴 Orthopedics
- 🧠 Neurosurgery
- 🫁 Pulmonology
- 🦷 Dentistry
- 👂 ENT

---

## 🛠️ Tech Stack

| Technology | Usage |
|------------|-------|
| Java | Core Programming |
| Java Swing | Desktop GUI |
| JDBC | Database Connectivity |
| MySQL | Database |
| AWT | GUI Components |
| OOP | Application Design |

---

## 🗄️ Database

The application uses **MySQL** as the backend database.

### Tables
- User
- Patient
- Doctor
- Booking

---

## 🚀 Project Workflow

```
User Login / Register
          │
          ▼
      Dashboard
          │
 ┌────────┼────────┐
 │        │        │
 ▼        ▼        ▼
Patient Appointment Billing
Management Booking
          │
          ▼
Select Department
          │
          ▼
Select Doctor
          │
          ▼
Choose Time Slot
          │
          ▼
Confirm Appointment
          │
          ▼
Generate Bill
```

---

## 📷 Screenshots

Add your project screenshots here.

- Login Page
- Registration Page
- Dashboard
- Patient Management
- Doctor Selection
- Appointment Booking
- Bill Generation

---

## 📂 Project Structure

```
Doctor-Patient-Appointment-Booking-System
│
├── src/
├── images/
├── database/
├── README.md
└── LICENSE
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Doctor-Patient-Appointment-Booking-System.git
```

### 2. Open the Project

Import the project into:
- IntelliJ IDEA
- Eclipse
- NetBeans

### 3. Configure MySQL

Update the database credentials in the source code:

```java
private static final String url = "jdbc:mysql://localhost:3306/your_database";
private static final String username = "root";
private static final String password = "your_password";
```

### 4. Run the Application

Execute:

```
First.java
```

---

## 💡 Future Enhancements

- Admin Dashboard
- Doctor Login Portal
- Online Payment Integration
- Email Notifications
- PDF Bill Generation
- Appointment History
- Search & Filter Doctors
- Password Encryption
- Role-Based Authentication
- Cloud Database Integration

---

## 📚 Learning Outcomes

This project demonstrates:

- Java Swing GUI Development
- JDBC Connectivity
- CRUD Operations
- Event Handling
- Object-Oriented Programming
- MySQL Database Design
- Desktop Application Development

---

## 👨‍💻 Author

**Rajesh Deshwar**

**B.Tech – Computer Science & Engineering**

Java Developer | Full Stack Development Enthusiast

---

## 📄 License

This project is licensed under the **MIT License**.

---

⭐ If you found this project helpful, consider giving it a **Star** on GitHub!
