# Spring Boot CRUD REST API

A RESTful Employee Management API developed using Java 17, Spring Boot, Spring Data JPA, Hibernate and MySQL.

## Technologies Used

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Bean Validation
- Postman

## Features

- Create Employee
- Retrieve All Employees
- Retrieve Employee by ID
- Update Employee
- Delete Employee
- Input Validation
- Global Exception Handling
- Duplicate Email Validation
- Layered Architecture

## Project Architecture

Controller → Service → Repository → MySQL Database

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/employees` | Create employee |
| GET | `/api/employees` | Get all employees |
| GET | `/api/employees/{id}` | Get employee by ID |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |

## Example Request

**POST** `/api/employees`

```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "department": "IT",
  "salary": 45000
}
```

## Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE employee_db;
```

Configure your MySQL username and password using environment variables.

## How to Run

1. Clone the repository.
2. Open the project in IntelliJ IDEA.
3. Configure MySQL credentials.
4. Create the `employee_db` database.
5. Reload Maven dependencies.
6. Run `SpringBootCrudApplication.java`.

The application runs at:

`http://localhost:8080`

## Testing

Use Postman to test all CRUD API endpoints.