# Database-Security-Role-Based-Access-Control-RBAC-

Project Overview

This project focuses on implementing database security using MariaDB and SQL. It demonstrates how user accounts, roles, and access privileges can be managed to protect sensitive database information.

Project Objectives

- Implement Role-Based Access Control (RBAC).
- Create user accounts with different access levels.
- Apply the Principle of Least Privilege.
- Verify access permissions through practical testing.

Technologies Used

- MariaDB
- SQL
- HeidiSQL (Database Client)

Database Structure

The project uses a database named "Cybersecurity_Incidents", which contains two main tables:

- Incidents: Stores cybersecurity incident information, including incident type, severity, status, and date.
- Incident_Reports: Stores reports associated with each incident, including analyst names and report dates.

User Roles and Permissions

1. Security Admin

The Security Admin account has the following privileges:

- SELECT
- INSERT
- UPDATE
- DELETE

These privileges allow the administrator to view, add, modify, and delete records.

2. Analyst

The Analyst account has read-only access:

- SELECT

The analyst can view records but cannot insert, update, or delete data.

Implementation and Testing

Two user accounts and two database roles were created and assigned appropriate privileges.

Practical testing was performed to verify access control:

- The Security Admin successfully performed authorized database operations.
- The Analyst successfully retrieved records but was denied UPDATE and DELETE operations.

Key Security Concepts

- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Database User Management
- Access Control and Privilege Management

Project Documentation

The complete project report, including implementation details and testing results, is available in the PDF file included in this repository.

