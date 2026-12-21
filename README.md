# Zerodha Clone

A full-stack stock trading interface inspired by Zerodha Kite.

## Project Structure

- `frontend/` - Public React website
- `dashboard/` - Trading dashboard React application
- `backend/` - Express and MongoDB API

## Prerequisites

- Node.js
- npm
- A MongoDB Atlas or local MongoDB connection

## Installation

```bash
cd backend
npm install

cd ../frontend
npm install

cd ../dashboard
npm install
```

## Environment Configuration

Create `backend/.env` using `backend/.env.example`:

```env
MONGO_URL=mongodb+srv://<username>:<password>@<cluster>/<database>
PORT=3002
```

Never commit `.env` or database credentials.

## Running the Project

Start each application in a separate terminal.

### Backend

```bash
cd backend
npm start
```

The API runs on `http://localhost:3002`.

### Frontend

```bash
cd frontend
set PORT=3000
npm start
```

The public website runs on `http://localhost:3000`.

### Dashboard

```bash
cd dashboard
set PORT=3001
npm start
```

The dashboard runs on `http://localhost:3001`.

## API Endpoints

- `GET /allHoldings`
- `GET /allPositions`
- `POST /newOrder`
- `GET /addPositions`

## License

This project is for educational purposes.
