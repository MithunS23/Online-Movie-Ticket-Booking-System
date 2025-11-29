# Online Movie Ticket Booking System

## Project Overview
This is a full-stack Online Movie Ticket Booking System inspired by BookMyShow.  
Users can select their city, view movies, check showtimes, choose seats, make bookings, and cancel bookings.  
The system integrates React (frontend), Node.js/Express (backend), and MySQL (DBMS).

---

## Features

### User Features
- User Registration and Login  
- City Selection  
- Movie Listing by City  
- Show and Theatre Listing  
- Real-Time Seat Selection  
- Secure Ticket Booking  
- Payment Simulation  
- View My Bookings  
- Cancel Bookings  

### Database Features
- Normalized Database (3NF)  
- ShowSeat Model for per-show seat availability  
- SQL Triggers  
- Stored Procedures  
- Stored Functions  
- SQL Transactions with row-level locking (`FOR UPDATE`)  

---

## Tech Stack

### Frontend
- React.js  
- React Router  
- Axios  
- Context API  

### Backend
- Node.js  
- Express.js  
- MySQL2  
- JSON Web Token Authentication  

### Database
- MySQL  
- Triggers  
- Stored Procedures  
- Stored Functions  

---

## Project Structure

```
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
```

---

## Database Design

### Entities
- City  
- Theatre  
- Screen  
- Seat  
- Movie  
- ShowTable  
- ShowSeat  
- User  
- Booking  
- BookingSeat  
- Payment  

### Relationships
- City → Theatre (1:M)  
- Theatre → Screen (1:M)  
- Screen → Seat (1:M)  
- Movie → ShowTable (1:M)  
- ShowTable → ShowSeat (1:M)  
- User → Booking (1:M)  
- Booking → Payment (1:1)  
- Booking → BookingSeat (1:M)  

---

## How to Run the Project

### Backend Setup

```
cd backend
npm install
node server.js
```

Create `.env`:

```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=bookmyshow_db
JWT_SECRET=your_secret_key
```

---

### Frontend Setup

```
cd frontend
npm install
npm start
```

Runs at:  
http://localhost:3000

---

### Database Setup

1. Create database:
```
CREATE DATABASE bookmyshow_db;
```

2. Import SQL files:
```
database/schema.sql
database/sample_data.sql
database/triggers_procedures_functions.sql
```

---

## DBMS Components

### Stored Procedures
- proc_create_booking  
- proc_assign_seats  
- proc_cancel_booking  
- proc_get_available_seats  

### Triggers
- trg_after_payment  
- trg_after_bookingSeat  

### Functions
- func_show_price  
- func_seat_count  
- func_available_seat_count  

---

## API Endpoints

### User
- POST /api/users/register  
- POST /api/users/login  

### Movies
- GET /api/movies/:city_id  

### Shows
- GET /api/shows/:movie_id  

### Seats
- GET /api/seats/:show_id  

### Booking
- POST /api/bookings  
- GET /api/bookings/user/:id  
- POST /api/bookings/:booking_id/cancel  

### Payment
- POST /api/payment  

---

## Results
- Real-time seat availability  
- Zero double booking  
- Automatic trigger-based updates  
- Smooth frontend-backend integration  
- Robust cancellation logic  

---

## Future Enhancements
- Real Payment Gateway Integration  
- QR Code Ticket Generation  
- Email/SMS Notifications  
- Admin Dashboard  
- Movie Recommendations  
- Dynamic Pricing Algorithms    

---

## GitHub Repository
https://github.com/MithunS23/Online-Movie-Ticket-Booking-System
