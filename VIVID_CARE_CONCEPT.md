# Vivid Care

**Structured App Concept — Roster, Compliance, Shift Tracking, and Staff Support**

This document turns the original idea into a clear product concept for a care-services platform with two user roles: Admin and Staff. It is written as a practical scope document that a designer, developer, or investor could understand.

> **Working assumption:** Admin manually creates staff and client records, then assigns staff to clients and rosters through the system.

---

## 1. Product Overview

Vivid Care is a workforce and roster management system designed for care providers. Its main purpose is to help an administrator manage clients, onboard staff, assign shifts, track attendance, monitor document expiries, handle incidents, and support payroll visibility. The system includes a separate Admin portal and Staff app, each with features relevant to that role.

### At a glance

| Area | What the system manages | Primary user |
|---|---|---|
| Rosters | Shift scheduling, assignments, calendar visibility, and attendance tracking | Admin / Staff |
| Compliance | Client agreements and staff document expiry monitoring | Admin / Staff |
| Operations | Real-time shift status, location-based clock in/out, and incident reporting | Admin / Staff |
| Payments | Shift history, hours worked, and payment visibility | Admin / Staff |

---

## 2. User Roles

### 2.1 Admin
The Admin manages the business side of the platform: client records, staff records, rosters, compliance documents, incidents, shift history, and payroll-related oversight.

### 2.2 Staff
The Staff user works through the mobile or web app to view assigned shifts, clock in and out, upload personal documents, report incidents, manage client-facing agreement signatures, and review payments.

---

## 3. Admin Portal Scope

### 3.1 Client Management
- Admin can add, edit, and remove client profiles.
- Each client profile stores key information such as name, age, address, NDIS number, and other basic care-related details.
- Each client profile includes a document area for agreements and supporting files.
- Clients can sign agreements digitally, and the signed documents remain visible to Admin for review and recordkeeping.
- The system sends a notification to Admin 45 days before any client agreement expires so that a renewed agreement can be prepared and signed.

### 3.2 Staff Management
- Admin can add, edit, and remove staff profiles.
- Each staff profile stores details such as name and required compliance documents.
- Documents that may be uploaded include passport copy, elder care licence number, child care licence number, visa condition, education certificate, and any other required qualifications.
- Each document can include an expiry date.
- When a document is nearing expiry, both Admin and the relevant Staff member receive a notification to upload a renewed version.

### 3.3 Roster Management
- Admin can create rosters and assign staff to clients.
- Assignments should consider the client location so Admin can place the right staff member with the right client.
- The system should display the shift location, date, and start time in real time.
- Admin can view whether the assigned staff member has reached the location and started the shift.

### 3.4 Shift Tracking and History
- Admin can monitor active shifts as they happen.
- Admin can review shift history for each staff member.
- The system should calculate total hours worked and provide payment-related data that supports payroll processing.

### 3.5 Incident Management
- Admin receives real-time notifications when a staff member reports an incident during a shift.
- Incident records should be linked to the relevant client, staff member, date, time, and shift.

---

## 4. Staff App Scope

### 4.1 Home and Roster View
- The home screen shows the staff member's assigned roster.
- Shifts appear in a calendar view and are highlighted clearly, for example in green.
- Staff can quickly see upcoming shifts, locations, and times.

### 4.2 Clock In and Clock Out
- Staff can clock in and clock out directly from the app.
- Clock in and clock out should only be allowed when the staff member is at the correct location and within the permitted shift time window.
- When a staff member clocks in or out, Admin receives a notification.

### 4.3 Incident Reporting
- Staff can submit emergency or operational incident reports from the app while they are on shift.
- The report should immediately notify Admin so further action can be taken.

### 4.4 Documentation
- The documentation area contains two sections: one for the staff member's own documents and one for client-related documents.
- In the personal documents section, staff can upload items such as visa documents, police clearance, passport, CPR/CRP certificate, manual handling certificate, educational documents, child care certificate, and elder care certificate.
- In the client documents section, staff can collect signatures from clients for agreements and upload the signed copies for Admin review.
- The app should notify staff 45 days before any relevant document expires.

### 4.5 Payment View
- Staff can view completed shifts and see a breakdown of hours worked.
- Based on approved working hours, staff can review their payment information.

### 4.6 AI Chatbot and Support
- The system includes an AI chatbot that helps staff quickly find app options or basic answers.
- If the issue is not solved, staff can contact a live support team from the same support area.

### 4.7 Notifications
- A dedicated notification area displays roster updates, clock-in/out updates, document expiry reminders, incidents, and other important system alerts.

---

## 5. Key Workflows

- **Client onboarding workflow:** Admin creates a client record, uploads agreements, collects or stores client signatures, and receives renewal reminders before expiry.
- **Staff onboarding workflow:** Admin creates a staff profile, staff or Admin uploads required compliance documents, and the system tracks expiry dates for renewal.
- **Roster workflow:** Admin assigns a staff member to a client for a shift, and the shift appears in the staff calendar with the date, time, and location.
- **Attendance workflow:** Staff arrives at the required location, clocks in, performs the shift, and clocks out. Admin is notified of attendance updates.
- **Incident workflow:** If an issue occurs during a shift, staff submits an incident report from the app and Admin receives the alert in real time.
- **Payment workflow:** Completed shift data flows into shift history and hours breakdowns so Admin and Staff can review payment-related information.

---

## 6. Core Business Rules

| Rule | Description |
|---|---|
| Two-role access model | The platform has separate login experiences and permissions for Admin and Staff. |
| Manual record creation | Admin manually adds all staff names and client names, then assigns staff to clients. |
| 45-day expiry reminders | Client agreements and staff compliance documents generate reminders 45 days before expiry. |
| Location and time validation | Clock in and clock out must be tied to the correct shift location and time window. |
| Real-time notifications | Admin receives alerts for shift attendance updates and incident submissions. |
| Audit visibility | Shift history, incidents, document uploads, and approval-related actions should remain traceable. |

---

## 7. Recommended System Controls

To make the idea stronger as a real product, the system should also include the following controls and protections:

- Role-based access so Staff cannot see or edit Admin-only areas.
- Secure document storage for passports, licences, and client agreements.
- A clear approval trail for document uploads, incident reports, and roster changes.
- Location privacy rules so tracking only happens when needed for active shifts.
- A proper authentication setup instead of using a shared or hard-coded password in production.
- Exportable reports for payroll, compliance renewals, and incident history.

---

## 8. Suggested Delivery Roadmap

- **Phase 1 — Core operations:** Admin and Staff login, client and staff records, roster assignment, calendar view, and clock in/out.
- **Phase 2 — Compliance and incidents:** Document upload, expiry reminders, client agreement signing, and incident reporting.
- **Phase 3 — Payroll and support:** Shift history, hours breakdown, payment view, AI chatbot, and live support integration.

---

## 9. Final Concept Summary

In simple terms, Vivid Care is a care-workforce operations platform that combines rostering, attendance tracking, compliance management, document expiry reminders, incident handling, and payment visibility in one system. The Admin side focuses on control and oversight. The Staff side focuses on daily shift execution, document submission, communication, and support. With the structure above, the idea is now clear enough to be used as a concept note, project brief, or starting point for UI/UX and software development.
