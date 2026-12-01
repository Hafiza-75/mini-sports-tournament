# Mini Sports Tournament Management System

## Project Overview

A full-stack web application for managing cricket tournaments. Organizers can create and manage tournaments, while public visitors can view published tournaments.

## Technology Stack

**Frontend**
- React.js
- Vite
- CSS

**Backend**
- Node.js
- Express.js
- Prisma ORM
- JWT Authentication
- bcryptjs
- Zod Validation

**Database**
- MySQL

## Project Structure

```text
mini-sports-tournament/
├── frontend/
├── backend/
│   ├── prisma/
│   │   └── schema.prisma
│   └── src/
│       ├── config/
│       ├── controllers/
│       ├── middleware/
│       ├── routes/
│       ├── services/
│       └── validators/
├── docs/
├── .gitignore
└── README.md
```

## Features Implemented – Day 1

- React frontend setup
- Express backend setup
- MySQL database connection
- Prisma ORM configuration
- Database schema and initial migration
- User registration and login
- Password hashing using bcrypt
- JWT-based authentication
- Protected routes and role authorization
- Tournament creation
- Tournament listing
- Tournament details
- Tournament updating
- Tournament deletion
- Input validation and error handling
- Organizer ownership verification

## Database Models

1. User
2. Tournament
3. Team
4. Player
5. TournamentTeam
6. TournamentPlayer
7. Match
8. MatchResult
9. PlayerMatchStat

## Backend API Endpoints

### Authentication

| Method | Endpoint | Access |
|---|---|---|
| POST | /api/auth/register | Public |
| POST | /api/auth/login | Public |
| GET | /api/auth/profile | Authenticated |

### Tournaments

| Method | Endpoint | Access |
|---|---|---|
| POST | /api/tournaments | Organizer |
| GET | /api/tournaments | Public |
| GET | /api/tournaments/:id | Public |
| PUT | /api/tournaments/:id | Organizer/Owner |
| DELETE | /api/tournaments/:id | Organizer/Owner |

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd mini-sports-tournament
```

Install backend dependencies:

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder using `.env.example` as a reference.

Run migrations and generate Prisma Client:

```bash
npx prisma migrate dev
npx prisma generate
```

Start backend:

```bash
npm run dev
```

Install frontend dependencies:

```bash
cd ../frontend
npm install
```

Start frontend:

```bash
npm run dev
```

## Environment Variables

Configure these in `backend/.env`:

- DATABASE_URL
- JWT_SECRET
- JWT_EXPIRES_IN
- PORT
- NODE_ENV

Never commit your actual `.env` file.

## Testing

Authentication and tournament APIs were tested using Postman.

Frontend and backend were tested locally.

## Screenshots

<img width="947" height="437" alt="Screenshot 2026-12-01 183324" src="https://github.com/user-attachments/assets/ac7ae730-4ad7-4ada-bb3a-955b7308e45a" />

<img width="941" height="440" alt="Screenshot 2026-12-01 183310" src="https://github.com/user-attachments/assets/930bb506-68c3-4ca7-b02e-a4575232683b" />
<img width="932" height="440" alt="Screenshot 2026-12-01 183254" src="https://github.com/user-attachments/assets/084a8d40-e7de-4352-a028-3f22ada7eec9" />
<img width="950" height="427" alt="Screenshot 2026-12-01 183239" src="https://github.com/user-attachments/assets/9906a13c-0b6d-4e33-a7d6-cbb074ca857a" />
<img width="931" height="434" alt="Screenshot 2026-12-01 183214" src="https://github.com/user-attachments/assets/e245fb1f-2d51-487a-b5bf-5daf6978a722" />
<img width="783" height="440" alt="Screenshot 2026-12-01 183200" src="https://github.com/user-attachments/assets/b84f8b6c-a135-4f2c-876c-2e43e32b0e61" />
<img width="935" height="443" alt="Screenshot 2026-12-01 183135" src="https://github.com/user-attachments/assets/35d3b31d-3719-4a69-9bf9-029ab428f166" />

