# Barangay-System-Prototype-Group6

# Barangay San Isidro — Document & Clearance Portal (UI Prototype)

**Name(s):**  **Cabarroguis, Kevin**
              **Lumaad, Adrian**
              **Macadato, Jawawie**
              **Tan, Ramon Joseph**
              **Vanguardia, Gethsemane**
**Section:** *BSINFOTECH-3A*  
**Project Proposal:** See [PROPOSAL.md](./PROPOSAL.md)  

> **Prototype Disclaimer:** All resident names, addresses, contact numbers, IDs, and request records in this prototype are **fictional sample data** created solely for UI demonstration. No database or backend is used; actions are simulated in-browser.

---

## How to Open or Run the Prototype

### Option 1: Open Directly in Any Browser (Zero Setup)
1. Clone or download this repository.
2. Open the project folder and double-click **`index.html`** (or right-click → *Open with Chrome / Microsoft Edge / Firefox*).
3. No build step, server, or database installation is required.

### Option 2: Run with a Local Static Server (Optional)
If you prefer serving over `localhost`, run either command inside the project folder:
```bash
# Using Python 3
python -m http.server 8080
```
Then visit `http://localhost:8080` in your browser.

---

## Walkthrough Guide (Complete User Flow)
1. **Resident Dashboard:** Start in **Resident View** to review summary cards and Barangay Announcements.
2. **Submit Request:** Click **Request Document**, select **Barangay Clearance**, review/fill the sample applicant details, and click **Submit Document Request**.
3. **Confirmation Receipt:** View the generated Reference Number (e.g., `REQ-2026-0105`) in the confirmation dialog, then click **Track This Request**.
4. **Initial Status Check:** On **Track Request**, observe the newly submitted request marked **Pending**.
5. **Staff Review & Approval:** Click **Barangay Staff View** in the top header, open **Approval Queue**, click **Review** on `REQ-2026-0105`, and click **Approve (Ready for Pickup)**. Click **Certificate** to view the printable certificate preview.
6. **Verified Outcome:** Switch back to **Resident View** → **Track Request** to see `REQ-2026-0105` updated to **Ready for Pickup** with staff remarks.

---

## Requirement-to-Screen Checklist

| Req. ID | Proposed Functional Requirement | Corresponding Screen / Section / Dialog in Prototype |
| :--- | :--- | :--- |
| **FR-1** | **Portal Role Switcher & Demo Sign-In** | Top header **Role Switcher** (`Resident View` / `Barangay Staff View`) and **Demo Sign-In / Switch Account Dialog** (`#btnOpenLoginModal`). |
| **FR-2** | **Resident Dashboard & Announcements** | **Resident Dashboard** screen (`Dashboard` nav item): KPI summary cards, quick-action banner, recent requests table, and **Barangay Announcements** panel. |
| **FR-3** | **Document & Clearance Request Form** | **Request Document** screen (`Request Document` nav item): Document Type selector cards, applicant/purpose/pickup form, simulated Valid ID attachment, and live Fee & Requirements summary card. |
| **FR-4** | **Request Confirmation & Reference Receipt** | **Request Confirmation Receipt Modal** displayed immediately after submitting a document request, showing the generated reference number, details, and `Track This Request` button. |
| **FR-5** | **Request Status Tracker** | **Track Request** screen (`Track Request` nav item): search bar, status filter pills, 4-step visual progress stepper (`Submitted` → `Under Review` → `Ready for Pickup` → `Released`), and staff remarks. |
| **FR-6** | **Staff Approval Queue & Certificate Preview** | **Approval Queue** screen (Staff View): status KPI cards, filterable request table, **Review Request Dialog** (Approve / Under Review / Release / Decline + remarks), and **Official Certificate Preview Modal**. |
| **FR-7** | **Resident Directory & Profile Management** | **Resident Directory** screen (Staff View): Purok filter, search bar, fictional resident table, **View Resident Profile Modal**, and **Add Resident Modal Form**. |

---

## Project Files
- `index.html` — Application shell, header controls, sidebar navigation, and modal container
- `styles.css` — Responsive civic UI styling, cards, tables, steppers, and certificate layout
- `app.js` — Fictional sample records, navigation, simulated workflows, and modals
- `PROPOSAL.md` — Formal project proposal with functional requirements
- `README.md` — Setup instructions, walkthrough, and requirement-to-screen checklist
