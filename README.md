# ServiceCore
## 1. Overview

Support System App is a comprehensive IT Service Management (ITSM) web application designed to centralize and streamline internal IT operations within organizations.

The platform aims to provide a modern, scalable, and customizable alternative to traditional IT service desk solutions by combining ticket management, IT asset management, software asset management, procurement, problem tracking, and reporting within a single system.

The project focuses on improving operational efficiency, data accessibility, workflow automation, and the overall experience of both end users and IT support teams.


## 2. Core Features

1. Ticket Management

2. Incident and service request management

3. Ticket categorization and prioritization

4. Technician and support group assignment

5. Ticket status and resolution tracking

6. Ticket notes, tasks, and attachments

7. Ticket merging and relationship tracking

8. Due date and SLA management


## 3. IT Asset Management

- Centralized hardware and software inventory

- Asset assignment to employees

- Asset lifecycle and ownership tracking

- Hardware specifications and device information

- Asset history and audit tracking


## 4. Software Asset Management (SAM)

- Software inventory management

- Software license tracking

- License allocation and utilization

- Software compliance monitoring

- Vendor and subscription management

## 5. Procurement Management

- Purchase request management

- Purchase order management

- Supplier and vendor tracking

- Purchase approval workflows

- Procurement history and cost tracking

## 6. Problem Management

- Identification and tracking of recurring incidents

- Root cause analysis

- Relationships between incidents and problems

- Documentation of workarounds and permanent solutions

## 6. Reporting and Analytics

- Ticket volume and resolution statistics

- Technician and support group performance

- Asset utilization reports

- Software licensing and procurement reports

- Operational dashboards

## 7. User and Access Management

- Role-based access control
- User authentication and authorization
- Organizational structure management
- Site and support group management
- Employee and technician management

# Technical Architecture

The application is built using Onion Architecture, promoting separation of concerns, maintainability, testability, and extensibility.

The solution is organized into four main layers:

- Domain Layer: Contains core business entities and domain models.
- Repository Layer: Handles database communication and data persistence.
- Service Layer: Implements business logic and application workflows.
- Web Layer: Provides the user interface, controllers, and application endpoints.

The system uses a relational database with an emphasis on structured, accessible, and maintainable data relationships.
