# SmartOPD-AI
AI-powered OPD Management System for optimizing patient flow, reducing waiting time, managing appointment queues, and providing real-time operational insights through intelligent patient assistance, receptionist tools, and hospital administration analytics.
# 🏥 SmartOPD AI – Intelligent OPD Management System

### 🚀 AI-Powered Patient Flow & Hospital Operations Optimization

SmartOPD AI is a web-based intelligent OPD management system developed for **Aarogya Multispeciality Hospital**. The project focuses on improving outpatient department (OPD) operations through AI-assisted patient communication, token management, queue monitoring, and hospital operational analytics.

The system aims to support better patient experiences, reduce operational bottlenecks, and help hospital administrators make data-driven decisions.

---

## 🎯 Project Objectives

- Improve outpatient department patient flow.
- Monitor and manage OPD waiting times.
- Provide intelligent patient assistance.
- Optimize scheduled appointments and walk-in queues.
- Identify department-wise operational bottlenecks.
- Support hospital administrators with data-driven insights.
- Improve communication between patients, receptionists, and hospital administration.

## ✨ Key Features

### 1️⃣ Patient Assistant
- Synthetic appointment and token ID lookup.
- Estimated waiting-time information.
- OPD department and room navigation.
- Simple English and Hinglish communication.
- Pre-consultation checklist.
- Emergency escalation alerts.
- Medical advice and medication recommendation guardrails.

### 2️⃣ Receptionist Dashboard
- Live synthetic OPD queue monitoring.
- Department-wise patient filtering.
- Scheduled and walk-in patient tracking.
- Waiting-time alerts for patients waiting over 30 minutes.
- Senior citizen and mobility assistance priority tagging.
- AI-assisted delay announcement generation.
- Human approval before publishing lobby announcements.

### 3️⃣ Hospital Administration Dashboard
- Seven hospital operational KPIs.
- Department-wise average waiting-time comparison.
- Scheduled vs. walk-in patient analysis.
- Hourly OPD arrival and congestion visualization.
- AI-based operational bottleneck advisor.
- Synthetic dataset explorer.
- CSV export and dataset upload functionality.

## 📊 Dataset Overview

The application uses a **synthetic dataset of 500 OPD visits** for academic and demonstration purposes.

| Parameter | Details |
|---|---|
| Total OPD Visits | 500 |
| Scheduled Appointments | 225 |
| Walk-in Patients | 275 |
| Hospital Departments | 5 |
| Data Type | Synthetic |
| Dataset Generation | Deterministic seeded generation |

### 🏥 Departments Covered

- General Medicine
- Orthopaedics
- Paediatrics
- Cardiology
- Gynaecology

### 📈 Dataset Parameters

- Visit ID
- Appointment ID
- Token Number
- Visit Type
- Department
- Arrival Time
- Waiting Time
- Consultation Time
- Turnaround Time (TAT)
- Patient Status
- Late Flag
- Priority
- Customer Satisfaction Score (CSAT)

## 🛠️ Technology Stack

- **HTML5** – Web application structure.
- **CSS3** – Responsive user interface and styling.
- **JavaScript** – Application logic and interactive features.
- **Google Gemini API (Optional)** – Live AI-assisted operational queries.
- **CSV** – Dataset upload and export.
- **SVG/CSS Charts** – Operational data visualization.

## 🧠 AI & Patient Safety Approach

SmartOPD AI follows a human-centered approach to healthcare automation.

Its built-in safety mechanisms include:

- Emergency keyword detection and escalation.
- Prevention of medical diagnosis and medicine recommendations.
- Personal information protection reminders.
- Non-clinical operational assistance.
- Human-in-the-loop approval for public announcements.
- Built-in operational response engine with optional Gemini integration.

**Important:** This application is designed for operational assistance, not clinical decision-making.

## ⚙️ How to Run the Project

No complex installation is required.

1. Download or clone this repository.
2. Open the project folder.
3. Locate `ai_studio_code.html`.
4. Open the HTML file in Google Chrome or another modern web browser.
5. Explore the Patient Assistant, Receptionist Desk, and Hospital Admin Dashboard.

### Optional Gemini Integration

1. Open the AI Engine Configuration option.
2. Enter your Google AI Studio Gemini API key.
3. Enable live Gemini integration.
4. Use the operational assistant for supported queries.

**Security Note:** Avoid exposing API keys in publicly shared source code. For production deployment, use a secure backend to manage API credentials.

## 📌 Project Applications

This project demonstrates potential applications of AI in:

- Hospital Operations Management
- OPD Patient Flow Optimization
- Healthcare Process Automation
- Patient Experience Improvement
- Hospital Administration Analytics
- Digital Health Management

## ⚠️ Disclaimer

This is an academic simulation and demonstration project. It uses synthetic patient records and does not represent actual hospital patients or clinical outcomes.

It is not intended for real-world clinical diagnosis, treatment recommendations, or deployment without appropriate validation, privacy safeguards, security testing, and regulatory review.

## 👨‍💻 Author

**Adarsh Yadav**

MBA Healthcare Management | B.Pharm Graduate

Interested in:
- Digital Health
- AI in Healthcare
- Hospital Operations
- Healthcare Analytics
- Patient Safety & Process Optimization

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.

**Making Hospital Operations Smarter with AI.** 🏥🤖
