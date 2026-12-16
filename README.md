# Restaurant Table Reservation and Order Management System

A full-stack web application where customers reserve tables and pre-order food online, and restaurant staff manage table allocation, kitchen orders, and analytics from one dashboard.

## Problem

Restaurants often take reservations by phone and pass orders around by hand. This causes:

1. Overlapping bookings on the same table, because there is no automatic conflict check.
2. Walk-in guests waiting without knowing which tables are free.
3. Front desk and kitchen working separately, so orders get delayed or lost.

## Features

- Online table reservation with automatic double-booking prevention
- Food pre-ordering linked to a reservation
- Real-time order sync between front desk and kitchen using WebSockets
- Staff dashboard for table allocation, kitchen orders, and reports
- Role-based access control with JWT authentication
- Reports built with MongoDB aggregation pipelines

## Architecture

Three-tier design:

- **Frontend:** React single-page app
- **Backend:** Express REST API following MVC (controllers, models, routes, auth middleware)
- **Database:** MongoDB Atlas

REST handles standard operations (CRUD). Socket.IO handles real-time kitchen updates: the server emits `order:new` and `order:statusUpdated` events and the Kitchen screen updates instantly. MongoDB is the source of truth, so if a socket disconnects the client re-fetches data on reconnect.

## How double booking is prevented

A new booking is rejected if another booking on the same table overlaps its time window:

```
existing.startTime < newEnd  AND  existing.endTime > newStart
```

The check runs against a compound index on `(tableNumber, startTime, endTime)`.

## Security

- Passwords hashed with bcrypt
- Stateless JWT authentication (payload carries `id`, `role`, `email`)
- Middleware chain: `protect` (verify token) then `authorize(...roles)` (check role)
- Ownership check before a user can cancel a booking
- Secrets stored in `.env`

## Why MongoDB

- Order items are naturally nested, so embedding avoids joins
- The schema changed during development (for example `imageUrl` and `paymentStatus`) without migrations
- Reports use aggregation pipelines

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Context API (auth), Axios (shared instance with token interceptor), protected routes |
| Backend | Node.js, Express.js, Socket.IO |
| Database | MongoDB Atlas |
| Auth | JWT, bcrypt |

## Getting Started

### Prerequisites

- Node.js 18 or above
- A MongoDB Atlas connection string
- Git

### Installation

```bash
git clone https://github.com/Azhagulakshmiohm/Restaurant-Management-System.git
cd Restaurant-Management-System
```

**Backend**

```bash
cd backend
npm install
```

Create a `.env` file:

```
PORT=5000
MONGO_URI=<your MongoDB Atlas connection string>
JWT_SECRET=<a long random string>
```

```bash
npm start
```

**Frontend**

```bash
cd frontend
npm install
npm start
```

## Project Structure

```
backend/
  controllers/   (5)
  models/        (4)
  routes/        (5)
  middleware/    (auth)
frontend/
  src/
```

## Author

**Azhagulakshmi OHM**
[LinkedIn](https://www.linkedin.com/in/azhagulakshmi-ohm-a0327832a) | [GitHub](https://github.com/Azhagulakshmiohm)
