🏥 Clinic Booking System – MySQL Database Project

📌 Overview
This project implements a relational database for a Clinic Booking System using MySQL. It is designed to manage patients, doctors, appointments, prescriptions, and room assignments efficiently. The schema demonstrates key relational concepts including normalization, constraints, and relationship modeling.

🎯 Objectives
Design a real-world relational database

Apply SQL to create tables and enforce constraints

Model One-to-One, One-to-Many, and Many-to-Many relationships

Ensure data integrity and scalability

🗂️ Database Schema
1. Patients
Stores patient information.

patient_id (Primary Key)

first_name, last_name

date_of_birth

phone_number, email (Unique)

2. Doctors
Stores doctor details and specialties.

doctor_id (Primary Key)

first_name, last_name

specialty

phone_number, email (Unique)

3. Appointments
Links patients and doctors for scheduled visits.

appointment_id (Primary Key)

patient_id (Foreign Key → Patients)

doctor_id (Foreign Key → Doctors)

appointment_date

reason

Relationship: One-to-Many → A patient can have multiple appointments. One-to-Many → A doctor can attend multiple appointments.

4. Rooms
Defines clinic rooms used for consultations or examinations.

room_id (Primary Key)

room_number (Unique)

room_type

5. DoctorRoomAssignment
Tracks which doctors are assigned to which rooms.

doctor_id (Foreign Key → Doctors)

room_id (Foreign Key → Rooms)

assignment_date

Relationship: Many-to-Many → Doctors can use multiple rooms, and rooms can host multiple doctors.

6. Prescriptions
Stores medication details linked to appointments.

prescription_id (Primary Key)

appointment_id (Unique Foreign Key → Appointments)

medication, dosage, instructions

Relationship: One-to-One → Each appointment can have one prescription.

🧱 Constraints Used
PRIMARY KEY for unique identification

FOREIGN KEY for relational integrity

NOT NULL to enforce required fields

UNIQUE to prevent duplicate entries

📁 Deliverables
clinic_booking_system.sql containing:

CREATE DATABASE statement

CREATE TABLE statements

All relationship constraints

🚀 How to Use
Open MySQL Workbench or any MySQL client.

Run the .sql file to create the database and tables.

Use INSERT statements to populate data.

Perform queries to test relationships and constraints.