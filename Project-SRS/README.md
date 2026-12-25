> **Direct SRS Access:** [Open Full SRS PDF (14 Pages)](./KOSHFin_SRS.pdf) | [Back to Repository](../README.md)

<div align="center">

# KOSHFIN: A UNIFIED PROPERTY AND FINANCIAL MANAGEMENT PLATFORM

### A SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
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

<img src="../Project-Report/images/aktu_logo.jpg" alt="AKTU Logo" width="140" />

**Submitted to**<br>
Department of Computer Applications<br>
KIET Group of Institutions, Ghaziabad<br>
Uttar Pradesh-201206<br>
**(December 2026)**

</div>

---

## Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [External Interface Requirements](#3-external-interface-requirements)
4. [Functional Requirements](#4-functional-requirements)
5. [Non-Functional Requirements](#5-non-functional-requirements)
6. [Data Requirements](#6-data-requirements)
7. [System Models](#7-system-models)
8. [Verification, Open Issues and Future Scope](#8-verification-open-issues-and-future-scope)

---

## 1. Introduction

KOSHFin is a web platform that joins property management and financial tracking for owners of paying guest (PG) accommodations, hostels, and messes.

### 1.1 Purpose
This Software Requirements Specification (SRS) defines the functional and non-functional requirements of KOSHFin. It is meant for the development team, the project supervisor, evaluators, and future maintainers. Its structure follows the **IEEE 830 SRS** outline.

### 1.2 Scope
The system keeps property, room, and tenant records, records income and expenses, sends rent reminders through WhatsApp, manages the mess menu and attendance, and provides dashboards, reports, and a rule-based assistant. Visitors can search for places to stay.

**Out of scope for this release:** tenant portal, role-based access, online payment collection, native mobile app, and cloud deployment.

### 1.3 Definitions and Abbreviations

| Term | Meaning |
| --- | --- |
| PG | Paying Guest accommodation |
| API / REST | Application Programming Interface / Representational State Transfer |
| JWT | JSON Web Token, used to identify a logged-in user |
| ODM | Object Document Mapper (Mongoose) |
| MERN | MongoDB, Express, React, Node.js |
| CSV | Comma Separated Values |
| UPI | Unified Payments Interface |

### 1.4 References
- KOSHFin Project Report, December 2026
- IEEE Std 830-1998, Recommended Practice for Software Requirements Specifications
- RFC 7519, JSON Web Token
- React, Express, MongoDB, Mongoose, and WhatsApp Business Platform documentation

### 1.5 How Requirements Are Written
**Shall** marks a mandatory requirement. Each requirement has a unique ID. A status note under each group says how much the current prototype already meets.

---

## 2. Overall Description

### 2.1 Product Perspective
KOSHFin is a self-contained, three-tier web application: a React frontend, an Express REST API, and a MongoDB database. It connects to external WhatsApp messaging services from the server only. Unlike general bookkeeping apps or property portals, it links rent received to tenants, dues, and income.

### 2.2 Product Functions
- Property search for visitors
- Property, room, and tenant management
- Income and expense tracking with CSV export and printable reports
- Scheduled and manual rent reminders
- Mess menu, meal attendance, and diner report
- Dashboard, rule-based assistant, and notifications
- User registration and login

### 2.3 User Classes

| User Class | Description | Access in This Release |
| --- | --- | --- |
| Property owner | Main user; manages all records | Full dashboard |
| Visitor | Looks for a PG, room, hostel, or mess | Home page search and details |
| Tenant | Pays rent and receives reminders | Messages only, no login |
| Mess staff | Needs menu and meal counts | Uses the menu and attendance screens; no separate role |
| Scheduler (system actor) | Background process | Sends due reminders |

### 2.4 Operating Environment

| Item | Requirement |
| --- | --- |
| Processor and memory | Intel Core i5 / AMD Ryzen 5 and 8 GB RAM (suggested) |
| Runtime | Node.js 20.19 or later with npm |
| Database | MongoDB, local server or Atlas |
| Client | Current Chrome, Edge, or Firefox |
| Messaging | Phone number linked by QR code, or a Twilio / Meta Cloud API gateway |

### 2.5 Design and Implementation Constraints
- JavaScript (ES modules) on both frontend and backend
- React 19, Vite, Tailwind CSS 4, Express 4, Mongoose
- `whatsapp-web.js` is unofficial; public use shall move to the official WhatsApp Business Platform
- The server must be running for reminders to be sent at the chosen time

### 2.6 Assumptions and Dependencies
- One owner uses one installation
- Phone numbers are Indian mobile numbers unless a country code is given; amounts are in rupees
- Internet is available for messaging and cloud database use
- The system does not verify payments; the owner confirms them
- Owner needs came from a study of the problem, not a formal survey, and need validation with users

---

## 3. External Interface Requirements

### 3.1 User Interfaces

| ID | Screen | The Interface Shall Provide |
| --- | --- | --- |
| UI-1 | Home | Property search, filters, and property details |
| UI-2 | Register and Login | Name, email, and password forms |
| UI-3 | Dashboard | Balance, income, rent due, expenses, and savings |
| UI-4 | Properties and Tenants | Lists with rooms, occupancy, rent, and payment status |
| UI-5 | Transactions | All entries, with CSV export |
| UI-6 | Rent and Reminders | Schedule, send, and mark as paid |
| UI-7 | Mess and Mess Reports | Weekly menu, attendance, and diner list |
| UI-8 | Reports and Assistant | Printable reports and a question box |

All owner screens shall share a sidebar layout and a common Add button.

### 3.2 Hardware Interfaces
No special hardware is required. A phone is needed only to scan the QR code that links WhatsApp.

### 3.3 Software Interfaces

| Interface | Use |
| --- | --- |
| MongoDB through Mongoose | Data storage and schema checks |
| `whatsapp-web.js` | WhatsApp linking and sending from a linked number |
| Twilio / Meta Cloud API | Alternative message gateways |
| `wa.me` link | Manual sending by the owner |

### 3.4 Communication Interfaces
- The frontend shall call the backend over a REST API with JSON bodies, under the `/api` path.
- Protected requests shall carry `Authorization: Bearer <token>`.
- The local setup uses HTTP (API on port 5000). A public deployment shall use HTTPS.
- `GET /api/health` shall report that the server is responding.

---

## 4. Functional Requirements

### 4.1 Authentication (Priority: High)

| ID | Requirement |
| --- | --- |
| FR-AUTH-1 | The system shall register a user with name, email, and password. |
| FR-AUTH-2 | The system shall reject registration with an email that already exists. |
| FR-AUTH-3 | The system shall return a JWT valid for 30 days after a correct login, and status 401 otherwise. |
| FR-AUTH-4 | The system shall let a logged-in user view and update the profile. |
| FR-AUTH-5 | The system shall reject any data request without a valid token with status 401. |
| FR-AUTH-6 | Each user shall access only their own records. |

*Status:* API ready for registration and login. Login screens are not connected, data routes are open (`FR-AUTH-5`), and records are not separated by owner (`FR-AUTH-6`).

### 4.2 Property Discovery (Priority: Medium)

| ID | Requirement |
| --- | --- |
| FR-DISC-1 | A visitor shall be able to search and filter PGs, rooms, hostels, and messes. |
| FR-DISC-2 | A visitor shall be able to open the details of a property. |

*Status:* Implemented. Counts and rating on the home page are sample values.

### 4.3 Property, Room and Tenant Management (Priority: High)

| ID | Requirement |
| --- | --- |
| FR-PROP-1 | The owner shall be able to add, view, edit, and remove a property. |
| FR-PROP-2 | The system shall calculate vacant rooms and occupancy rate from total and occupied rooms. |
| FR-ROOM-1 | The owner shall be able to add, edit, and remove rooms with floor, sharing type, rent, and capacity. |
| FR-TEN-1 | The owner shall be able to add, edit, and remove tenants with contact details, room, rent, deposit, move-in date, and lease end. |
| FR-TEN-2 | The system shall update room occupants and status when a tenant is added or removed. |
| FR-TEN-3 | The system shall reject adding a tenant to a full room. |
| FR-PROP-3 | Occupancy figures shall be derived from one source, the room records. |

*Status:* Core records implemented. `FR-TEN-3` is not yet verified. `FR-PROP-3` is not met: dashboard and property figures can differ.

### 4.4 Income and Expenses (Priority: High)

| ID | Requirement |
| --- | --- |
| FR-FIN-1 | The owner shall be able to record income or expense with title, category, method, amount, and date. |
| FR-FIN-2 | The owner shall be able to delete a transaction. |
| FR-FIN-3 | The system shall calculate total income, expenses, balance, and savings from transactions. |
| FR-FIN-4 | The system shall export transactions as a CSV file with correct columns, even when text contains commas. |
| FR-FIN-5 | The system shall show printable collection, cost, and property-wise reports. |

*Status:* Implemented. The comma case in `FR-FIN-4` is not yet tested.

### 4.5 Rent Reminders (Priority: High)

| ID | Requirement |
| --- | --- |
| FR-REM-1 | The owner shall be able to create, schedule, and delete a reminder with tenant, amount, phone, date, and time. |
| FR-REM-2 | The system shall add country code `91` to a 10-digit phone number. |
| FR-REM-3 | The scheduler shall check every 30 seconds and send due automatic reminders. |
| FR-REM-4 | Each due reminder shall be sent only once. |
| FR-REM-5 | The owner shall be able to send one reminder or several at once, or open a `wa.me` link. |
| FR-REM-6 | Payment status (`Pending`, `Overdue`, `Paid`) and message status (`Pending`, `Scheduled`, `Sent`, `Failed`) shall be kept separately. |
| FR-REM-7 | Marking a reminder as paid shall create an income transaction, update the tenant status, and add a notification. |
| FR-REM-8 | A reminder already marked paid shall not create a second income entry. |
| FR-REM-9 | A message shall be marked `Sent` only if a messaging service accepted it; otherwise `Failed`. |

*Status:* Scheduling and payment marking implemented; real delivery not tested. `FR-REM-4` and `FR-REM-8` are not yet verified. `FR-REM-9` is not met.

### 4.6 Mess Management (Priority: Medium)

| ID | Requirement |
| --- | --- |
| FR-MESS-1 | The owner shall be able to view and update the weekly menu. |
| FR-MESS-2 | The owner shall be able to record breakfast, lunch, snacks, and dinner counts. |
| FR-MESS-3 | The system shall show monthly and daily diner reports. |
| FR-MESS-4 | Diner records and attendance history shall be saved in the database. |

*Status:* Menu and attendance implemented. The diner list is sample data held in the browser (`FR-MESS-4` not met).

### 4.7 Assistant and Notifications (Priority: Low)

| ID | Requirement |
| --- | --- |
| FR-AST-1 | The assistant shall answer questions on cash flow, vacancy, reminders, and utility savings using fixed rules and database totals. |
| FR-AST-2 | The assistant shall reject an empty message with status 400. |
| FR-NOT-1 | The system shall record notifications for payments and reminders. |
| FR-NOT-2 | The owner shall be able to mark one or all notifications as read. |

*Status:* Implemented. The assistant is keyword-based, not a trained AI model.

---

## 5. Non-Functional Requirements

| ID | Area | Requirement | Present Position |
| --- | --- | --- | --- |
| NFR-SEC-1 | Security | Passwords shall be stored only as salted bcrypt hashes. | Met |
| NFR-SEC-2 | Security | All data routes shall verify the token. | Not met |
| NFR-SEC-3 | Security | Secrets and service keys shall be kept in environment variables, never in the browser or repository. | Keys used server-side; repository not reviewed |
| NFR-PERF-1 | Performance | List APIs shall return results page by page, with indexes on frequently searched fields. | Not met |
| NFR-PERF-2 | Performance | Common API requests should respond within 2 seconds under normal load (proposed target). | Not measured |
| NFR-REL-1 | Reliability | Failed messages shall be reported clearly. | Needs improvement |
| NFR-REL-2 | Reliability | Multi-record payment updates shall succeed or fail together. | Not met |
| NFR-REL-3 | Reliability | Scheduled reminders shall survive a server restart. | Not verified |
| NFR-USE-1 | Usability | Common tasks shall be reachable from the sidebar, using owner-friendly terms. | Provided |
| NFR-USE-2 | Accessibility | Screens should support keyboard use and screen readers. | Not evaluated |
| NFR-MNT-1 | Maintainability | Routes, controllers, services, and models shall remain separate; lint errors shall be cleared. | Layers provided; 120 ESLint errors |
| NFR-POR-1 | Portability | The system shall run on common computers and current browsers. | Run locally |

### 5.1 Privacy and Legal
- Tenants shall be told what personal data is stored and why.
- Messages shall be sent only to people who agreed to receive them, with a way to opt out.
- Applicable data protection law and messaging and payment service terms shall be reviewed before public launch.
- Regular backups and a tested restore method shall be in place.

---

## 6. Data Requirements

Data is stored in eight MongoDB collections defined by Mongoose schemas.

| Collection | Key Fields | Required Fields |
| --- | --- | --- |
| User | `name`, `email` (unique), `password` hash, `phone`, `role`, `upiId`, reminder settings | `name`, `email`, `password` |
| Property | `id`, `name`, `type`, `address`, `city`, `totalRooms`, `price`, `amenities` | `name`, `type` |
| Room | `id`, `propertyId`, `floor`, `type`, `rent`, `capacity`, `occupants`, `status` | None |
| Tenant | `id`, `name`, `phone`, `propertyId`, `room`, `monthlyRent`, `deposit`, `leaseEnd`, `status` | `name` |
| Transaction | `id`, `title`, `type`, `category`, `method`, `amount`, `date` | `title`, `type`, `amount` |
| Reminder | `id`, `tenantId`, `tenantName`, `amount`, `scheduledDateTime`, `status`, `whatsappStatus` | `tenantName`, `amount` |
| MessMenu | `days`, `todayAttendance` (four meals) | None |
| Notification | `id`, `title`, `message`, `type`, `read` | `title`, `message` |

### 6.1 Data Rules

| ID | Requirement |
| --- | --- |
| DR-1 | Transaction type shall be `income` or `expense`. |
| DR-2 | Amounts and rents shall not be negative. |
| DR-3 | Phone numbers and email addresses shall be checked for valid format. |
| DR-4 | Record IDs shall be unique even when two requests arrive at the same moment. |
| DR-5 | Property, tenant, transaction, and related records shall carry an owner (user) reference. |
| DR-6 | Sample default values (names, city, UPI ID) shall be removed before real use. |

*Status:* `DR-1` is met by the schema. `DR-2` to `DR-6` are pending.

---

## 7. System Models

### 7.1 Architecture

```mermaid
flowchart LR
    PT["Presentation Tier (React, Vite, Tailwind CSS)"] <--> AT["Application Tier (Node.js, Express REST API)"]
    AT <--> DT["Data Tier (MongoDB, Mongoose)"]
    AT --> SS["Services & Scheduler (checks every 30 seconds)"]
    SS --> WS["WhatsApp Services (Web, Twilio, Meta API)"]
```

Requests pass through CORS and JSON parsing, then route, controller, and Mongoose model.

### 7.2 Rent Reminder Workflow

```mermaid
flowchart LR
    A["Owner schedules reminder"] --> B["Scheduler finds it due"]
    B --> C["Message sent: Sent or Failed"]
    C --> D["Tenant pays by cash or UPI"]
    D --> E["Owner presses Paid"]
    E --> F["Income entry, tenant status, notification updated"]
```

Payment status stays `Pending` or `Overdue` until the owner confirms. This is the required behaviour, including the `Failed` status of `FR-REM-9`.

### 7.3 Main Use Cases

| Item | Add a Tenant | Record a Rent Payment |
| --- | --- | --- |
| Actor | Property owner | Property owner |
| Precondition | Property and room exist | A pending or overdue reminder exists |
| Main steps | Enter details, choose room, save | Choose reminder, press Paid |
| System action | Saves tenant, updates room | Creates income, updates statuses |
| Exception | Missing required data: record rejected | Wrong payment mark: corrected manually, no reversal function |

### 7.4 Data Relationships
- A property has many rooms and tenants, linked by `propertyId`.
- A tenant can have many reminders, linked by `tenantId`.
- A paid reminder creates one income transaction.
- `User` and `MessMenu` are not yet linked to other records.

Links are held as numbers or names and are not enforced by the database.

---

## 8. Verification, Open Issues and Future Scope

### 8.1 Test Results
Of 12 API test cases, **10 passed and 2 failed**; the frontend production build passed. No load, security, or field testing was done.

| Open Defect | Affects | Action |
| --- | --- | --- |
| Data routes are open to requests without login | `FR-AUTH-5`, `NFR-SEC-2` | Apply token check to routes |
| Dashboard and property occupancy differ | `FR-PROP-3` | Calculate from room records |
| Message marked Sent without a gateway | `FR-REM-9` | Record Failed or Not sent |
| ESLint reports 120 frontend errors | `NFR-MNT-1` | Correct module by module |

### 8.2 Acceptance Tests Still to Run

| Test | Expected Behaviour | Requirement |
| --- | --- | --- |
| Add a transaction without an amount | Rejected | `DR`, `FR-FIN-1` |
| Enter a negative rent amount | Rejected | `DR-2` |
| Use an expired token | Status 401 | `FR-AUTH-5` |
| Read another owner's records | Refused | `FR-AUTH-6` |
| Send a reminder with no gateway linked | Shown as Failed | `FR-REM-9` |
| Run the scheduler twice for one reminder | One message only | `FR-REM-4` |
| Mark a reminder paid twice | One income entry only | `FR-REM-8` |
| Add a tenant to a full room | Rejected | `FR-TEN-3` |
| Export a title containing a comma | CSV columns stay correct | `FR-FIN-4` |
| Restart the server before a due time | Reminder still sent | `NFR-REL-3` |

### 8.3 Future Scope

| Phase | Main Work |
| --- | --- |
| 1 | Route protection, owner-wise data, correct message status |
| 2 | Unit tests, input checks, paging, and backups |
| 3 | Tenant portal, receipts, and saved diner history |
| 4 | Payment gateway and official messaging platform |
| 5 | Mobile application and map-based search |
