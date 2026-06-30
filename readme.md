# ⚡ Hackathon Management System

![DBMS Lab Project](images/1.jpg)

## 📌 Overview

This project is a **Hackathon Management System** built as part of our DBMS Lab course.  
It is a **full-stack web application** that allows organizing and managing hackathons, including:

✅ Team registration and management  
✅ Member registration & check-ins  
✅ Mentor & Judge scoring system  
✅ Extensions & table allocations for teams  
✅ Real-time submissions tracking  

The system uses **Oracle Database 21c XE** as the backend and **Flask (Python)** for the web server.  
All database operations are handled using **PL/SQL stored procedures**, demonstrating **strong database design and SQL programming skills**.

---

## 🛠️ **Tech Stack**

- **Frontend:** HTML, CSS
- **Backend:** Python (Flask)  
- **Database:** Oracle Database 21c XE  
- **Stored Procedures & Sequences:** PL/SQL  

---

## 🚀 **Features (with Screenshots)**

### 1. **Home Page – Project Overview**

The landing page introduces the project and lists our team members.

---

### 2. **Teams Management**

![Teams](images/2.jpg)

- **Add new teams** via a simple form.  
- Displays all registered teams.

**Database:**  
- Teams are stored in the `TEAM` table.  
- `TEAM_ID` is auto-generated using an Oracle **sequence** (`SEQ_TEAM`).  
- Insertion is handled by the PL/SQL procedure `INSERT_TEAM()`.

---

### 3. **Member Management & Check-In**

![Members](images/3.jpg)  
![Check-In](images/4.jpg)

- Add new members to teams with details (email, college, phone).  
- **Real-time check-in** for participants; timestamps are automatically recorded.

**Database:**  
- Members are stored in the `MEMBER` table (`SEQ_MEMBER` for IDs).  
- Check-ins are recorded in the `CHECK_INTIME` table via `CHECK_IN_MEMBER()` procedure.

---

### 4. **Mentor & Judge Data**

![Mentor/Judges](images/sample.jpg)

- Displays the list of mentors and judges.  
- Mentors and judges are inserted directly into `MENTORS` and `JUDGES` tables.

---

### 5. **Team Submissions**

![Team Submissions](images/5.jpg)

- Teams can submit their **presentation (PPT link)** and **GitHub repository link**.  
- Data is stored in the `SUBMISSIONS` table.  
- Uses the PL/SQL procedure `UPDATE_SUBMISSIONS()` for **upsert** (update or insert).

---

### 6. **Mentor & Judge Scoring**

![Mentor Scoring](images/7.jpg)  
![Judges Scoring](images/8.jpg)

Mentors and Judges score teams based on performance.

**Database:**  
- Mentor scores → `MENTOR_SCORES` table via `ADD_MENTOR_SCORES()` procedure.  
- Judge scores → `JUDGE_SCORES` table via `ADD_JUDGES_SCORES()` procedure.

---

## 📂 **Database Design Highlights**

- **Normalization:** All tables follow **3NF** (Third Normal Form).  
- **Primary & Foreign Keys:** Strictly enforced for data integrity.  
- **Sequences:** Used to auto-generate IDs.  
- **Stored Procedures:** All insertions/updates handled by PL/SQL for security and performance.

### Key Tables:
- `TEAM`, `MEMBER`, `MENTORS`, `JUDGES`  
- `MENTOR_SCORES`, `JUDGE_SCORES`, `FINAL_SCORESHEETS`  
- `SUBMISSIONS`, `EXTENTION_BOARD_ALLOCATION`, `TABLE_ALLOCATION`, `CHECK_INTIME`

---