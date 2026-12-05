# Multi-Tenant Contact Management Platform
## Software Architecture & Technical Design Document

**Author:** [Your Name]  
**Submission Date:** 04 December 2026  
**Document Status:** Final Draft

---

# Table of Contents

1. Project Overview
2. System Requirements
3. High-Level System Architecture
4. Database Architecture and Tenant Security
5. Authentication and User Permissions
6. Low-Level Design
7. API Specification
8. Application Modules
9. Bulk Data Processing
10. Performance, Security and Reliability
11. Technology Selection
12. Design Decisions and Assumptions
13. Future Enhancements

---

# 1. Project Overview

## 1.1 Introduction

The Multi-Tenant Contact Management Platform is a cloud-based application designed to help multiple organizations store, organize and manage their business contacts.

The platform allows different companies to use the same application while maintaining separate and protected data.

Each organization is treated as an independent tenant. Every tenant can invite users and assign permissions according to their responsibilities.

The main objective is to provide a secure, flexible and scalable contact management solution.

## 1.2 Main Objectives

- Provide a separate workspace for every organization.
- Allow users to manage business contacts.
- Support different user permissions.
- Provide flexible contact categorization.
- Enable fast searching and filtering.
- Support large CSV file operations.
- Maintain a complete history of contact changes.
- Prevent unauthorized access between organizations.

## 1.3 User Roles

The platform supports three types of users:

**Administrator**
- Manage organization information.
- Invite and remove users.
- Assign user permissions.
- Create and manage custom fields.
- Perform all contact operations.

**Standard Member**
- Add new contacts.
- Modify existing contacts.
- Organize contacts using tags.
- Import contact information.
- Search and view records.

**Read-Only User**
- View contact information.
- Search and filter records.
- Download permitted contact reports.
- Cannot modify or delete records.

---

# 2. System Requirements

## 2.1 Functional Requirements

The system should provide the following features:

1. Organization registration and onboarding.
2. Secure user registration and login.
3. Role-based permission management.
4. Contact creation and modification.
5. Contact deletion and retrieval.
6. Custom attributes for contact records.
7. Tag-based contact organization.
8. Advanced search and filtering.
9. CSV upload and download.
10. Contact activity tracking.

## 2.2 Non-Functional Requirements

**Security:** Every organization must have isolated data.

**Performance:** Contact searches should return results quickly.

**Scalability:** The application should support approximately 1,000 organizations and up to 1 million contacts per organization.

**Availability:** The platform should remain operational during individual service failures.

**Maintainability:** Application modules should be independently maintainable.

---

# 3. High-Level System Architecture

## 3.1 Architecture Overview

The platform follows a layered architecture with a Java-based backend.

The frontend communicates with the backend through REST APIs. The backend handles authentication, business operations and database communication.

Background processing is used for large file operations and search indexing.

### Architecture Diagram

```mermaid
flowchart TB
    U[Web Application] --> LB[Load Balancer]
    LB --> API[Spring Boot Backend]

    API --> AUTH[Authentication Module]
    API --> CONTACT[Contact Management]
    API --> USER[User Management]
    API --> IMPORT[File Processing Module]

    AUTH --> DB[(PostgreSQL)]
    CONTACT --> DB
    USER --> DB

    CONTACT --> REDIS[(Redis Cache)]

    IMPORT --> STORAGE[Cloud File Storage]
    IMPORT --> MQ[Message Queue]

    MQ --> WORKER[Background Worker]
    WORKER --> DB
    WORKER --> SEARCH[OpenSearch]

    CONTACT --> AUDIT[Activity Tracking]
    AUDIT --> DB
```

## 3.2 Component Description

| Component | Description |
|---|---|
| Web Application | Provides the user interface |
| Load Balancer | Distributes incoming requests |
| Spring Boot Backend | Handles application logic |
| Authentication Module | Verifies user identity |
| Contact Module | Performs contact operations |
| User Module | Manages users and roles |
| PostgreSQL | Stores application information |
| Redis | Stores frequently accessed information |
| Message Queue | Handles asynchronous tasks |
| Background Worker | Processes large operations |
| OpenSearch | Supports advanced contact searches |
| Cloud Storage | Stores uploaded and generated files |

## 3.3 Application Workflow

1. A user opens the application.
2. The user enters login credentials.
3. The authentication module verifies the credentials.
4. The system identifies the user's organization and role.
5. The user accesses the permitted dashboard.
6. Contact operations are performed through REST APIs.
7. The backend processes requests and communicates with the database.
8. Activity information is recorded for important operations.

