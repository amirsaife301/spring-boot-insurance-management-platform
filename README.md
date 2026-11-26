# 🛡️ Insurance Management Platform

A RESTful backend application built with **Java 17**, **Spring Boot 3**, **Spring Data JPA (Hibernate)**, and **MySQL** to manage insurance policies, clients, and claims efficiently.

---

## 🚀 Tech Stack

* **Backend:** Java 17, Spring Boot 3.1.2, Spring Web, Spring Data JPA (Hibernate)
* **Database:** MySQL 8
* **Build Tool:** Apache Maven
* **Testing & Utilities:** Postman, Lombok, Spring Boot DevTools

---

## 🏗️ Project Architecture

The application follows a clean layered architecture:

```text
com.lic.Springbootinsurancemanagementplatform
├── controller   # REST API endpoints (InsurancePolicy, Client, Claim)
├── service      # Business logic & response structuring
├── dao          # Data access operations
├── repository   # Spring Data JPA repositories
├── dto          # JPA Entities & standardized ResponseStructure wrapper
└── exception    # Custom exceptions & global @RestControllerAdvice handler
