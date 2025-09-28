# School Management API

A RESTful API built with Node.js, Express, and MongoDB for managing schools and students.

## Features

- **Schools Management**: CRUD operations for schools
- **Students Management**: CRUD operations for students
- **Student-School Relationships**: Add/remove students from schools
- **Data Validation**: Comprehensive input validation
- **Error Handling**: Proper error responses and status codes

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (running locally or MongoDB Atlas)
- npm or yarn

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   - Copy `.env` file and update MongoDB connection string if needed
   - Default MongoDB URI: `mongodb://localhost:27017/school_management_db`

4. Start MongoDB (if running locally):
   ```bash
   # macOS with Homebrew
   brew services start mongodb-community
   
   # Or start manually
   mongod
   ```

5. Run the application:
   ```bash
   # Development mode with auto-restart
   npm run dev
   
   # Production mode
   npm start
   ```

The API will be available at `http://localhost:3000`

## API Endpoints

### Health Check
- `GET /api/health` - Check API status

### Schools
- `GET /api/schools` - Get all schools
- `GET /api/schools/:id` - Get a specific school
- `POST /api/schools` - Create a new school
- `PUT /api/schools/:id` - Update a school
- `DELETE /api/schools/:id` - Delete a school
- `GET /api/schools/:id/students` - Get all students in a school

### Students
- `GET /api/students` - Get all students (with optional filters: school, grade, isActive)
- `GET /api/students/:id` - Get a specific student
- `POST /api/students` - Create a new student
- `PUT /api/students/:id` - Update a student
- `DELETE /api/students/:id` - Delete a student
- `PATCH /api/students/:id/enroll` - Enroll student in a school
- `PATCH /api/students/:id/unenroll` - Unenroll student from school

## Data Models

### School
```json
{
  "name": "string (required)",
  "address": "string (required)",
  "phone": "string (required)",
  "email": "string (required, unique)",
  "establishedYear": "number (required)",
  "principal": "string (optional)",
  "students": ["array of student IDs"]
}
```

### Student
```json
{
  "firstName": "string (required)",
  "lastName": "string (required)",
  "email": "string (required, unique)",
  "phone": "string (optional)",
  "dateOfBirth": "date (required)",
  "grade": "string (required, enum: 1st-12th)",
  "school": "school ID (optional)",
  "address": {
    "street": "string (optional)",
    "city": "string (optional)",
    "state": "string (optional)",
    "zipCode": "string (optional)"
  },
  "parentInfo": {
    "parentName": "string (optional)",
    "parentPhone": "string (optional)",
    "parentEmail": "string (optional)"
  },
  "isActive": "boolean (default: true)"
}
```

## Example Usage

### Create a School
```bash
curl -X POST http://localhost:3000/api/schools \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Lincoln High School",
    "address": "123 Education St, Learning City, LC 12345",
    "phone": "+1-555-0123",
    "email": "info@lincolnhigh.edu",
    "establishedYear": 1950,
    "principal": "Dr. Jane Smith"
  }'
```

### Create a Student
```bash
curl -X POST http://localhost:3000/api/students \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@email.com",
    "phone": "+1-555-0456",
    "dateOfBirth": "2005-03-15",
    "grade": "10th",
    "address": {
      "street": "456 Student Ave",
      "city": "Learning City",
      "state": "LC",
      "zipCode": "12345"
    }
  }'
```

### Enroll Student in School
```bash
curl -X PATCH http://localhost:3000/api/students/STUDENT_ID/enroll \
  -H "Content-Type: application/json" \
  -d '{
    "schoolId": "SCHOOL_ID"
  }'
```

## Environment Variables

- `PORT`: Server port (default: 3000)
- `MONGODB_URI`: MongoDB connection string
- `NODE_ENV`: Environment (development/production)

## Database

The application uses MongoDB with the following collections:
- `schools`: School documents
- `students`: Student documents

The database name is `school_management_db` by default.
