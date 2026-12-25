> **Direct Report Access:** [Open Full PDF Report (60 Pages)](./KOSHFin_Project_Report.pdf) | [Back to Repository](../README.md)

<div align="center">

# KOSHFIN: A UNIFIED PROPERTY AND FINANCIAL MANAGEMENT PLATFORM

### A PROJECT REPORT
for
### Major Project-1 (CA301P)
**Session (2026–27)**

**Submitted by**<br>
Hemant Singh (`202510116100106`)<br>
Gaurav Gupta (`202510116100096`)<br>
Faisal Khan (`202510116100093`)<br>
Faisal Khan (`202510116100094`)

*Submitted in partial fulfilment of the Requirements for the Degree of*

### MASTER OF COMPUTER APPLICATION

Under the Supervision of<br>
**Vijay Kumar**<br>
**Assistant Professor**

<img src="./images/aktu_logo.jpg" alt="AKTU Logo" width="150" />

**Submitted to**<br>
Department of Computer Applications<br>
KIET Group of Institutions, Ghaziabad<br>
Uttar Pradesh-201206<br>
**(December 2026)**

</div>

---

## Certificate

Certified that **Hemant Singh** (`202510116100106`), **Gaurav Gupta** (`202510116100096`), **Faisal Khan** (`202510116100093`), and **Faisal Khan** (`202510116100094`) have carried out the project work titled *"KOSHFin: A Unified Property and Financial Management Platform"* (CA301P) for Master of Computer Application from KIET Group of Institutions (an Autonomous college) under Dr. A.P.J. Abdul Kalam Technical University (AKTU), Lucknow under supervision.

| Role | Name & Designation |
| --- | --- |
| **Supervisor** | Vijay Kumar, Assistant Professor, Department of Computer Applications, KIET Group of Institutions, Ghaziabad |
| **Dean (MCA)** | Dr. Sachin Malhotra, Professor and Dean, Department of Computer Applications, KIET Group of Institutions, Ghaziabad |

---

## Abstract

KOSHFin is a web-based property and financial management platform for owners of paying guest (PG) accommodations, hostels, and messes, with a public page for people looking for a place to stay. It joins property and room records, tenant details, rent reminders, mess management, income and expense tracking, and reports in one place.

The frontend is built with **React, Vite, and Tailwind CSS**. The backend uses **Node.js and Express**, and data is stored in **MongoDB** through **Mongoose**. Passwords are hashed with **bcrypt** and **JSON Web Tokens (JWT)** are issued at login. Rent reminders can be sent through **WhatsApp** by a background scheduler.

Twelve API test cases were run: ten passed and two failed (concerning route protection and occupancy figure sync, documented honestly in Chapter 9).

**Keywords:** property management, PG and hostel, rent tracking, financial management, WhatsApp reminders, mess management, MERN stack

---

## Table of Contents

