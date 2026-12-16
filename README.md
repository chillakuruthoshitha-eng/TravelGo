<<<<<<< HEAD
# TravelGo – All-in-One Travel Booking Platform

A starter full-stack travel booking demo inspired by the supplied reference image.

## Stack
- Frontend: React, Vite, React Router, HTML5, CSS3, JavaScript
- Backend: Python, Flask REST API
- Data: In-memory mock data (resets when the backend restarts)
- No database or real payment/travel-provider integration yet.

## Requirements
- Python 3.10+
- Node.js 18+ and npm

## Run the backend
```bash
cd backend
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
python app.py
```
Backend: http://localhost:5000
Health check: http://localhost:5000/api/health

## Run the frontend (new terminal)
```bash
cd frontend
npm install
npm run dev
```
Frontend: http://localhost:5173

## Demo behaviour
- Register/login uses a demo in-memory user store. Passwords are not persisted.
- Search endpoints return sample inventory.
- Booking creation/cancellation uses in-memory data and resets on restart.
- Payment is simulated; no money is charged and no real reservation is made.
- Use the demo account: `demo@travelgo.test` / `TravelGo123!`

## Main API endpoints
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `GET /api/flights`, `GET /api/buses`, `GET /api/trains`, `GET /api/hotels`
- `GET /api/buses/:id/seats` and `GET /api/trains/:id/berths`
- `GET /api/hotels/:id`
- `POST /api/bookings`
- `GET /api/bookings/my`
- `GET /api/bookings/:id`
- `PATCH /api/bookings/:id/cancel`

## Notes
This is an initial runnable foundation. Before production, add a persistent database, secure production authentication, real inventory/provider APIs, payment gateway verification, rate limiting, logging, tests, and deployment configuration.
=======
# TravelGo
TravelBookingPlatform
>>>>>>> 60b76e1d08535690c288e9b5df0235ce9968a6e8
