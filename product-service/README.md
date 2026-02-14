# Product Service – Spring Boot Microservice

## Module

SE4010 – Current Trends in Software Engineering  
SLIIT – Faculty of Computing  
DevOps Lab 03

## Author

IT Number: IT22355478

---

## Project Description

This project implements a simple Spring Boot microservice that provides CRUD operations for managing products.

The application uses:

- Spring Boot
- Spring Data JPA
- H2 In-Memory Database
- Swagger (Springdoc OpenAPI)

The service exposes RESTful endpoints and stores data in an in-memory H2 database during runtime.

---

## Technologies Used

- Java 17
- Spring Boot 3.x
- Maven
- Spring Data JPA
- H2 Database
- Springdoc OpenAPI (Swagger UI)

---

## How to Run the Application

### 1. Clone the Repository

git clone (https://github.com/Mufthi-Alawdeen/CTSE-Lab-03.git)
cd product-service

### 2. Run Using Maven

mvn clean install  
mvn spring-boot:run

Or run `ProductServiceApplication.java` directly from your IDE.

---

## Application URLs

Swagger UI:  
http://localhost:8080/swagger-ui/index.html

H2 Console:  
http://localhost:8080/h2-console

---

## H2 Database Configuration

When accessing H2 Console, use:

JDBC URL: jdbc:h2:mem:productdb  
Username: sa  
Password: (leave empty)

---

## REST API Endpoints

Base URL:
http://localhost:8080/api/products

### Create Product

POST /api/products

Example Request Body:
{
"name": "Laptop",
"price": 250000
}

---

### Get All Products

GET /api/products

---

### Get Product By ID

GET /api/products/{id}

Example:
GET /api/products/1

---

### Delete Product

DELETE /api/products/{id}

---

## Project Structure

product-service  
 ├── src/main/java/com/sliit/productservice  
 │ ├── controller  
 │ ├── entity  
 │ ├── repository  
 │ └── ProductServiceApplication.java  
 ├── src/main/resources  
 │ └── application.properties  
 ├── pom.xml  
 └── README.md

---

## Features Implemented

- Product entity with id, name, and price
- CRUD REST endpoints
- In-memory database using H2
- Automatic table creation via JPA
- Interactive API documentation using Swagger

---