| Ch. | Title | Report Page |
| --- | --- | --- |
| — | [Abstract](#abstract) | ii |
| — | [List of Abbreviations](#list-of-abbreviations) | vii |
| 1 | [Introduction](#chapter-1-introduction) | 1 |
| 2 | [Introduction to Existing System](#chapter-2-introduction-to-existing-system) | 4 |
| 3 | [Proposed System](#chapter-3-proposed-system) | 7 |
| 4 | [System Architecture](#chapter-4-system-architecture) | 10 |
| 5 | [Technology Stack](#chapter-5-technology-stack) | 14 |
| 6 | [System Design](#chapter-6-system-design) | 17 |
| 7 | [Implementation](#chapter-7-implementation) | 22 |
| 8 | [Application Demonstration / Screenshots](#chapter-8-application-demonstration--screenshots) | 33 |
| 9 | [Testing](#chapter-9-testing) | 41 |
| 10 | [Results and Analysis](#chapter-10-results-and-analysis) | 44 |
| 11 | [Conclusion](#chapter-11-conclusion) | 46 |
| 12 | [Future Scope](#chapter-12-future-scope) | 48 |
| 13 | [References](#chapter-13-references) | 50 |

> For the complete 60-page formatted text including all code listings and schema tables, open **[KOSHFin_Project_Report.pdf](./KOSHFin_Project_Report.pdf)**.

---

## List of Abbreviations

| Abbreviation | Full Form |
| --- | --- |
| AI | Artificial Intelligence |
| API | Application Programming Interface |
| CORS | Cross-Origin Resource Sharing |
| CSV | Comma Separated Values |
| DFD | Data Flow Diagram |
| ER | Entity Relationship |
| HTTP | Hypertext Transfer Protocol |
| JSON | JavaScript Object Notation |
| JWT | JSON Web Token |
| MCA | Master of Computer Application |
| MERN | MongoDB, Express, React, Node.js |
| ODM | Object Document Mapper |
| PG | Paying Guest |
| QR | Quick Response |
| REST | Representational State Transfer |
| UML | Unified Modeling Language |
| UPI | Unified Payments Interface |

---

## Chapter 1: Introduction

Paying guest (PG) accommodations, hostels, shared rooms, and messes are commonly managed through scattered registers, spreadsheets, and manual chat messages. **KOSHFin** unifies property operations and financial tracking into a single web application with a public discovery page for prospective residents.

### Aims and Objectives
- Browse and filter PGs, rooms, hostels, and messes on a public discovery page.
- Maintain records of properties, rooms (floor, sharing type, rent, occupancy), and tenants.
- Record income and expenses and compute net savings automatically.
- Track pending rent and dispatch scheduled reminders via WhatsApp.
- Manage weekly mess menus and daily meal attendance.
- Provide dashboards, CSV/printable reports, and a rule-based portfolio assistant.
- Provide user registration and login with bcrypt password hashing and JWT authentication.

### Hardware & Software Requirements

| Item | Requirement |
| --- | --- |
| Processor | Intel Core i5, AMD Ryzen 5 or similar (suggested) |
| Memory | 8 GB RAM (suggested) |
| Runtime | Node.js 20.19 or later with npm |
| Database | MongoDB (local server or Atlas cloud) |
| Browser | Current version of Chrome, Edge, or Firefox |
| WhatsApp | A phone number to link by QR code (for real messages) |
| Editor | Visual Studio Code or similar editor |

---

## Chapter 2: Introduction to Existing System

| Task | Registers & Spreadsheets | General Tools | KOSHFin |
| --- | --- | --- | --- |
| Room and tenant records | Manual | Usually not the focus | Included |
| Rent reminders | Sent by hand | Depends on the tool | Scheduled (every 30s check) |
| Income on payment | Typed again | Depends on the tool | Automatic ledger entry |
| Mess menu & attendance | Separate paper | Usually not the focus | Included |
| Cost of use | Low | Free or paid plans | Local prototype |

---

## Chapter 3: Proposed System

### Key Functional Requirements

| ID | Requirement | Module |
| --- | --- | --- |
| FR1 | Register a user and check login details | Authentication |
| FR2 | Add, edit, view, and remove a property | Property |
| FR3 | Add and update rooms with floor, sharing type, and rent | Rooms |
| FR4 | Add a tenant and assign a room | Tenants |
| FR5 | Record an income or expense entry | Finance |
| FR6 | Export transactions as a CSV file | Finance |
| FR7 | Schedule a rent reminder for a date and time | Reminders |
| FR8 | Mark a reminder as paid and create an income entry | Reminders |
| FR9 | Maintain the weekly menu and meal attendance | Mess |
| FR10 | Answer common money questions | Assistant |
| FR11 | Show notifications about payments and reminders | Notifications |

---

## Chapter 4: System Architecture

KOSHFin follows a three-tier architecture: **React + Vite** (Presentation Tier), **Express REST API** with routes/controllers/services (Application Tier), and **MongoDB via Mongoose** (Data Tier), alongside server-side **WhatsApp messaging services** (WhatsApp Web, Twilio, Meta Cloud API).

![Figure 4.1: System Architecture](./images/fig_4_1_system_architecture.png)

*Figure 4.1: System architecture*

---

## Chapter 5: Technology Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Frontend | React 19, Vite, Tailwind CSS 4 | User interface and build |
| Routing | React Router | Page navigation |
| Visuals | Lucide React, React Slick | Icons and sliders |
| Backend | Node.js, Express 4 | REST API |
| Database | MongoDB with Mongoose | Document storage and schemas |
| Security | jsonwebtoken, bcryptjs, cors | Tokens, password hashing, CORS |
| Messaging | whatsapp-web.js, qrcode, Twilio, Meta Cloud API | WhatsApp linking and rent reminders |
| Logging & Tools | Morgan, npm, ESLint, Git | Request logs, packages, and checks |

---

## Chapter 6: System Design

### 6.1 Use Case Diagram
![Figure 6.1: Use Case Diagram](./images/fig_6_1_use_case.png)

*Figure 6.1: Use case diagram*

### 6.2 Data Flow Diagrams (Context & Level 1)
![Figure 6.2: Context Level DFD](./images/fig_6_2_context_dfd.png)

*Figure 6.2: Context level DFD*

![Figure 6.3: Level 1 DFD](./images/fig_6_3_level_1_dfd.png)

*Figure 6.3: Level 1 DFD*

### 6.3 Entity-Relationship (Data Relationship) Diagram
![Figure 6.4: Data Relationship Diagram](./images/fig_6_4_er_diagram.png)

*Figure 6.4: Data relationship diagram*

### 6.4 UML Diagrams (Activity & State)
![Figure 6.5: Activity Diagram of a Scheduled Reminder](./images/fig_6_5_activity_reminder.png)

*Figure 6.5: Activity diagram of a scheduled reminder*

![Figure 6.6: State Diagram of a Rent Reminder](./images/fig_6_6_state_reminder.png)

*Figure 6.6: State diagram of a rent reminder*

---

## Chapter 7: Implementation

- **Database Collections (8 Mongoose Models):** `User`, `Property`, `Room`, `Tenant`, `Transaction`, `Reminder`, `MessMenu`, and `Notification`.
- **REST API Modules (`/api/*`):** `health`, `auth`, `properties`, `rooms`, `tenants`, `transactions`, `reminders`, `mess`, `notifications`, `summary`, `ai`, and `whatsapp`.
- **Key Selected Endpoints:**

| Endpoint | Purpose |
| --- | --- |
| `POST /api/auth/register` | Create a new user account (bcrypt hashed password) |
| `POST /api/auth/login` | Verify credentials and return a 30-day JWT |
| `POST /api/tenants` | Add a tenant and auto-update room occupants/status |
| `PUT /api/reminders/:id/schedule` | Set date and time for automated WhatsApp dispatch |
| `POST /api/reminders/:id/send-whatsapp` | Send one rent reminder immediately |
| `POST /api/reminders/send-bulk-whatsapp` | Dispatch reminders in bulk |
| `PUT /api/reminders/:id/pay` | Mark reminder as paid and auto-create income ledger entry |
| `GET /api/summary` | Calculate live income, expense, dues, and net savings |
| `POST /api/ai/chat` | Return rule-based financial & occupancy insights |
| `GET /api/whatsapp/status` | Check linked WhatsApp session state |

---

## Chapter 8: Application Demonstration / Screenshots

### 8.1 Public & Authentication Screens

![Figure 8.1: Home Page](./images/fig_8_1_home_page.png)

*Figure 8.1: Home page*

![Figure 8.2: Registration Page](./images/fig_8_2_registration_page.png)

*Figure 8.2: Registration page*

![Figure 8.3: Login Page](./images/fig_8_3_login_page.png)

*Figure 8.3: Login page*

### 8.2 Owner Portal & Core Functionality

![Figure 8.4: Owner Dashboard](./images/fig_8_4_owner_dashboard.png)

*Figure 8.4: Owner dashboard*

![Figure 8.5: Property Screen](./images/fig_8_5_property_screen.png)

*Figure 8.5: Property screen*

![Figure 8.6: Tenants Screen](./images/fig_8_6_tenants_screen.png)

*Figure 8.6: Tenants screen*

![Figure 8.7: Transactions Screen](./images/fig_8_7_transactions_screen.png)

*Figure 8.7: Transactions screen*

![Figure 8.8: Rent and Reminders Screen](./images/fig_8_8_rent_reminders_screen.png)

*Figure 8.8: Rent and reminders screen*

![Figure 8.9: Mess Management Screen](./images/fig_8_9_mess_management_screen.png)

*Figure 8.9: Mess management screen*

![Figure 8.10: Mess Reports Screen](./images/fig_8_10_mess_reports_screen.png)

*Figure 8.10: Mess reports screen*

![Figure 8.11: Reports Screen](./images/fig_8_11_reports_screen.png)

*Figure 8.11: Reports screen*

![Figure 8.12: Assistant Screen](./images/fig_8_12_assistant_screen.png)

*Figure 8.12: Assistant screen*

---

## Chapter 9: Testing

| No. | Test Case | Expected Result | Result |
| --- | --- | --- | --- |
| 1 | Register a new user | Account created, password not returned | Pass |
| 2 | Register the same email again | Request is rejected | Pass |
| 3 | Login with a wrong password | Status 401 | Pass |
| 4 | Login with correct details | Token is returned | Pass |
| 5 | Add property with 10 rooms, 6 occupied | 4 vacant, 60% occupancy | Pass |
| 6 | Add tenants to a double room | Room becomes Occupied when full | Pass |
| 7 | Remove one of the two tenants | Room becomes Available | Pass |
| 8 | Reminder with a 10-digit number | Country code `91` is added | Pass |
| 9 | Mark reminder as paid | Income entry added, dues updated | Pass |
| 10 | Empty message to assistant | Status 400 | Pass |
| 11 | Read tenant list without login | Request is rejected | Fail |
| 12 | Dashboard occupancy against property record | Both show the same value | Fail |

**Summary:** 10 of 12 API test cases passed; frontend production build succeeded (`1/1`). The two failed cases (applying auth middleware to data routes and computing occupancy from a single source) are documented for Phase 1 remediation.

---

## Chapter 10: Results and Analysis

| Area | Strength | Limitation |
| --- | --- | --- |
| Integration | Payment updates related records automatically | No multi-document atomic transaction yet |
| Reminders | Scheduled and manual `wa.me` options | Real gateway delivery not field-tested |
| Security | Hashed passwords (bcrypt) and JWT tokens | Data routes currently unprotected |
| Mess | Menu and attendance managed in one place | Diner list held in browser state |
| Assistant | Uses live stored totals | Rule/keyword-based replies |
| Deployment | Runs cleanly on a local computer | Not hosted publicly yet |

---

## Chapter 11: Conclusion

KOSHFin demonstrates a working MERN prototype that unites PG/hostel property operations, tenant assignments, WhatsApp rent reminders, mess tracking, and financial ledger management in one web application—eliminating repeated manual entry when rent is paid.

---

## Chapter 12: Future Scope

| Phase | Main Work | Expected Outcome |
| --- | --- | --- |
| 1 | Route protection, owner-wise data isolation, accurate message status | Safe basic use |
| 2 | Unit tests, input validation checks, pagination, and backups | Stable records |
| 3 | Tenant portal, rent receipts, and persisted mess diner history | Better tenant service |
| 4 | UPI payment gateway and official WhatsApp Business Platform | Smoother collection |
| 5 | Mobile application and map-based property search | Wider access |

---

## Chapter 13: References

1. Express.js Documentation — https://expressjs.com
2. React Documentation (Meta Open Source) — https://react.dev
3. MongoDB Documentation — https://www.mongodb.com/docs
4. Mongoose Documentation — https://mongoosejs.com/docs
5. Node.js Documentation (OpenJS Foundation) — https://nodejs.org
6. Vite Documentation — https://vite.dev
7. Tailwind CSS Documentation — https://tailwindcss.com/docs
8. Jones, M., Bradley, J., & Sakimura, N. (2015). JSON Web Token (JWT), RFC 7519. IETF.
9. Provos, N., & Mazières, D. (1999). A future-adaptable password scheme. USENIX ATC.
10. whatsapp-web.js Library Documentation — https://wwebjs.dev
11. Meta WhatsApp Business Platform Documentation — https://developers.facebook.com/docs/whatsapp
12. Twilio WhatsApp API Documentation — https://www.twilio.com/docs/whatsapp
13. RentOk (2026). How to send automatic rent reminders on WhatsApp — https://rentok.com/blogs/market-trends/how-to-send-automatic-rent-reminders-on-whatsapp
