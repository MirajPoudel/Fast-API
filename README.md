# Student Management API – FastAPI

A RESTful API for managing student records, built using FastAPI, PostgreSQL, SQLAlchemy, and Pydantic.

This project was built while learning FastAPI from **Instructor: Tanishq Vyas**. The main objective of this project is to understand backend development, database integration, data validation, and REST API operations through practical implementation.

## 🚀 Features

- Create new student records
- Retrieve individual student details
- Retrieve all student records
- Update existing student information
- Delete student records
- Filter students by course
- Sort students by marks, age, or name
- Pagination for student records
- Automatic grade calculation
- Email validation
- Duplicate student ID and email handling
- Automatic Swagger API documentation
- PostgreSQL database integration
- Environment variable management

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| FastAPI | Backend framework |
| PostgreSQL | Relational database |
| SQLAlchemy | Object Relational Mapping (ORM) |
| Pydantic | Data validation and serialization |
| Uvicorn | ASGI server |
| Python-dotenv | Environment variable management |

## 📂 Project Architecture

```text
Client / Swagger UI
        ↓
     FastAPI
        ↓
 Pydantic Validation
        ↓
    SQLAlchemy
        ↓
   PostgreSQL
```

## 📚 Concepts Covered

- FastAPI fundamentals
- REST API architecture
- HTTP methods and status codes
- Path parameters
- Query parameters
- Request and response models
- Pydantic schemas
- Field validation
- Custom field validators
- Computed fields
- SQLAlchemy ORM
- Database engines and sessions
- Declarative Base
- Dependency injection
- Database transactions
- Exception handling
- CORS middleware
- Filtering, sorting, and pagination

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/student/{student_id}` | Get a single student |
| POST | `/CreateStudent` | Create a student |
| PUT | `/UpdateStudent/{student_id}` | Update a student |
| DELETE | `/DeleteStudent/{student_id}` | Delete a student |
| GET | `/students` | Get all students with filtering, sorting and pagination |

## 🗄️ Database Schema

Table name: `student_records`

| Column | Data Type | Constraint |
|---|---|---|
| id | String | Primary Key |
| name | String(50) | Not Null |
| age | Integer | Not Null |
| course | String(50) | Not Null |
| marks | Integer | Not Null |
| email | String | Unique, Not Null |

## 📥 Example Request

### Create a Student

**POST** `/CreateStudent`

```json
{
    "id": "S001",
    "name": "Ram Sharma",
    "age": 21,
    "course": "Python",
    "marks": 92,
    "email": "ram@example.com"
}
```

### Example Response

```json
{
    "id": "S001",
    "name": "Ram Sharma",
    "age": 21,
    "course": "Python",
    "marks": 92,
    "email": "ram@example.com",
    "grade": "A+"
}
```

## 📊 Grade Calculation

| Marks | Grade |
|---|---|
| 90–100 | A+ |
| 80–89 | A |
| 70–79 | B |
| 60–69 | C |
| Below 60 | F |

## 🔍 Filtering, Sorting and Pagination

The API supports filtering, sorting and pagination using query parameters.

```http
GET /students?course=Python&sort_by=marks&order=desc&page=1&limit=2
```

| Parameter | Description |
|---|---|
| course | Filter students by course |
| sort_by | Sort by marks, age, or name |
| order | Ascending or descending |
| page | Page number |
| limit | Number of records per page |

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/MirajPoudel/Fast-API.git
cd Fast-API
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate on Windows:

```powershell
.venv\Scripts\activate
```

Activate on macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary python-dotenv email-validator
```

### 4. Configure PostgreSQL

Create a PostgreSQL database and add a `.env` file in the project root.

```env
DATABASE_URL=postgresql+psycopg2://postgres:your_password@localhost:5432/student_db
```

Replace the credentials with your PostgreSQL configuration.

### 5. Run the Application

```bash
uvicorn main:app --reload
```

### 6. Open API Documentation

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

## 🔐 Environment Security

Do not upload your `.env` file or database credentials to GitHub.

Add the following to `.gitignore`:

```gitignore
.env
.venv/
__pycache__/
*.pyc
```

## 🎯 Learning Outcomes

Through this project, I learned how to:

- Build RESTful APIs using FastAPI.
- Connect FastAPI with PostgreSQL.
- Perform CRUD operations using SQLAlchemy.
- Validate incoming data using Pydantic.
- Implement database dependency injection.
- Handle database errors and transactions.
- Implement filtering, sorting, and pagination.
- Test API endpoints using Swagger UI.

## 🔮 Future Improvements

- [ ] JWT authentication
- [ ] User registration and login
- [ ] Role-based access control
- [ ] Alembic database migrations
- [ ] Modular project architecture
- [ ] Docker integration
- [ ] Automated API testing
- [ ] Cloud deployment

## 🙏 Acknowledgements

Special thanks to **Tanishq Vyas** for teaching FastAPI and providing the guidance that helped me build this project.

This repository was created as part of my backend development learning journey.

## 👨‍💻 Author

**Miraj Paudel**

BSc CSIT Student | AI/ML & Backend Development Enthusiast

---

⭐ If you find this project helpful, consider giving it a star.
