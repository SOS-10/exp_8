# Experiment 8: REST API Development

## Overview

This experiment demonstrates the development of a RESTful API using Spring Boot. The API provides endpoints to manage student records, including retrieving all students, fetching a student by ID, and adding new students. The application uses Spring Data JPA for database interactions and MySQL as the underlying database.

## Technologies Used

* Java: Version 21
* Spring Boot: Version 4.0.3
* Spring Data JPA: For ORM and database operations
* Spring Web MVC: For building REST endpoints
* MySQL: Database for storing student data
* Maven: Build tool and dependency management

## Prerequisites

* Java 21 or higher installed
* MySQL server running on localhost:3306
* Maven installed for building the project

## Project Structure

* src/main/java/com/AML2B/Rest_API/RestApiApplication.java: Main Spring Boot application class
* controller/StudentController.java: REST controller handling HTTP requests
* service/StudentService.java: Service layer containing business logic
* repository/StudentRepository.java: JPA repository for data access
* model/Student.java: Entity class representing the Student model
* src/main/resources/application.properties: Configuration file for database and JPA settings

## Database Setup

Create a MySQL database named chandigarh_university.

Update the database credentials in src/main/resources/application.properties if necessary:

spring.datasource.username=root
spring.datasource.password=70321

Note: Change the password to match your MySQL setup.

## How to Run

Clone or navigate to the project directory.
Ensure MySQL is running and the database is set up as described above.

Build the project using Maven:
mvn clean install

Run the application:
mvn spring-boot:run

The application will start on port 8080 by default.

## API Endpoints

GET /api/students: Retrieve all students
Response: List of Student objects in JSON format

GET /api/students/{id}: Retrieve a student by ID
Path Parameter: id (integer)
Response: Student object in JSON format

POST /api/students: Add a new student
Request Body: JSON object with id, name, and course fields
Response: Created Student object in JSON format

PUT /api/students/{id}: Update an existing student
Path Parameter: id (integer)
Request Body: JSON object with updated name and course fields
Response: Updated Student object in JSON format

DELETE /api/students/{id}: Delete a student by ID
Path Parameter: id (integer)
Response: Confirmation message

## Screenshots
SPRING working
<img width="1920" height="1080" alt="Screenshot 2026-03-27 054408" src="https://github.com/user-attachments/assets/2722f833-d352-4d56-a321-d7b28d4e3854" />



GET Request
<img width="1920" height="1080" alt="Screenshot 2026-03-27 035706" src="https://github.com/user-attachments/assets/3ca47f28-8e7a-40d2-b521-e407a2ca874e" />


POST Request
<img width="1920" height="1080" alt="Screenshot 2026-03-27 042252" src="https://github.com/user-attachments/assets/4870e620-6bf8-4fb3-8df1-3f29188042ff" />



PUT Request
<img width="1920" height="1080" alt="Screenshot 2026-03-27 054259" src="https://github.com/user-attachments/assets/c5e64885-e121-44f6-b5cb-8d3837ec3d12" />


DELETE Request

<img width="1920" height="1080" alt="Screenshot 2026-03-27 054336" src="https://github.com/user-attachments/assets/06abeaab-d640-4e56-9aa5-c51e9cd8d3b1" />



## Learning Outcomes

In this experiment, we learned:

How to set up a Spring Boot project with Maven
Implementing RESTful endpoints using Spring Web MVC
Using Spring Data JPA for database operations
Configuring MySQL database connection
Structuring a layered architecture (Controller, Service, Repository)
Handling HTTP requests and responses in JSON format

## Notes

The application uses Hibernate DDL auto-update, so tables are created automatically.
SQL queries are logged to the console for debugging purposes.
This is a basic implementation; in a production environment, consider adding validation, error handling, and security features.
