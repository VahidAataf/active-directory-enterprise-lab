# Active Directory & Group Policy Enterprise Lab (`ServerLab.local`)

A hands-on Windows Server Active Directory lab simulating the IT infrastructure of **AvaTech**, a mid-sized technology organization. This project demonstrates Organizational Unit (OU) hierarchy design, Role-Based Access Control (RBAC), Group Nesting, Access Delegation, and Group Policy Object (GPO) deployment and verification.

## Lab Environment

* **Hypervisor:** VMware Workstation
* **Domain Name:** `ServerLab.local`
* **Domain Controller:** Windows Server 2019 (`ServerLab2026D`)
* **Domain-Joined Clients:** Windows 10 Enterprise/Pro workstations (`Windows 10 x64`, `Windows 10 Child1`)
* **Management Consoles Used:** Active Directory Users and Computers (`dsa.msc`), Group Policy Management (`gpmc.msc`), Local Users and Groups (`lusrmgr.msc`), `gpupdate`, and `gpresult`

## Key Objectives Implemented

1. **Scalable OU Architecture:** Separated computers, department users, security groups, administrative delegation, and service accounts under a top-level organizational container (`AvaTech`) with Accidental Deletion Protection enabled.
2. **Role-Based Access Control (RBAC):** Decoupled administrative and resource permissions from individual user accounts using Global Security Groups and Group Nesting.
3. **Granular Delegation (`Delegate Control`):** Delegated password reset privileges on specific departmental OUs to a dedicated Helpdesk role group rather than granting Domain Admin rights.
4. **Account & Logon Hardening:** Configured workstation logon restrictions (`Log On To`), allowed working hours (`Logon Hours`), and account expiration policies.
5. **Group Policy Deployment & Exceptions:** Built and linked GPOs across top-level, computer, and departmental OUs, including security filtering/delegation overrides (`Deny Apply Group Policy`) and RSoP verification (`gpresult /h report.html`).

## Repository Structure

* [`docs/architecture.md`](docs/architecture.md) — OU hierarchy, workstation placement, and user distribution.
* [`docs/rbac-and-delegation.md`](docs/rbac-and-delegation.md) — Security group taxonomy, group membership matrix, nested group access, and delegated administration.
* [`docs/report.html`](docs/report.html) — Validation report on GPOs.
* [`gpo-notes/policies.md`](gpo-notes/policies.md) — Detailed breakdown of all configured GPOs, exact policy paths, target OUs, and validation steps.
* `screenshots/` — Visual evidence from Active Directory, Group Policy Management, and client verification reports.

## Architecture Overview

![Active Directory OU and Group Structure](screenshots/01-aduc-ou-structure.png)

## Verification & Testing Highlights

* **Password Reset Delegation:** Verified that `r.rezaei` (member of `G_Pass_Management`) can reset passwords for non-IT departments while `s.ahmadi` receives Access Denied.
* **Local Workstation Administration:** Granted local administrator privileges on designated workstations via `G_Workstations_Management` without exposing `Domain Admins`.
* **Group Policy Application & Exceptions:** Validated GPO inheritance, account lockout thresholds, screen inactivity locks, and removable storage write restrictions (with group-based exemption for `G_No_USB_Exempt`) using `gpupdate /force` and `gpresult /h report.html`.

![Group Policy Results Report](screenshots/07-gpresult-verification.png)