---

# 4. Database Architecture and Tenant Security

## 4.1 Database Selection

PostgreSQL is selected as the primary database because it supports relational data, transactions, JSONB fields, indexing and Row-Level Security.

The application initially uses a shared database with a common schema.

Every organization-related record contains a `tenant_id` column.

## 4.2 Tenant Isolation

Tenant isolation is one of the most important requirements.

For example:

- Organization A manages its own contacts.
- Organization B manages different contacts.
- Organization A cannot access Organization B's records.
- Users can only operate inside their assigned organization.

### Isolation Diagram

```text
             CONTACT MANAGEMENT PLATFORM
                         |
             -------------------------
             |                       |
        Tenant A                 Tenant B
             |                       |
       -------------             -------------
       |           |             |           |
     Admin       Member         Admin       Member
       |           |             |           |
       ------       |             ------
          |         |                |
       Contacts A                Contacts B

       Separate tenant data and permissions
```

### Security Implementation

The following methods will be used:

1. Every tenant-related database table contains `tenant_id`.
2. Tenant identity is obtained from the verified authentication token.
3. PostgreSQL Row-Level Security policies restrict database access.
4. Every repository query uses the authenticated tenant context.
5. Redis cache keys include the tenant identifier.
6. Search requests include mandatory tenant filters.
7. Automated tests verify that cross-tenant access is rejected.

## 4.3 Database Schema

The following tables are proposed for the application.

### A. TENANTS

Stores organization information.

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| organization_name | VARCHAR | Company name |
| organization_code | VARCHAR | Unique organization code |
| status | VARCHAR | Active / Inactive |
| created_at | TIMESTAMP | Registration date |

### B. USERS

Stores user account details.

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Primary key |
| tenant_id | UUID | Organization reference |
| full_name | VARCHAR | User name |
| email | VARCHAR | Unique email |
| password_hash | VARCHAR | Encrypted password hash |
| role | VARCHAR | ADMIN / MEMBER / VIEWER |
| created_at | TIMESTAMP | Account creation date |

### C. CONTACTS

Stores customer and business contact information.

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Contact identifier |
| tenant_id | UUID | Organization reference |
| first_name | VARCHAR | First name |
| last_name | VARCHAR | Last name |
| email | VARCHAR | Email address |
| phone_number | VARCHAR | Mobile number |
| organization | VARCHAR | Company name |
| additional_data | JSONB | Custom information |
| created_by | UUID | User reference |
| created_at | TIMESTAMP | Creation date |
| updated_at | TIMESTAMP | Last update |
| deleted_at | TIMESTAMP | Soft deletion date |

### D. TAGS

Stores categories created by organizations.

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Tag identifier |
| tenant_id | UUID | Organization reference |
| tag_name | VARCHAR | Name of tag |
| description | TEXT | Tag description |
| created_at | TIMESTAMP | Creation date |

### E. CONTACT_TAG_MAPPING

Connects contacts with multiple tags.

| Column | Data Type | Description |
|---|---|---|
| tenant_id | UUID | Organization reference |
| contact_id | UUID | Contact reference |
| tag_id | UUID | Tag reference |

### F. CUSTOM_ATTRIBUTES

Stores custom field definitions.

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Field identifier |
| tenant_id | UUID | Organization reference |
| field_name | VARCHAR | Field name |
| field_type | VARCHAR | Data type |
| is_required | BOOLEAN | Required or optional |
| created_at | TIMESTAMP | Creation date |

### G. ACTIVITY_HISTORY

Stores important actions performed on contacts.

| Column | Data Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| tenant_id | UUID | Organization reference |
| contact_id | UUID | Contact reference |
| performed_by | UUID | User reference |
| activity_type | VARCHAR | Action performed |
| description | TEXT | Activity details |
| created_at | TIMESTAMP | Activity date |

### H. FILE_IMPORTS

Stores bulk import job information.

| Column | Data Type | Description |
|---|---|---|
| id | UUID | Job identifier |
| tenant_id | UUID | Organization reference |
| uploaded_by | UUID | User reference |
| file_location | TEXT | Uploaded file path |
| total_records | INTEGER | Total rows |
| processed_records | INTEGER | Completed rows |
| failed_records | INTEGER | Failed rows |
| job_status | VARCHAR | Processing status |
| created_at | TIMESTAMP | Upload date |

