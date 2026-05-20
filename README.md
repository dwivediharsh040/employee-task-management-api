# Employee Task Management API

A secure REST API built using Node.js, Express.js, MongoDB, JWT Authentication, and bcrypt for employee task management.

## Features

- User Registration
- User Login
- JWT Authentication
- Password Hashing using bcrypt
- Create Task
- Get All Tasks
- Get Single Task
- Update Task
- Delete Task
- Protected Routes
- Invalid Token Handling
- Invalid Task ID Handling
- Unauthorized Access Protection
- Global Error Middleware

---

## Technologies Used

- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JWT (jsonwebtoken)
- bcryptjs
- Thunder Client / Postman

---

## Project Structure

```text
project/
├── config/
├── controllers/
├── middleware/
├── models/
├── routes/
├── utils/
├── app.js
├── server.js
├── package.json
├── .env.example
├── README.md
```

---

## Installation

### 1. Clone Repository

```bash
git clone your-repository-link
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create Environment File

Create `.env` file in root folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 4. Run Server

```bash
npm run dev
```

Server will run at:

```text
http://localhost:5000
```

---

## API Endpoints

### Authentication APIs

#### Register User
```http
POST /api/auth/register
```

Request Body:

```json
{
  "fullName": "Harsh Dwivedi",
  "email": "harsh@test.com",
  "password": "123456"
}
```

---

#### Login User
```http
POST /api/auth/login
```

Request Body:

```json
{
  "email": "harsh@test.com",
  "password": "123456"
}
```

---

### Task APIs (Protected)

#### Get All Tasks
```http
GET /api/tasks
```

#### Get Single Task
```http
GET /api/tasks/:id
```

#### Create Task
```http
POST /api/tasks
```

#### Update Task
```http
PUT /api/tasks/:id
```

#### Delete Task
```http
DELETE /api/tasks/:id
```

---

## Testing Performed

- User Registration Testing
- User Login Testing
- JWT Authentication Testing
- Invalid Token Testing
- Invalid Task ID Testing
- Task CRUD Testing
- Unauthorized Access Testing

---

## Author

Harsh Dwivedi
Node.js Internship Assignment Submission