# KOSHFin

**KOSHFin** is a unified property and financial management platform built with the **MERN stack** (MongoDB, Express, React 19, Node.js, Vite, Tailwind CSS v4), featuring PG and hostel discovery, room and tenant management, automated WhatsApp rent reminders, income and expense tracking, mess management, and financial analytics.

---

## Project Documentation & Deliverables

| Deliverable | View Directly on GitHub | Direct PDF Viewer |
| --- | --- | --- |
| **Project Report (60 Pages)** | [Open Project-Report/](./Project-Report/) | [KOSHFin_Project_Report.pdf](./Project-Report/KOSHFin_Project_Report.pdf) |
| **Project Presentation (12 Slides)** | [Open Project-PPT/](./Project-PPT/) | [KOSHFin_Presentation.pdf](./Project-PPT/KOSHFin_Presentation.pdf) |
| **Software Requirements Specification (14 Pages, IEEE 830)** | [Open Project-SRS/](./Project-SRS/) | [KOSHFin_SRS.pdf](./Project-SRS/KOSHFin_SRS.pdf) |

---

## Repository Structure

- [`Backend/`](./Backend/) — Node.js + Express 4 REST API, Mongoose models, controllers, WhatsApp reminder scheduler (`whatsapp-web.js` / Twilio / Meta Cloud API), and seed scripts.
- [`Frontend/`](./Frontend/) — React 19 + Vite + Tailwind CSS v4 web application (public property discovery + owner dashboard, properties, rooms, tenants, transactions, reminders, mess management, reports, and portfolio assistant).
- [`Project-Report/`](./Project-Report/) — 60-page Major Project-1 report, extracted diagrams, and UI screenshots.
- [`Project-PPT/`](./Project-PPT/) — 12-slide presentation deck with inline slide previews.
- [`Project-SRS/`](./Project-SRS/) — 14-page IEEE 830 Software Requirements Specification.

---

## Local Setup & Running

### Prerequisites
- **Node.js** 20.19+ with `npm`
- **MongoDB** (local server or MongoDB Atlas)

### 1. Start the Backend (`http://localhost:5000`)
```bash
cd Backend
npm install
cp .env.example .env   # configure MONGODB_URI and JWT_SECRET
npm run seed           # optional: seed demo data
npm run dev
```

### 2. Start the Frontend (`http://localhost:5173`)
```bash
cd Frontend
npm install
npm run dev
```
