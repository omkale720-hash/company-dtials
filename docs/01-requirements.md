# 1. Functional Requirements

## 1.1 Tenant Management
- Companies can register on the platform.
- Every company gets a unique Tenant ID.
- Each company can manage its own data.

## 1.2 User Management
- Admin can add and manage users.
- The system provides Admin, Member and Viewer roles.
- Each role has different permissions.

## 1.3 Contact Management
- Users can add new contacts.
- Users can view, update and delete contacts according to their permissions.
- Each contact belongs to a specific tenant.

## 1.4 Custom Fields
- Admin can create custom fields.
- Different tenants can have different custom fields.

## 1.5 Tags and Groups
- Users can create tags.
- Users can assign tags to contacts.
- Contacts can be organized into groups.

## 1.6 Search and Filtering
- Search contacts by name, email and phone number.
- Filter contacts using tags and other fields.

## 1.7 CSV Import and Export
- Upload contact details using CSV files.
- Validate uploaded data.
- Export contacts into CSV files.

## 1.8 Activity and Audit Logs
- Record contact creation, updates and deletion.
- Authorized users can view contact activity history.

# 2. Non-Functional Requirements

## 2.1 Security
Protect company data from unauthorized access.

## 2.2 Performance
Provide fast searching and data retrieval.

## 2.3 Scalability
Support approximately 1,000 tenants and up to 1 million contacts per tenant.

## 2.4 Availability
Keep the system available during server failures.

## 2.5 Reliability
Maintain accurate data and regular backups.

## 2.6 Data Isolation
One tenant must never access another tenant's data.
