# Security Review – Task Management API

**Project:** Task Management API (FastAPI + SQLite)  
**Scope:** Users and Tasks endpoints defined in `openapi.yaml`.

## 1. Access Levels

| Role | Permissions |
|---|---|
| **Admin** | Full access: manage users and tasks, delete records, and assign or change roles. |
| **Manager** | View and manage users and tasks; cannot assign roles or change Admin accounts. |
| **Member** | View and update their own profile and access only their own tasks; cannot manage other users. |

Apply role-based access control (RBAC) on the server. A user must never gain permissions by changing request data.

## 2. Sensitive Endpoints

- `GET /api/users` – exposes user information.
- `POST /api/users` – creates accounts; role assignment must be restricted.
- `GET /api/users/{id}` – may expose another user's information.
- `PUT/PATCH/DELETE /api/users/{id}` – changes or deletes user records.
- `GET /api/users/{id}/tasks` – may expose another user's tasks.
- `GET /api/tasks` and `GET /api/tasks/{id}` – may expose task details.
- `POST /api/tasks`, `PUT/PATCH/DELETE /api/tasks/{id}` – creates, changes, or deletes tasks.

## 3. Security Risks and Mitigations

| # | Risk | Mitigation |
|---|---|---|
| 1 | **Broken Access Control / IDOR:** A Member may access or modify another user's data by changing an ID. | Check ownership and role on every request; deny unauthorized access. |
| 2 | **Weak Authentication:** Invalid, stolen, or expired tokens may be accepted. | Validate signed tokens, enforce expiration, and use HTTPS. |
| 3 | **Privilege Escalation / Mass Assignment:** A user may submit fields such as `role` or protected account properties. | Use strict request schemas and allow role changes only to Admins. |
| 4 | **Sensitive Data Exposure:** User emails or private task details may be returned to unauthorized users. | Return only necessary fields and enforce authorization before sending data. |
| 5 | **Injection and Unsafe Input:** Unvalidated input may cause database or application errors and abuse. | Validate and constrain inputs with Pydantic; use parameterized database queries. |

## 4. Review Conclusion

The API contract defines Bearer authentication, but it does not yet describe role-based permissions or ownership rules. These controls should be implemented and tested on the server before the API is used in production.

**Status:** Initial security review; implementation and penetration testing are still required.