## 4.4 Database Relationships

```mermaid
erDiagram
    TENANTS ||--o{ USERS : contains
    TENANTS ||--o{ CONTACTS : owns
    TENANTS ||--o{ TAGS : creates
    TENANTS ||--o{ CUSTOM_ATTRIBUTES : defines
    TENANTS ||--o{ FILE_IMPORTS : performs

    CONTACTS ||--o{ CONTACT_TAG_MAPPING : assigned
    TAGS ||--o{ CONTACT_TAG_MAPPING : contains

    CONTACTS ||--o{ ACTIVITY_HISTORY : generates
    USERS ||--o{ ACTIVITY_HISTORY : performs
```

## 4.5 Database Indexing

Indexes will be created to improve query performance.

| Table | Index | Purpose |
|---|---|---|
| USERS | email | Faster login lookup |
| CONTACTS | tenant_id, id | Tenant-based contact lookup |
| CONTACTS | tenant_id, email | Contact search |
| CONTACTS | tenant_id, created_at | Date-based sorting |
| TAGS | tenant_id, tag_name | Tag lookup |
| ACTIVITY_HISTORY | tenant_id, contact_id | Activity history |
| FILE_IMPORTS | tenant_id, created_at | Import history |

Composite foreign keys will also be used where appropriate to ensure that contacts, tags and related records belong to the same tenant.

---

# 5. Authentication and User Permissions

## 5.1 Authentication Process

The application uses Spring Security with JWT-based authentication.

Authentication steps:

1. User submits email and password.
2. Backend checks the user account.
3. Password is verified using BCrypt.
4. System generates an access token.
5. Token contains user ID, tenant ID and role.
6. Client sends the token with future API requests.
7. Backend validates the token before allowing access.

## 5.2 Authorization Matrix

| Operation | Admin | Member | Viewer |
|---|---|---|---|
| View Contacts | Yes | Yes | Yes |
| Add Contacts | Yes | Yes | No |
| Edit Contacts | Yes | Yes | No |
| Delete Contacts | Yes | Yes | No |
| Manage Users | Yes | No | No |
| Manage Custom Fields | Yes | No | No |
| Import Contacts | Yes | Yes | No |
| Export Contacts | Yes | Yes | Yes |
| View Activity | Yes | No | No |

Permissions are checked in the backend using Spring Security and service-level authorization.

---

# 6. Low-Level Design

## 6.1 Backend Design

The backend follows a layered structure.

```text
Controller Layer
       |
       v
Service Layer
       |
       v
Repository Layer
       |
       v
PostgreSQL Database
```

**Controller Layer:** Receives HTTP requests and returns responses.

**Service Layer:** Implements application business rules.

**Repository Layer:** Performs database operations.

**Security Layer:** Handles authentication and permissions.

**Worker Layer:** Executes background processing tasks.

## 6.2 Contact Management Operations

### Create Contact

1. User opens the contact creation form.
2. User enters contact details.
3. Frontend sends the information to the backend.
4. Backend validates the information.
5. Tenant ID is obtained from the authenticated context.
6. Duplicate validation is performed.
7. Contact is saved in PostgreSQL.
8. An activity record is generated.
9. API returns the newly created contact.

### Update Contact

1. User selects a contact.
2. User modifies the required information.
3. Backend verifies contact ownership.
4. Updated information is saved.
5. Previous and updated values are recorded in activity history.
6. Updated information is returned to the frontend.

### Delete Contact

1. User requests deletion.
2. Backend verifies permission.
3. Contact ownership is checked.
4. The `deleted_at` field is updated.
5. Activity history is recorded.

The system uses soft deletion instead of permanently removing records.

## 6.3 Application Class Diagram

```mermaid
classDiagram
    class Tenant {
        UUID id
        String organizationName
        String status
    }

    class User {
        UUID id
        String name
        String email
        String role
    }

    class Contact {
        UUID id
        String firstName
        String lastName
        String email
        String phone
    }

    class Tag {
        UUID id
        String name
    }

    class ContactController {
        createContact()
        updateContact()
        deleteContact()
        getContacts()
    }

    class ContactService {
        validateContact()
        saveContact()
        updateContact()
        searchContacts()
    }

    class ContactRepository {
        save()
        findById()
        findAll()
        delete()
    }

    Tenant --> User
    Tenant --> Contact
    Contact --> Tag
    ContactController --> ContactService
    ContactService --> ContactRepository
```

