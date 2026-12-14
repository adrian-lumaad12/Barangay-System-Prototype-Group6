# Project Proposal: Barangay San Isidro Document & Clearance Portal

**Course / Subject:** *Web Development 3*  
**Submitted by:** **Cabarroguis, Kevin**
                  **Lumaad, Adrian**
                  **Macadato, Jawawie**
                  **Tan, Ramon Joseph**
                  **Vanguardia, Gethsemane**  
**Section:** *BSINFOTECH-3A*  

---

## 1. Project Overview
**Barangay San Isidro Document & Clearance Portal** is a streamlined, web-based user interface prototype designed to modernize how residents request official barangay documents and how barangay staff process, verify, and release those requests.

> **Note on Data:** All resident profiles, addresses, IDs, and request records shown in this project are 100% fictional sample data created strictly for demonstration purposes.

---

## 2. Problem Statement
In many local barangays, requesting common documents such as a Barangay Clearance, Certificate of Indigency, or Certificate of Residency requires residents to line up in person, fill out paper forms, and repeatedly return to check whether their document is ready for pickup. On the staff side, manual logbooks make it difficult to track pending requests and look up resident records quickly.

---

## 3. Objectives
1. Provide residents with a simple, clear online form to submit document and clearance requests.
2. Give residents immediate confirmation with a tracking reference number and a clear status tracker.
3. Provide barangay staff with a centralized approval queue, certificate preview, and searchable resident directory to streamline processing.

---

## 4. Target Users
- **Resident:** Browses barangay announcements, submits document requests, receives confirmation receipts, and tracks request status.
- **Barangay Staff (Secretary / Desk Officer):** Reviews incoming document requests, updates approval statuses, previews printable certificates, and manages the resident directory.

---

## 5. Proposed Functional Requirements

| ID | Functional Requirement | Description |
| :--- | :--- | :--- |
| **FR-1** | **Portal Role Switcher & Demo Sign-In** | Allows switching cleanly between **Resident View** and **Barangay Staff View**, plus a simulated Sign-In / Account Switcher dialog showing demo user profiles. |
| **FR-2** | **Resident Dashboard & Announcements** | Displays summary cards (Active Requests, Ready for Pickup, Released), quick-action buttons, and a Barangay Announcements board for community notices. |
| **FR-3** | **Document & Clearance Request Form** | Lets residents select a document type (Barangay Clearance, Certificate of Indigency, Certificate of Residency, Business Clearance), input applicant details and purpose, select pickup date, attach a sample ID filename, and view applicable fees. |
| **FR-4** | **Request Confirmation & Reference Receipt** | Displays an instant confirmation dialog upon form submission with a unique reference number (e.g., `REQ-2026-0108`), request summary, and next-step actions. |
| **FR-5** | **Request Status Tracker** | Enables residents to search and view their requests alongside a visual progress stepper (`Submitted` → `Under Review` → `Ready for Pickup` → `Released`) and pickup instructions. |
| **FR-6** | **Staff Approval Queue & Certificate Preview** | Provides staff with a filterable table of submitted requests, a Review & Approval dialog (Approve, Set Under Review, Decline with remarks), and a formatted printable Barangay Certificate Preview modal. |
| **FR-7** | **Resident Directory & Profile Management** | Provides staff with a searchable, Purok-filterable table of fictional resident records, a Resident Profile view modal, and an Add Resident modal form. |

---

## 6. Primary Walkthrough Flow
1. **Start (Resident View):** Resident views the Dashboard (`FR-2`) and clicks **Request Document**.
2. **Submit Request:** Resident fills out a **Barangay Clearance** request (`FR-3`) and submits the form.
3. **Confirmation:** System shows the **Request Confirmation Receipt** (`FR-4`) with a tracking reference number.
4. **Track Initial Status:** Resident opens **Track Request** (`FR-5`) and sees the new request marked *Pending*.
5. **Staff Review & Approval:** Demonstrator switches to **Barangay Staff View** (`FR-1`), opens the **Approval Queue** (`FR-6`), reviews the request, marks it *Ready for Pickup*, and previews the generated certificate.
6. **Verified Outcome:** Demonstrator switches back to **Resident View** and checks **Track Request** (`FR-5`) to see the updated *Ready for Pickup* status and staff remarks.
