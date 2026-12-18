
# Enterprise Workforce Management System

An enterprise-grade workforce management application
designed to streamline employee attendance, leave
management and organizational operations.

## Project Overview

A full-stack application designed to digitize internal
workforce management processes and reduce manual
administrative operations.

## Key Features

- Employee attendance management
- Employee check-in and check-out
- Working hours calculation
- Leave request and approval workflow
- Role-based access control
- Employee management
- Monthly attendance reports
- Secure authentication
- Cloud-based backend infrastructure

## Technology Stack

| Layer | Technology |
|---|---|
| Mobile Application | Flutter, Dart |
| Backend | Java, Spring Boot |
| Database | PostgreSQL |
| ORM | Hibernate |
| Authentication | JWT |
| Database Migration | Flyway |
| Cloud Hosting | AWS EC2 |
| Database Hosting | AWS RDS |
| Build Tool | Maven |

## System Architecture

```mermaid
flowchart TD
    A[Flutter Mobile Application] --> B[REST API]
    B --> C[Spring Boot Backend]
    C --> D[JWT Authentication]
    C --> E[Business Logic]
    E --> F[PostgreSQL Database]
    G[AWS EC2] -. Hosts .-> C
    H[AWS RDS] -. Hosts .-> F
```

## Application Screenshots

<p align="center">
  <img src="applyleave.jpeg" width="250" />
  <img src="attendanceteam.jpeg" width="250" />
  <img src="leaves.jpeg" width="250" />
  <img src="attendanceuser.jpeg" width="250" />
  <img src="dash.jpeg" width="250" />
  <img src="forgotpass.jpeg" width="250" />
  <img src="leavehistory.jpeg" width="250" />
  <img src="login.jpeg" width="250" />
  <img src="notifications.jpeg" width="250" />
  <img src="registeremp.jpeg" width="250" />
  <img src="teamleaves.jpeg" width="250" />
</p>


## My Contributions

- Full-stack application development
- REST API development
- Database design and management
- Authentication and authorization
- Mobile application development
- AWS infrastructure configuration
- Backend deployment
- Application debugging and testing

## Future Enhancements

- Payroll management
- Inventory management
- Production management
- Advanced analytics and reporting

## Project Status

Under active development.

## Source Code Availability

This repository serves as a technical portfolio
and project case study.

The original commercial application source code
is not publicly available.

## Developer

Niranjan K S

Full Stack Software Engineer
