# High-Level Design (HLD)

## 1. Introduction

HLD explains the overall architecture of the Multi-Tenant Contact Management System.

## 2. System Architecture

The system follows a client-server architecture.

### Main Components

1. Client: Users access the application through a web browser.
2. API Gateway: Receives requests from the frontend.
3. Authentication Service: Verifies user login and permissions.
4. Tenant Service: Manages company registration and tenant details.
5. Contact Service: Handles contact creation, updating and deletion.
6. Search Service: Helps users search and filter contacts.
7. MySQL Database: Stores users, tenants and contacts.
8. Redis Cache: Stores frequently accessed data.
9. RabbitMQ: Handles background tasks such as CSV import and export.
10. Elasticsearch: Supports fast contact searching.

## 3. Tenant Isolation

We will use a Shared Database and Shared Schema approach.

- All tenants share one MySQL database.
- Every tenant has a unique Tenant ID.
- Every contact record contains a tenant_id.
- All database queries must check the tenant_id.
- One tenant cannot access another tenant's data.

## 4. Authentication and Authorization

- Users log in using email and password.
- JWT tokens are used for authentication.
- Admin can manage users and contacts.
- Member can manage contacts.
- Viewer can only view contacts.

## 5. Scalability

The system is designed to support approximately 1,000 tenants and up to 1 million contacts per tenant.

## 6. Security

- Secure login authentication.
- Role-based access control.
- Tenant-level data isolation.
- Password encryption.
- API request validation.

## 7. Availability and Reliability

- Regular database backups.
- Database replication.
- Error handling and monitoring.
- Background processing for large CSV files.
