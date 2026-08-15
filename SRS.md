# Software Requirements Specification

### for

# Lost & Found Management System

### Prepared by

| Name | Student ID |
|---|---|
| Md Sanaul Islam Zihad | 2311774042 |
| Shahed Mehbub Shourov | 2231427042 |
| Jannatun Ferdousi | 2232429042 |
| Natasha Anwar | 2233128642 |
| Ridita Rahman | 2311267042 |

**North South University**
**Software Engineering (CSE - 327)**
**10 July 2026**

---

## Revision History

| Revision | Date | Author(s) | Description |
|---|---|---|---|
| 1.0 | 07.07.2026 | Md Sanaul Islam Zihad | Chapter 1 - Introduction |
| 2.0 | 08.07.2026 | Jannatun Ferdousi | Chapter 2 - Overall Description |
| 3.0 | 09.07.2026 | Shahed Mehbub Shourov | Chapter 3 - Functional Requirements |
| 4.0 | 09.07.2026 | Natasha Anwar | Non-Functional and Database Requirements |
| 5.0 | 10.07.2026 | Ridita Rahman | Feature allocation table, Glossary and final formatting |
| 6.0 | 15.08.2026 | Md Sanaul Islam Zihad | Feature 1 and 2 updated after coding. Email verification and password reset dropped from the scope. Login lock made exact: 5 tries, 15 minutes |

---

# Chapter 1

# Introduction

Every day students and staff lose small things on campus. ID cards, wallets, phones, water bottles, books and headphones get left behind in classrooms, buses, the library or the cafeteria. Right now there is no single place where a person who lost something can find the person who picked it up. Some people post in Facebook groups, some go to the security office, and most items are never returned. If this whole process is done online in one place, it will be much easier to return a lost item to its real owner.

## 1.1 Purpose

To create a "Lost & Found Management System" web application that lets students and staff report a lost item, report a found item, search and filter all the posts, upload a photo of the item, and claim an item that belongs to them. The system also gives a Security Officer a page to check every claim and approve or reject it before the item is handed over. An Admin can manage the users, the posts and the categories, and can see the statistics of the whole system.

## 1.2 Intended Audience

- Developers
- Project Testers
- University IT and Security Office

## 1.3 Intended Use

*Developers:*

Developers can use this SRS to understand what the project is about, which part they should focus on more, which part can be improved, and if there is any scope to add new features later.

*Project Testers:*

Testers can use this SRS to test the software as per the requirements. This makes the testing more organised, because from the SRS a tester can easily see where to look and what kind of error or bug to search for.

*University IT and Security Office:*

The security and IT staff can use this SRS to understand how the claim checking works and how the system stops a wrong person from taking someone else's item.

## 1.4 Product Scope

This web based application is for students and staff of a campus who have lost an item or have found someone else's item. This is a completely new application that we will build from scratch.

Benefits of this web application:

- User can report a lost item with photo, category, place and date.
- User can report a found item so the real owner can get it back.
- User can search and filter all the items by keyword, category, place or date.
- User can claim an item that belongs to them.
- Security Officer can check the claim and approve or reject it.
- User gets a notification when the claim is approved or rejected.
- User can see all of their own posts and claims in one page.
- Admin can manage users, posts, categories and see the statistics.

Objective of our web application is to:

- Give the campus one common place to report and find lost items.
- Reduce the time and effort needed to return an item to its owner.

Goals:

- Our goal is that no item stays lost only because the finder and the owner could not find each other.
- We are providing an online platform so that a user can report or search an item instantly, from anywhere.
- Security checking makes sure that an item is given only to the real owner.

## 1.5 Risk Definition

- For an unstable network connection, uploading a photo or submitting a report can fail.
- Too many claim requests at the same time can be hard for the Security Officer to check on time.
- Too many users at the same time can cause server traffic and make the site slow.
- Some users may give a false claim for an item that is not theirs.

---

# Chapter 2

# Overall Description

We are going to build a web based application that will be one common place for reporting, searching and claiming lost and found items. It will be used by the person who lost an item, the person who found an item, the Security Officer who checks the claims, and the Admin who manages the whole platform. This is completely a new product and we are going to build it from scratch.

## 2.1 User Classes and Characteristics

