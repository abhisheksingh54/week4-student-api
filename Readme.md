# Student Management REST API

## Project Overview
A REST API built using Node.js and Express.js to perform CRUD (Create, Read, Update, Delete) operations on student records.

## Technologies Used
- Node.js
- Express.js
- JavaScript
- Postman

## Features
- Get all students
- Get student by ID
- Create a new student
- Update student details
- Delete a student

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/students | Get all students |
| GET | /api/students/:id | Get student by ID |
| POST | /api/students | Create student |
| PUT | /api/students/:id | Update student |
| DELETE | /api/students/:id | Delete student |

## Installation

1. Clone the repository.
2. Install dependencies:

   npm install

3. Start the development server:

   npm run dev

4. Open the API:

   http://localhost:5000/api/students

## Testing
All five API endpoints are tested using Postman.

The Postman collection is included in this repository.

## Note
This project uses an in-memory array for storing student records. Data resets when the server restarts.

## Author
Abhishek