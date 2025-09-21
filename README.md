# 📡 Automated Network Request Management in ServiceNow

## 📘 Project Overview

This project implements a fully automated workflow in **ServiceNow** to manage network-related service requests through a self-service portal. The system streamlines request intake, approval, task creation, and fulfillment using dynamic forms, catalog items, Flow Designer automation, and email notifications.

---

## 🚀 Features

- ✅ Custom Service Catalog Item: **Network Request**
- ✅ Dynamic input fields with conditional visibility
- ✅ Auto-population of user details
- ✅ Automated approval workflows
- ✅ Flow Designer-based task creation & record updates
- ✅ Email notifications to stakeholders
- ✅ Real-time request tracking
- ✅ Custom database table to store network request data
- ✅ Related lists for approval tracking

---

## 🧱 System Architecture

### Modules Used:

- Service Catalog
- Flow Designer
- Catalog Variables & Variable Sets
- UI Policies
- Email Notifications
- Custom Tables
- Approvals
- Form Designer

---

## 📦 Configuration Details

### 📁 Catalog Item

| Name             | Value             |
|------------------|-------------------|
| Catalog Item     | Network Request   |
| Category         | Network           |
| Short Description| Network Request Management |

### 📋 Variables

- **Device Type** (Choice: Laptop, Mobile, Others)
- **New Connection or Relocation** (Choice)
- **Address Fields**
- **Opened On Behalf Of** (Reference: User)
- **Auto-filled Email, Phone**
- **Proof of Document** (Attachment)
- **"Please specify"** field for "Others" device type

### 🧩 UI Policy

| Condition                          | Action                     |
|-----------------------------------|----------------------------|
| Device Type is "Others"           | Show "Please Specify" Field|

---

## 🛠️ Custom Tables

- `x_<scope>_network_database` – Stores all network requests
- Fields include:
  - Request Type
  - Device Details
  - Approval State
  - Requested For
  - Address, Phone, Email

---

## 🔁 Flow Designer: `Network Request`

### 🧲 Trigger

- **Service Catalog**: When a **Requested Item** is created for **Network Request**

### 🧩 Actions

1. **Get Catalog Variables**
2. **Create Record** in `Network Database` table
3. **Send Email** to requester/technician
4. **Ask for Approval** from manager or group
5. **If Condition**: Check approval result
6. **Update Record** based on decision

---

## 📧 Notifications

Email triggered on:
- Request submission
- Approval/rejection
- Completion

Tracked via:
`System Logs > Emails`

---

## 🧪 Testing Instructions

### ✅ End-User Testing (Service Portal)

1. Go to: `https://<instance>.service-now.com/sp`
2. Search for **Network Request**
3. Fill form and submit
4. Track request number and email confirmation

### 🧾 Backend Testing

- Table Records: `System Definition > Tables > Network Database`
- Approvals: `Approvals` related list
- Flow Execution Logs: `Flow Designer > Executions`

---

## 📊 Planned Enhancements

- CMDB & IPAM Integration
- SLA Metrics & Reports
- Orchestration integration with network tools (e.g., Ansible)
- Subflows for reusable components

---

## 📚 Best Practices Followed

- Dot-walking for user data
- Data pills for flow input/output
- Clear naming conventions
- Conditional logic via UI Policies
- Testing flows before production

---

## 🧑‍💻 Contributors

- [Your Name]
- [Team Members, if applicable]
- [Organization or Client Name]

---

## 📝 License

Internal use only (or add your license type here).

---

## 🧠 Notes

> This system enhances request transparency, reduces manual workload, and enables faster and more accurate provisioning of network services. It is modular and scalable for future enhancements like integrations and reporting.

