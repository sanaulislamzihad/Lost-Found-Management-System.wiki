# Lost & Found Management System

A web application for a university campus, where somebody who has lost something and somebody who has picked it up can find each other, and where a Security Officer checks every claim before an item is handed over.

Built with **Python / Django** using the **MVT (Model–View–Template)** pattern, for **CSE-327 Software Engineering** at **North South University**.

---

## Why this project exists

On a campus, a lost wallet usually travels by word of mouth. Somebody picks it up, hands it to a friend or leaves it at a desk, and the owner never hears about it. There is no single place to look, no way to prove an item is yours, and no record of who handed what to whom.

This system puts all of that in one place:

- **One place to look.** Every lost report and every found report is a post that anybody can search by name, category, place or date.
- **Proof before handover.** An item is not simply given to whoever asks for it. A claimant has to write down something only the real owner would know, and a Security Officer reads that proof beside the item before deciding.
- **Nobody has to keep checking.** The system writes to people when a claim is decided, when somebody claims their found item, or when an item like the one they lost is handed in.
- **A record that stays.** Every post, claim and decision is kept, so the Admin can see what the platform is doing and export the activity as a CSV file.

---

## Screenshot

![Home page](https://raw.githubusercontent.com/wiki/sanaulislamzihad/Lost-Found-Management-System/screenshots/home.png)

---

## The ten features

Each feature is a Django app of its own, so two people never have to write in the same file. The confirmation points a tester has to check for each one are in the [SRS](SRS.md).

| # | Feature | What it does | Built by |
|---|---|---|---|
| 1 | **Register an account** | Opens an account with a full name, university or employee ID, email and password. The email is also the username. Passwords are stored hashed. | Zihad |
| 2 | **Log in and log out** | Signs a member in and out. A wrong email and a wrong password give the same message, so a stranger cannot learn which emails exist. Five wrong tries shut the account for fifteen minutes. | Zihad |
| 3 | **Report a lost item** | Posts something you have lost, with a photo if you have one. The post starts as *Pending*, and you can edit it, take it down, or mark it *Resolved* once you have the item back. | Ridita |
| 4 | **Report a found item** | Posts something you have picked up. The post starts as *Available* so others can claim it, and closes by itself once a claim is approved. | Jannatul |
| 5 | **Search and filter items** | Searches every post by item name, category or any word in the description, and narrows the list by category, place, type and a date range. All of them work together. | Jannatul |
| 6 | **Claim an item** | Says a found item is yours and sends the proof of ownership to the security office. One live claim per person per item. | Shourov |
| 7 | **Check and approve claims** | The Security Officer's queue. The proof sits beside the item details, and approving one claim closes the item and every other claim on it. Rejecting needs a written reason. | Ridita |
| 8 | **Notifications** | Tells people what happened: a claim was decided, somebody claimed your found item, or an item like the one you lost turned up. Read and unread are marked, and an email copy can be switched on. | Shourov |
| 9 | **Profile and my history** | Your details, your phone number and photo, and everything you have posted or claimed, filtered by status. Email and ID are locked after registration. | Natasha |
| 10 | **Admin management** | Members and their roles, every post, the item categories, the statistics of the whole system, and the activity report as a CSV file. | Natasha |

---

## The four roles

| Role | What they can do |
|---|---|
| **Student / Staff** | Post lost and found items, search, claim, follow their own history |
| **Security Officer** | Everything above, plus the claim queue at `/verify` |
| **Admin** | Everything above, plus the management pages at `/manage` |

---

## Demo accounts

The database file is not kept in the repository, so a fresh clone starts with no accounts. One command makes an account for each role:

```
python manage.py createdemousers
```

| Role | Email | Password |
|---|---|---|
| **Admin** | `admin@northsouth.edu` | `admin123456` |
| **Security Officer** | `officer@northsouth.edu` | `officer123456` |
| **Student** | `student@northsouth.edu` | `student123456` |

These are demo accounts for running the project locally. They use weak, published passwords on purpose, so that anybody marking the project can log in.

---

## Project Documentation

- [Software Requirements Specification](SRS.md) — all ten features with their confirmation points
- [Draft UI](Draft-UI.md) — the hand-drawn screens the pages were built from
- [Architectural Pattern](Architectural-Pattern.md) — why Django's MVT, and how it maps to this system
- [Coding Standard](Coding-Standard-1.md) — PEP 8, and how we apply it
- [Documentation Tool: Sphinx](Documentation-Tool-Sphinx.md) — how the source-level docs are generated

## Meetings

- [Meeting Agenda 1](Meeting-Agenda-1.md) · [Meeting Minutes 1](Meeting-Minutes-1.md) — language and framework chosen, features divided
- [Meeting Agenda 2](Meeting-Agenda-2.md) · [Meeting Minutes 2](Meeting-Minutes-2.md) — coding standard, documentation tool, UI drafts
- [Meeting Agenda 3](Meeting-Agenda-3.md) · [Meeting Minutes 3](Meeting-Minutes-3.md) — unit testing tool, coding and testing allocated

---

## Team

| Member | Features |
|---|---|
| Md Sanaul Islam Zihad | 1 — Register an account · 2 — Log in and log out |
| Jannatun Ferdousi | 4 — Report a found item · 5 — Search and filter items |
| Shahed Mehbub Shourov | 6 — Claim an item · 8 — Notifications |
| Natasha Anwar | 9 — Profile and my history · 10 — Admin management |
| Ridita Rahman | 3 — Report a lost item · 7 — Check and approve claims |

---

The source code is at **[Lost-Found-Management-System](https://github.com/sanaulislamzihad/Lost-Found-Management-System)**.
