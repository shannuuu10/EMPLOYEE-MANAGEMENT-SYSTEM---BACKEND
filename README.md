# Employee Management System Backend

REST API for managing employee records with JWT authentication, built with Node.js, Express, and MongoDB.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file from `.env.example` and configure your environment variables:
   ```env
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/employee_management
   JWT_SECRET=your_jwt_secret_key
   ```

3. Start the server:
   ```bash
   npm start
   ```

## API Endpoints

### Health Check
- `GET /` — Returns `{ "status": "Employee Management API is running" }`

### Authentication
- `POST /api/auth/register` — Register a new user (`name`, `email`, `password`) and return a JWT token
- `POST /api/auth/login` — Login with `email` and `password` and return a JWT token

### Employees (Protected — requires `Authorization: Bearer <token>`)
- `POST /api/employees` — Create a new employee (`employeeId`, `name`, `email`, `role`, `department`, `salary`, `joiningDate`)
- `GET /api/employees` — Get all employees (supports optional `?role=` and `?department=` filters)
- `GET /api/employees/:id` — Get a single employee by MongoDB `_id`
- `PUT /api/employees/:id` — Update employee details
- `DELETE /api/employees/:id` — Delete an employee record