## 6.4 Module Responsibilities

| Module | Main Responsibility |
|---|---|
| Authentication | Login and token generation |
| Tenant Management | Organization registration |
| User Management | User creation and roles |
| Contact Management | Contact CRUD operations |
| Tag Management | Contact categorization |
| Custom Field Management | Additional contact attributes |
| Search Module | Search and filtering |
| Import Module | Bulk CSV processing |
| Export Module | Contact data downloads |
| Activity Module | Record user activities |

---

# 7. API Specification

The application provides REST APIs using JSON communication.

## 7.1 Tenant APIs

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/tenants/register | Register organization |
| GET | /api/tenants/profile | Get organization details |
| PUT | /api/tenants/profile | Update organization |

## 7.2 User APIs

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/login | User login |
| POST | /api/auth/refresh | Refresh token |
| POST | /api/users | Add new user |
| GET | /api/users | Get organization users |
| PUT | /api/users/{id}/role | Change user role |
| DELETE | /api/users/{id} | Remove user |

## 7.3 Contact APIs

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/contacts | Create contact |
| GET | /api/contacts | Retrieve contacts |
| GET | /api/contacts/{id} | Retrieve single contact |
| PUT | /api/contacts/{id} | Update contact |
| DELETE | /api/contacts/{id} | Delete contact |
| GET | /api/contacts/search | Search contacts |

## 7.4 Tag APIs

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/tags | Create tag |
| GET | /api/tags | Get tags |
| PUT | /api/tags/{id} | Update tag |
| DELETE | /api/tags/{id} | Delete tag |
| POST | /api/contacts/{id}/tags | Assign tags |

## 7.5 Import and Export APIs

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/imports/upload-url | Generate upload URL |
| POST | /api/imports | Start import |
| GET | /api/imports/{id} | Check import progress |
| POST | /api/exports | Start export |
| GET | /api/exports/{id} | Get export status |

## 7.6 Sample API Request

**Create Contact**

Request:

```http
POST /api/contacts
Authorization: Bearer <access_token>
Content-Type: application/json
```

Request Body:

```json
{
  "firstName": "Rahul",
  "lastName": "Sharma",
  "email": "rahul@example.com",
  "phone": "9876543210",
  "organization": "ABC Solutions"
}
```

Response:

```json
{
  "message": "Contact created successfully",
  "contact": {
    "id": "contact-101",
    "firstName": "Rahul",
    "lastName": "Sharma",
    "email": "rahul@example.com"
  }
}
```

Possible HTTP responses:

- 200 – Request successful.
- 201 – Contact created.
- 400 – Invalid request.
- 401 – Authentication required.
- 403 – Permission denied.
- 404 – Contact not found.
- 409 – Duplicate contact.

---

# 8. Application Modules

## 8.1 Dashboard

The dashboard provides an overview of contact information.

It can display:

- Total contacts.
- Recently added contacts.
- Total organization users.
- Available tags.
- Recent activities.
- Import and export status.

## 8.2 Contact Directory

The contact directory allows users to manage their business contacts.

Features include:

- Add contact.
- Edit contact.
- Delete contact.
- View contact details.
- Assign tags.
- Search by name, email and phone.
- Filter by organization and category.

## 8.3 Custom Field Management

Administrators can create additional fields according to organizational requirements.

Examples:

- City
- Date of Birth
- Customer Type
- Department
- Business Category

Supported field types include text, number, date, boolean and dropdown.

Custom field definitions are stored separately, while contact-specific values are stored in JSONB.

---

# 9. Bulk Data Processing

## 9.1 CSV Import Architecture

The platform supports importing thousands of contacts through CSV files.

Instead of processing the entire file during a normal API request, the system uses background jobs.

### Import Workflow

```mermaid
flowchart TD
    A[User Selects CSV File] --> B[File Upload]
    B --> C[Validate File]
    C --> D[Create Import Job]
    D --> E[Send Job to Queue]
    E --> F[Background Worker]
    F --> G[Read CSV Records]
    G --> H[Validate Each Record]
    H --> I{Valid Record?}
    I -->|Yes| J[Save Contact]
    I -->|No| K[Record Error]
    J --> L[Update Progress]
    K --> L
    L --> M{More Records?}
    M -->|Yes| G
    M -->|No| N[Generate Error Report]
    N --> O[Complete Import]
```

### Import Processing Steps

