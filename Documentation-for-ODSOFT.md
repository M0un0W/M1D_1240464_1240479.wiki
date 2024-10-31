# System-as-is (Reverse Engineering Design)

## Overview

The LMS is a distributed, service-oriented system that adheres to principles of modularity, scalability, and reliability. Below is a breakdown of the key modules and services inferred from the code:

- **Core Services**:
  - **Book Management**: Manages book inventory, genre categorization, author information, and availability status.
  - **User Management**: Handles user profiles, lending privileges, and borrowing history.
  - **Lending Service**: Manages the process of book checkouts, returns, and enforcement of lending policies.

- **Technology Stack**:
  - **Java** (Spring Boot): Primary programming language and framework for RESTful service creation.
  - **Maven**: Manages project dependencies, builds, and configuration.
  - **Jenkins**: Automates the CI/CD process, including static analysis, testing, artifact creation, and deployment.
  - **Testing Tools**: ES Lint, SonarQube for static analysis; Jenkins for running unit, integration, and mutation tests.

## Architectural Diagram

Include a diagram (if available) that visually represents the current architecture, detailing services, dependencies, and interactions with the database.

---

# Requirements

The LMS is built with several functional and non-functional requirements:

## Functional Requirements

1. **Book Management**:
   - Enable library staff to add, update, delete, and organize books by genre and author.
   - Support book search and genre-based filtering for users.

2. **User Management**:
   - Allow user profile creation with tracking of borrowing privileges.
   - Maintain borrowing history and enforce limits on active borrowings.

3. **Lending Process**:
   - Facilitate check-in and check-out procedures for books.
   - Enforce lending durations and provide alerts for overdue returns.

4. **Configuration & Reliability**:
   - Ensure high configurability in settings and reliability for end-users.

## Non-Functional Requirements

1. **Scalability**: Designed to handle a high volume of operations, particularly for large library inventories.
2. **Reliability**: Maintains accurate data in book availability and user lending status.
3. **Performance**: Optimize for fast response times, particularly in the ASR (if included).
4. **Automated Testing & CI/CD**:
   - Integrate Jenkins to automate unit, mutation, integration, and acceptance testing.
   - Continuous deployment on local and remote servers, with regular test coverage and reporting.

---

# Critical Analysis of the Pipeline

## Pipeline Stages

1. **Data Processing**: Reads and processes data from the database, including books, authors, and lending records.
2. **Service Invocation**: Manages incoming requests through REST APIs and interfaces with core services.
3. **Response Handling**: Aggregates and processes responses back to clients.

## Performance Evaluation

Analyzing each stage of the pipeline:

- **Data Processing**: With large inventories, indexing frequent search fields (e.g., genre, author) is crucial to prevent bottlenecks.
- **Service Invocation**: Monitor endpoint response times and use caching for high-frequency data requests.
- **Response Handling**: For high concurrency, optimize thread management and consider load balancing strategies.

Testing improvements may include Jenkins CI/CD workflows with automated static analysis, integration testing, and mutation testing to ensure ongoing reliability.

---

# Evidence of Improvement Over Time

This section highlights measurable improvements in system performance and functionality:

- **Initial State**: Baseline metrics, such as response times for book searches and the efficiency of the lending process.
- **Improvements Implemented**:
  - Database indexing for faster data access.
  - Optimized API response times, implemented caching for frequently accessed data.
  - Enhanced CI/CD automation with Jenkins for improved deployment reliability.

- **Current State**: Present metrics showing enhanced performance and lower latency in key operations.

## Example Chart/Graph (if data is available)

If possible, include performance charts showing improvements over time, focusing on reduced response times, increased throughput, or higher test coverage.

---

# Additional Resources

- **Setup Guide**: See `README.md` for setup instructions.
- **References**:
  - [Spring Boot Documentation](https://spring.io/projects/spring-boot)
  - [Apache Maven Documentation](https://maven.apache.org/)
  - [Jenkins Documentation](https://www.jenkins.io/doc/)