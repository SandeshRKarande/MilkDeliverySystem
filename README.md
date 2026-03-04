# Milk Delivery Management System

A backend system to automate **daily milk delivery order collection, reminders, and reporting** for milk vendors.

The system allows vendors to send a daily poll to customers asking if they require milk delivery for the next day. Customers submit their response with milk type and quantity, and the system automatically generates delivery lists and reports.

This project is being developed step-by-step as a **production-grade backend system**, gradually evolving from a **modular monolith** into an **event-driven microservices architecture deployed on AWS**.

---

# Project Goals

This project aims to simulate the architecture of real delivery platforms similar to:

* Milk subscription platforms
* Daily grocery delivery services
* Logistics delivery management systems

The system will eventually support:

* Poll-based order collection
* Automated reminders
* Delivery list generation
* Monthly reporting
* Multi-vendor SaaS platform
* Event-driven architecture
* Microservices migration
* Cloud deployment

---

# Tech Stack

Backend

* .NET 8 Web API
* C#
* Dapper
* SQL Server

Background Processing

* Hangfire

Reporting

* EPPlus (Excel generation)

Future Improvements

* React frontend
* Docker containerization
* AWS cloud deployment
* Event driven architecture

---

# System Workflow

Daily workflow of the system:

6:00 PM
Poll is created asking customers if they need milk delivery tomorrow.

Customers submit response with:

* Milk Type (Cow / Buffalo)
* Quantity (0.5, 1, 1.5, 2, Custom)

8:30 PM
Reminder is sent to customers who have not responded.

11:00 PM
Poll closes and delivery list is generated.

Next morning vendor receives the delivery list.

---

# Architecture (Phase 1 – Modular Monolith)

MilkDeliverySystem
│
├── MilkDelivery.API
├── MilkDelivery.Core
├── MilkDelivery.Infrastructure
├── MilkDelivery.Jobs

Description

MilkDelivery.API
Contains Web API controllers and application entry point.

MilkDelivery.Core
Contains domain models and business logic.

MilkDelivery.Infrastructure
Contains database access and repository implementations.

MilkDelivery.Jobs
Contains background jobs such as poll creation and reminder jobs.

---

# Database Design (Planned)

The system uses a relational database designed for scalability.

Core tables

* Vendors
* Customers
* MilkTypes
* Polls
* Orders
* Reminders
* OutboxEvents

This schema supports:

* multiple vendors
* daily orders
* event driven architecture
* analytics and reporting

---

# Development Roadmap

Phase 1 – Core Backend

Day 1
Project setup and repository initialization

Day 2
Database schema implementation

Day 3
Create Poll API

Day 4
Submit Order API

Day 5
Delivery List API

Day 6
Reminder system

Day 7
Excel reporting

---

Phase 2 – Product Features

Customer order form
Vendor dashboard APIs
Event driven processing

---

Phase 3 – Platform Evolution

Multi-vendor SaaS platform
Microservices architecture
AWS cloud deployment

---

# Day 1 Progress

Completed

* Created solution `MilkDeliverySystem`
* Created projects

  * MilkDelivery.API
  * MilkDelivery.Core
  * MilkDelivery.Infrastructure
  * MilkDelivery.Jobs
* Initialized Git repository
* Added `.gitignore`
* Pushed initial project to GitHub

Project structure

MilkDeliverySystem
│
├── MilkDelivery.API
├── MilkDelivery.Core
├── MilkDelivery.Infrastructure
├── MilkDelivery.Jobs
│
├── MilkDeliverySystem.sln
├── README.md
└── .gitignore

---

# Next Step (Day 2)

Implement production-grade SQL database schema.

Tables to be created:

* Vendors
* Customers
* MilkTypes
* Polls
* Orders
* Reminders
* OutboxEvents

This will establish the **core data model used by the entire system**.