1. User selects a CSV file.
2. Application validates file format and size.
3. File is uploaded to cloud storage.
4. Backend creates an import job.
5. Job information is published to the message queue.
6. A background worker receives the job.
7. CSV records are read in batches of 500 to 1,000.
8. Each record is validated.
9. Valid records are inserted into the database.
10. Invalid records are added to an error report.
11. Import progress is updated.
12. The user can check the final processing result.

Duplicate handling supports two strategies:

- Skip: Existing contacts are not inserted again.
- Update: Existing contacts are updated according to the selected matching rule.

The import worker uses idempotent processing and transaction checkpoints to prevent duplicate processing after failures.

## 9.2 CSV Export

The export feature allows users to download contact information.

Processing steps:

1. User selects the required filters.
2. Backend checks export permissions.
3. Export job is created.
4. Worker retrieves matching contacts in batches.
5. Data is converted into CSV format.
6. Generated file is saved in cloud storage.
7. User receives a temporary download link.

---

# 10. Performance, Security and Reliability

## 10.1 Performance Improvements

The system uses the following methods:

- Database indexes for frequently searched columns.
- Redis caching for frequently requested information.
- Cursor-based pagination for large contact lists.
- OpenSearch for full-text search.
- Batch database operations for imports.
- Asynchronous processing for large tasks.

## 10.2 Security Measures

- HTTPS communication.
- BCrypt password hashing.
- JWT-based authentication.
- Role-based authorization.
- PostgreSQL Row-Level Security.
- Tenant-aware database queries.
- Input validation.
- Protection against SQL injection.
- Secure file upload validation.
- Restricted download links.
- Audit history for important actions.

## 10.3 Reliability

The application will use:

- Database backups.
- Transaction management.
- Background job retries.
- Failed-job tracking.
- Health monitoring.
- Centralized application logs.
- Database replication.
- Recovery procedures.

---

# 11. Technology Selection

The following technologies are proposed for development.

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React.js | User interface |
| Styling | Bootstrap / CSS | Application design |
| Backend | Java | Business logic |
| Backend Framework | Spring Boot | REST API development |
| Security | Spring Security | Authentication and authorization |
| Database | PostgreSQL | Data storage |
| Cache | Redis | Faster data access |
| Search | OpenSearch | Advanced search |
| Messaging | RabbitMQ | Background processing |
| File Storage | Amazon S3 | CSV file storage |
| API Testing | Postman | API verification |
| Version Control | Git and GitHub | Source code management |
| Deployment | Docker | Application packaging |
| Monitoring | Prometheus and Grafana | System monitoring |

---

# 12. Design Decisions and Assumptions

## 12.1 Architecture Decisions

**Shared Database Approach**

A shared database is selected to reduce operational complexity while supporting multiple organizations.

Tenant isolation is enforced using tenant-aware queries and database-level security policies.

**JSONB for Custom Attributes**

JSONB allows organizations to maintain different contact fields without modifying the database structure for every tenant.

**Background Processing**

Large import and export operations are handled asynchronously to maintain API performance.

**Modular Backend**

The backend is initially designed as a modular monolith. This makes development and deployment easier while keeping responsibilities separate.

**Dedicated Infrastructure for Large Tenants**

If certain organizations require higher performance or stronger isolation, they can later be migrated to dedicated database infrastructure.

## 12.2 Assumptions

- Each user belongs to one organization.
- Every organization has at least one administrator.
- Email addresses are unique across user accounts.
- Contact duplicates are identified using email within an organization.
- Contact records support soft deletion.
- Search results may have a short indexing delay.
- Import files are subject to configurable size limits.
- Activity records are retained according to the organization's retention policy.

---

# 13. Future Enhancements

The platform can be extended with the following features:

1. Google and Microsoft account integration.
2. Email communication with contacts.
3. Advanced analytics and reporting.
4. Contact export in multiple formats.
5. Automated contact categorization.
6. Mobile application support.
7. Multi-language interface.
8. Advanced organization-level security settings.
9. Contact duplicate merging.
10. AI-based contact recommendations.

---

# Conclusion

The Multi-Tenant Contact Management Platform provides a centralized solution for organizations to manage their business contacts.

The proposed architecture combines Java Spring Boot, PostgreSQL, React and supporting technologies to create a scalable and maintainable application.

The design focuses on tenant data isolation, role-based permissions, efficient contact management and reliable bulk data processing.

By using modular application components and secure database architecture, the platform can support multiple organizations while maintaining data privacy and system performance.