This web based application helps students and staff who lost an item or found an item on campus. The application is simple so anyone can use it without any training.

- User can be a Student.
- User can be a member of Staff.
- User can be a Security Officer who checks and approves the claims.
- User can be an Admin who manages the platform.

## 2.2 User Needs

Students and staff will use this application when they lose or find something on campus. If they need to report a lost item, report a found item, search the old posts or claim an item, they can do it from this system. They also need to know when their claim is approved or rejected. On the other hand, the Security Officer needs a simple page to see the pending claims and check the real owner before giving the item, and the Admin needs the tools to manage the users, the posts and the categories.

## 2.3 Operating Environment

Operating environment for the Lost & Found Management System is as listed below:

- Operating system: Any kind of OS which supports browsing.
- Database: SQLite.
- Platform: Python, Django Framework.
- Frontend: HTML, CSS, Bootstrap, JavaScript.

## 2.4 Constraints

- We have to develop the application in Python language.
- The developed system must work in any standard web browser on Windows, macOS and mobile.
- We have to finish the project within one semester.

## 2.5 Assumptions

- Users can read and write English.
- Users have devices that support internet service.
- Users have an internet connection.
- Users are familiar with web browsing and can interact with a website.

---

# Chapter 3

# Requirements

## 3.1 Functional Requirements

There are **10 features** in this system. Every feature is written in the user story format, and the Confirmation part shows exactly what a tester has to check before the feature is accepted.

---

### Feature 1

**As a user**

I want to register an account in the system

*so that, I can use the lost and found services with my own identity.*

**Confirmation**

- User has to put full name, university/employee ID, email and password to register.
- System will check that the email is valid and not already used.
- Password must be at least 8 characters.
- If the same ID or email is used again, the system will show an error message.
- The password will be stored in hashed form, never as plain text.

---

### Feature 2

**As a registered user**

I want to log in and log out of the system

*so that, I can use my account safely and close my session when I am done.*

**Confirmation**

- User can log in with the registered email and password.
- System will show a clear error message if the email or password is wrong. The message will not say which one of the two was wrong.
- System will lock the account for 15 minutes after 5 wrong login attempts in a row. A correct password will not open a locked account either.
- User can log out and the session will end immediately.

---

### Feature 3

**As a user**

I want to report a lost item

*so that, other users or the finder can help me get it back.*

**Confirmation**

- User has to put the item name, category, description, last known place and the date it was lost.
- User can upload a photo of the item.
- System will check that all the required fields are filled before saving.
- System will save the post with the status "Pending" and show it in the item list.
- User can edit or delete only their own post, and the system will ask for confirmation before deleting.
- User can mark the post as "Resolved" after getting the item back.

---

### Feature 4

**As a user**

I want to report a found item

*so that, the real owner can be notified and take it back.*

**Confirmation**

- User has to put the item name, category, description, place found and the date it was found.
- User can upload a photo of the item.
- System will check that all the required fields are filled before saving.
- System will save the post with the status "Available" and show it in the item list.
- User can edit or delete only their own post, and the system will ask for confirmation before deleting.
- System will change the status to "Claimed" automatically after a claim is approved.

---

### Feature 5

**As a user**

I want to search and filter the lost and found items

*so that, I can quickly check if my item is already posted by someone.*

**Confirmation**

- User can search by item name, category or any word from the description.
- User can filter the list by category, place and date range.
- Search and filter can be used together at the same time.
- System will show the matching posts within 3 seconds.
- User can click a post to see the full details with the photo and the status.
- System will show "No results found" if nothing matches, and the user can clear all filters.

---

### Feature 6

**As a user**

I want to claim an item

*so that, I can get my lost item back from the finder or the security office.*

**Confirmation**

- User has to open a found item post and submit a claim request.
- User has to give proof of ownership, for example a special mark on the item, a purchase receipt or an ID match.
- System will not allow the same user to give more than one active claim on the same item.
- System will send the claim to the Security Officer with the status "Pending".
- User can see all of their claims and the current status of each one.

---

### Feature 7

**As a Security Officer**

I want to check the claims and approve or reject them

*so that, an item is given only to its real owner.*

**Confirmation**

