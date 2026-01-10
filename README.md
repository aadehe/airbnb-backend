# airbnb-backend
# Airbnb Backend Clone (Kotlin + Ktor)

A backend service inspired by Airbnb, built with **Kotlin** and the **Ktor** web framework.  
This project is part of my GitHub portfolio and demonstrates backend system design, RESTful API development, authentication, database modeling, and scalable architecture using modern Kotlin tooling.

---

## Project Overview

This project replicates core backend functionalities of Airbnb, including user management, property listings, booking workflows, and secure authentication.  
It focuses on **clean architecture**, **scalability**, and **maintainable code**, rather than UI or frontend concerns.

> **Disclaimer**:  
> This is a personal educational project and is **not affiliated with or endorsed by Airbnb**.

---

## Tech Stack

- **Language:** Kotlin
- **Framework:** Ktor
- **Build Tool:** Gradle (Kotlin DSL)
- **Database:** PostgreSQL (or H2 for local testing)
- **ORM / Database Access:** Exposed
- **Authentication:** JWT (JSON Web Tokens)
- **Serialization:** Kotlinx Serialization
- **Validation:** Ktor Request Validation
- **Testing:** JUnit 5, Ktor Test Engine
- **Containerization:** Docker (optional)
- **API Style:** RESTful APIs

---

## Core Features

### Authentication & Authorization
- User registration and login
- Password hashing
- JWT-based authentication
- Role-based access control (Guest / Host)

### Listings Management
- Create, update, and delete property listings
- Upload listing metadata (location, price, availability)
- Host ownership validation

### Booking System
- Create and manage reservations
- Date availability checks
- Booking status tracking

### User Management
- Profile creation and updates
- Host and guest separation
- Secure access to user-specific resources

### API Design
- RESTful endpoints
- Proper HTTP status codes
- Consistent request/response models

---

## Architecture

The project follows a layered architecture:


