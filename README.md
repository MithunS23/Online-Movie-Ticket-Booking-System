🎬 Online Movie Ticket Booking System

A full-stack DBMS project inspired by BookMyShow, built using React.js, Node.js, and MySQL, with complete implementation of database Triggers, Stored Procedures, Stored Functions, and Transactions.

📌 Project Overview

The Online Movie Ticket Booking System provides a seamless platform for users to:

Select a city

Browse movies available in that city

View theatres and shows

Pick seats using a real-time seat grid

Book tickets securely

Make simulated payments

View and cancel bookings

This system demonstrates a complete end-to-end integration of frontend, backend, and database layers, with strong usage of DBMS concepts.

⭐ Features
🎟 User Features

User Registration & Login

City Selection

Movie Listing

Theatre & Show Listing

Seat Selection (Live Availability)

Seat Locking (Race-condition safe)

Payment Simulation

View My Bookings

Booking Cancellation

🛠 Database (DBMS) Features

Normalized database (3NF)

ShowSeat table for seat availability per show

Triggers

Auto-confirm booking after payment

Auto-book seats after assignment

Stored Procedures

Create booking

Assign seats

Cancel booking

Fetch available seats

Stored Functions

Show price

Total seats

Available seats

Transactions with ROW LOCKING (FOR UPDATE) to prevent double booking

🧱 Tech Stack
Frontend

React.js

React Router

Axios

Context API

Backend

Node.js

Express.js

JWT Authentication

MySQL2

Database

MySQL

Triggers & Stored Procedures

Functions

Transactions

📂 Project Structure
Online-Movie-Ticket-Booking-System/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── models/
│   ├── config/
│   ├── server.js
│   ├── package.json
│
├── database/
│   ├── schema.sql
│   ├── sample_data.sql
│   ├── triggers_procedures_functions.sql
│
└── README.md

🗄 Database Design
✔ ER Model Entities

City

Theatre

Screen

Seat

Movie

ShowTable

ShowSeat

User

Booking

BookingSeat

Payment

✔ Relationships (Summary)

City → Theatre

Theatre → Screen

Screen → Seat

Movie → Shows

Show → ShowSeat

User → Booking

Booking → Payment

Booking → BookingSeat

🚀 How to Run the Project
🔧 Backend Setup
cd backend
npm install
npm start


Create .env:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=bookmyshow_db
JWT_SECRET=your_secret_key

🎨 Frontend Setup
cd frontend
npm install
npm start


Runs at: http://localhost:3000

🗄 Database Setup

Open MySQL Workbench

Create DB:

CREATE DATABASE bookmyshow_db;


Import in order:

database/schema.sql
database/sample_data.sql
database/triggers_procedures_functions.sql

📌 DBMS Components
🟦 Stored Procedures

proc_create_booking

proc_assign_seats

proc_cancel_booking

proc_get_available_seats

🟧 Triggers

trg_after_payment

trg_after_bookingSeat

🟩 Functions

func_show_price

func_seat_count

func_available_seat_count

📡 API Endpoints
👤 User

POST /api/users/register

POST /api/users/login

🎬 Movies

GET /api/movies/:city_id

🎞 Shows

GET /api/shows/:movie_id

🪑 Seats

GET /api/seats/:show_id

🎟 Booking

POST /api/bookings

GET /api/bookings/user/:id

POST /api/bookings/:booking_id/cancel

💳 Payment

POST /api/payment

📊 Results

Seat booking works with no conflicts

SQL triggers automate seat status and booking confirmation

Cancellation properly frees seats

Frontend and backend integration smooth

Real-time show seat updates work without errors

🔮 Future Enhancements

Real Payment Gateway (Razorpay/Stripe)

QR Ticket Generation

Email/SMS Notifications

Admin Panel

Movie Recommendations

Show-based dynamic pricing

👨‍💻 Author

Mithun Prasad
PES University
DBMS Laboratory Project