- Security Officer can see the list of all pending claims, sorted by date.
- Security Officer can see the claimant's proof of ownership beside the item details.
- Security Officer can approve or reject a claim, and a remark is required when rejecting.
- When a claim is approved, the item status becomes "Claimed" and the other pending claims on that item are closed.
- System will inform the claimant about the final decision automatically.

---

### Feature 8

**As a user**

I want to get notifications about my activity

*so that, I stay updated about my posts and claims without checking again and again.*

**Confirmation**

- System will notify the user when their claim is approved or rejected.
- System will notify the user when a new found item of the same category as their lost post is added.
- System will notify the finder when someone submits a claim on their found item post.
- All notifications will be shown in a notification panel inside the application with a read/unread mark.
- User can turn on an email copy of the notifications.

---

### Feature 9

**As a registered user**

I want to see and edit my profile and my history

*so that, my contact details stay correct and I can track everything I posted or claimed.*

**Confirmation**

- User can see their name, ID, email and phone number in the profile page.
- User can edit the phone number and the profile photo, but the email and the ID cannot be changed after registration.
- System will check the new data before saving it.
- User can see the list of all lost and found items they posted, with the current status.
- User can see the list of all claims they submitted, with the approved or rejected status.
- The list can be filtered by status: Pending, Available, Claimed and Resolved.

---

### Feature 10

**As an Admin**

I want to manage the users, the posts and the categories, and see the statistics

*so that, the platform stays clean, organised and safe.*

**Confirmation**

- Admin can see the list of all registered users with their role and status.
- Admin can activate, deactivate or delete a user account, and can change a user's role (Student, Staff, Security Officer, Admin).
- Admin can view, edit or remove any lost or found post.
- Admin can add, edit or remove the item categories.
- Admin can see the total number of lost items, found items and successful claims.
- Admin can export the activity report as a CSV file.

---

### Feature Allocation

Each team member is responsible for 2 features.

| Team Member | Feature 1 | Feature 2 |
|---|---|---|
| Md Sanaul Islam Zihad | Feature 1 - Register an account | Feature 2 - Log in and log out |
| Jannatun Ferdousi | Feature 4 - Report a found item | Feature 5 - Search and filter items |
| Shahed Mehbub Shourov | Feature 6 - Claim an item | Feature 8 - Notifications |
| Natasha Anwar | Feature 9 - Profile and my history | Feature 10 - Admin management |
| Ridita Rahman | Feature 3 - Report a lost item | Feature 7 - Check and approve claims |

## 3.2 Non Functional Requirements

**Performance Requirements:**

- The system must handle a high number of users at the same time without any fault.
- Response to any kind of interaction must take no longer than 3 seconds to appear on the screen.

**Security Requirements:**

- System will use a secure database and all passwords will be stored in hashed form.
- A normal user can only edit or delete their own posts and claims, not other users' posts.
- Only the Security Officer role can approve or reject a claim.

**Error Handling:**

- The system must handle expected and unexpected errors in a way that prevents loss of information and long down time.

**Safety Requirements:**

- The system must not show any user's private contact information to another user without permission.

## 3.3 Database Requirements

- The system will keep a **Users** table with name, ID, email, hashed password, role and account status.
- The system will keep an **Items** table with item name, category, description, place, date, type (lost/found), status, photo path and the user who posted it.
- The system will keep a **Categories** table to group the items, for example Electronics, Documents, Accessories and Bags.
- The system will keep a **Claims** table with the claimant, the item, the proof of ownership, the status and the Security Officer who checked it.
- The system will keep a **Notifications** table with each notification sent to a user and a read/unread flag.
- The database will keep the relations correct between Users, Items, Claims and Categories, so an item cannot point to a category that does not exist.
- Uploaded photos will be saved in a media folder and only the file path will be saved in the database.

---

# Appendix A

# Glossary

**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out the functional and non-functional requirements, and it may include a set of use cases that describe the user interactions that the software must provide.

**Claim:** A request made by a user to take back an item that they say belongs to them.

**Claim Verification:** The process where a Security Officer checks that the person asking for an item is the real owner, before the item is handed over.

**Category:** A tag like Electronics, Documents, Accessories or Bags, used to group similar items so they are easier to search.

**MVT:** Model-View-Template, the architectural pattern used by the Django framework, where the Model holds the data, the View holds the logic and the Template shows the page to the user.
