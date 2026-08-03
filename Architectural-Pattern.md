# Architectural Pattern

## Selected Pattern: MVT (Model–View–Template)

The Lost & Found Management System follows the **MVT (Model–View–Template)** architectural pattern. MVT is Django's variant of the classic **MVC (Model–View–Controller)** pattern, where the *Template* plays the role of the View, and Django's *View* plays the role of the Controller.

Since the project is built using the **Python / Django framework** (as stated in the SRS, Section 2.3 — Operating Environment), MVT is the framework-native pattern. Choosing it means working with the framework's design rather than against it.

## How the Pattern Maps to Our System

| Layer | Responsibility | In Our Project |
|---|---|---|
| **Model** | Defines data structure and business rules; handles all database interaction. | `Users`, `Items`, `Categories`, `Claims`, and `Notifications` tables (SRS 3.1.9), including their relationships and referential integrity. |
| **View** | Receives requests, applies application logic, and decides the response. | Reporting lost/found items, search and filter, claim submission and verification, role-based access control, and sending notifications. |
| **Template** | Presents data to the user as the final interface. | HTML5 + CSS3 + Bootstrap + JavaScript pages (SRS 2.3 — Frontend). |

## Why We Chose MVT

1. **Framework-native:** The system is built on Django, which enforces MVT by default. Using this pattern leverages the framework's built-in strengths (ORM, routing, template engine) instead of fighting them.

2. **Separation of concerns:** Data (Model), logic (View), and presentation (Template) are cleanly separated. This allows the five-member team to work in parallel with fewer merge conflicts — one member on models, another on templates.

3. **Role-based access is straightforward:** The distinct permissions for Student, Staff, Security Officer, and Admin (SRS 3.2 — Security Requirements) are enforced clearly at the View layer.

4. **Maintainability and testability:** Each layer can be developed and tested independently, which lets testers (SRS 1.2) verify modules in isolation — a realistic approach for a project scoped to a single academic semester.

## Summary

MVT gives our Lost & Found Management System a clean, layered structure that aligns naturally with Django, supports role-based access, and keeps the codebase maintainable and testable throughout the development lifecycle.
