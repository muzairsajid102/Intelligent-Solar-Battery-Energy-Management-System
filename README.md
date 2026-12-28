# ☀️ Intelligent Solar-Battery Energy Management System

**CSC-225 Software Engineering — Complex Computing Project**  
**Department of Computer Sciences, Namal University, Mianwali, Pakistan**

An interactive software prototype that simulates and optimizes domestic electricity dispatch among **solar panels**, **battery storage**, and the **WAPDA grid** for Pakistani households.

---

## 🎨 Interactive Prototype

🔗 **Live Figma Prototype**

https://math-peace-94250188.figma.site/

The prototype opens directly in the browser—**no Figma account or login is required.**

It includes:

- Energy Overview
- Backup & Outages
- Energy History
- Tariffs & Costs
- Compare Modes
- Decision Log
- Alerts
- System Settings
- Demo Profiles

---

# 📌 Project Overview

Residential solar installations in Pakistan often rely on manual switches or static inverter rules. These fixed settings ignore changing household load, cloudy weather, and upcoming load shedding.

As a result:

- WAPDA power may be used while battery charge is still available.
- The battery may discharge during non-critical hours.
- The battery may become empty before scheduled load shedding begins.

The **Intelligent Solar-Battery Energy Management System** solves this problem through a **simulation-based web application**.

Without requiring physical electrical equipment or direct inverter integration, the system evaluates:

- Simulated solar generation
- Battery State of Charge (SOC)
- Household electricity demand
- Scheduled load-shedding windows

It then:

- Recommends the best energy source
- Protects battery reserve
- Estimates electricity costs
- Explains every recommendation in simple language

> **Note**
>
> All energy data in this project is **simulated**.
> The system does **not** connect to real solar panels, batteries, or inverters, and it is **not deployed** in a real building.

---

# ⚡ Decision Logic

At every simulation step, the system selects the recommended energy source using the following rules:

### 1️⃣ Solar First

If solar generation is sufficient for the household load:

- Solar powers the home.
- Extra solar energy charges the battery.

---

### 2️⃣ Battery Second

If solar power is insufficient:

- The battery is used **only if**
- Battery charge remains above the required reserve.

---

### 3️⃣ WAPDA Otherwise

If using the battery would violate the required reserve for future outages:

- WAPDA power is recommended.

---

### 4️⃣ During Load Shedding

If WAPDA becomes unavailable:

- Battery power is used.
- Battery is allowed to discharge down to the minimum cutoff.
- A critical alert is raised if power becomes insufficient.

---

Every recommendation:

- Includes a plain-text explanation.
- Is stored in the Decision Log.

Users may also manually override the selected energy source for a limited duration.

Unsafe overrides are automatically rejected with an explanation.

---

# ✨ Key Features

- 📊 Interactive dashboard showing:
  - Solar generation
  - Battery SOC
  - House load
  - WAPDA status
  - Current energy source
  - Recommended source

- 🤖 Intelligent rule-based energy source recommendation

- 💬 Explainable recommendations

- 🔋 Battery reserve planning for scheduled load shedding

- 🎛 Manual override with automatic safety validation

- 💰 Tariff-based electricity cost estimation

- 📈 Baseline comparison with a fixed-threshold strategy

- 🚨 Smart alerts including:
  - Low battery
  - WAPDA off/on
  - Insufficient reserve
  - Unusual household load

- 📉 Historical graphs
  - Daily
  - Weekly
  - Monthly

- 📥 CSV export

- 👥 Role-based access control

---

# 👤 User Roles

| User | Responsibilities |
|------|------------------|
| **Homeowner** | Views dashboard, recommendations, alerts, history and electricity costs. |
| **Solar Installer** | Configures and monitors client systems assigned by the administrator. |
| **System Administrator** | Manages users, assigns installers, configures system defaults and monitors activity logs. |

---

# 📂 Project Milestones

| Milestone | Date | Description |
|------------|------------|------------|
| **Milestone 1** | **9 October 2026** | Project Proposal |
| **Milestone 2** | **30 November 2026** | Software Requirements Specification (SRS) |
| **Milestone 3** | **28 December 2026** | System Design Report |

### Milestone 1

Project Proposal includes:

- Problem Statement
- Objectives
- Scope
- Stakeholders
- Methodology
- Tools & Technologies

---

### Milestone 2

Software Requirements Specification (SRS)

Contains:

- 3 Actors
- 16 Use Cases
- 27 Functional Requirements
- 12 Non-Functional Requirements

---

### Milestone 3

Design Report includes:

- System Architecture
- Use Case Diagram
- DFD Level 0
- DFD Level 1
- DFD Level 2
- Sequence Diagrams
- Activity Diagrams
- Class Diagram
- Component Diagram
- Paper Prototype
- Interactive Figma Prototype

Meeting records are stored in the **Meeting Minutes** folder.

---

# 🏗 System Architecture

The proposed system follows a layered client-server architecture.

```
+-----------------------+
|     React Frontend    |
+-----------+-----------+
            |
            |
      REST API (FastAPI)
            |
+-----------+-----------+
| Decision Engine        |
| Simulation Engine      |
| Forecast Module        |
| Cost Module            |
| Alert Module           |
+-----------+-----------+
            |
      PostgreSQL Database
```

---

# 🛠 Planned Technology Stack

| Category | Technology |
|-----------|------------|
| Frontend | React.js (Vite) |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Backend | FastAPI |
| Simulation | NumPy, Pandas, Scikit-learn |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Testing | Pytest |
| API Testing | Postman |
| Design | Figma, draw.io |
| Version Control | Git & GitHub |

---

# ⚙ Default Settings

| Setting | Value |
|----------|-------|
| Minimum Battery Reserve | 30% |
| Battery Cutoff | 20% |
| Low Battery Alert | 30% |
| Unusual Load Alert | Above 150% of previous 24-hour average |
| Baseline Strategy | Battery >50%, otherwise WAPDA |
| Dashboard Refresh | Every 5 seconds |

---

# 📋 Scope

## ✅ In Scope

- Simulated solar generation
- Simulated battery data
- Simulated household load
- Simulated WAPDA status
- Intelligent source recommendations
- Explainable recommendations
- Battery reserve protection
- Manual override
- Tariff cost estimation
- Baseline comparison
- Alerts
- Historical graphs
- CSV export
- Role-based access

---

## ❌ Out of Scope

- Real solar panels
- Real batteries
- Real inverters
- Hardware wiring
- Relay control
- Direct inverter communication
- Mobile application
- Real-world deployment

---

# 👥 Contributors

**Department of Computer Sciences**  
**Namal University, Mianwali**

**Course:** CSC-225 Software Engineering

| Name | Roll Number | Email |
|------|-------------|-------|
| **Muhammad Uzair Sajid** | NUM-BSCS-2025-42 | bscs25f42@namal.edu.pk |
| **Muhammad Awais** | NUM-BSCS-2025-32 | bscs25f32@namal.edu.pk |
| **Iqra Bibi** | NUM-BSCS-2025-21 | bscs25f21@namal.edu.pk |
| **Tayyaba Akhtar** | NUM-BSCS-2025-59 | bscs25f59@namal.edu.pk |

---

# 👨‍🏫 Supervisor

**Course Instructor**

Mam Asiya Batool

📧 asiya.batool@namal.edu.pk

---

# 👨‍💼 Requirement Provider

**Dr. Ali Shahid**

Head of Department (Computer Science)

Namal University, Mianwali

---

# 📜 License

This project was developed as part of the **CSC-225 Software Engineering Complex Computing Project** at **Namal University**.

It is intended for **academic and educational purposes only**.
