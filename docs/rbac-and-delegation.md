---


```markdown
# Role-Based Access Control (RBAC) & Delegation

## Security Group Taxonomy

All custom groups are created as **Global Security Groups** under `AvaTech/Groups` following a clear naming convention (`G_<Scope_or_Role>`):

### 1. Organizational Groups (`AvaTech/Groups/Organizational_Groups`)

Used to represent business units for shared resource permissions and nested role assignments:

* `G_IT_Support`
* `G_Developers`
* `G_Sales`
* `G_HR`

### 2. Role & Access Groups (`AvaTech/Groups/Role_Access_Groups`)

Used to assign specific privileges and access controls:

* `G_Pass_Management` — Delegated permission to reset user passwords in target OUs.
* `G_Workstations_Management` — Local administrator access on domain workstations.
* `G_Confidential_Shared_Access` — Read/Modify NTFS & Share access to sensitive HR/company folders.
* `G_No_USB_Exempt` — Exception group allowed to bypass removable storage write restrictions.

![Organizational and Role Security Groups](screenshots/03-security-groups.png)

## Group Membership & Nesting Matrix

| User / Group | Member Of (Groups) | Effective Access / Purpose |
| :--- | :--- | :--- |
| `r.rezaei` | `G_IT_Support`, `G_Pass_Management`, `G_Workstations_Management` | IT team membership, workstation local admin, and password reset delegation |
| `s.ahmadi` | `G_IT_Support`, `G_Workstations_Management` | IT team membership and workstation local admin (no password reset delegation) |
| `m.karimi` | `G_Developers` | Developer team resources and workstation policies |
| `n.hashemi` | `G_HR` | HR team resources; inherits confidential folder access via `G_HR` nesting |
| `a.mohammadi` | `G_Sales` | Sales team resources |
| `G_HR` *(Nested)* | `G_Confidential_Shared_Access` | Demonstrates Group Nesting so HR staff automatically receive confidential share access |

## Administrative Delegation (`Delegate Control`)

Rather than adding Helpdesk staff to `Domain Admins` or `Account Operators`, least-privilege administration was configured using the **Delegation of Control Wizard**:

1. **Target Scope:** Departmental user OUs (e.g., `Sales`, `HR`).
2. **Security Principal:** `SERVERLAB\G_Pass_Management`.
3. **Delegated Task:** *Reset user passwords and force password change at next logon*.
4. **Verification:**
   * Logged in as `r.rezaei` → Successfully reset password for `a.mohammadi`.
   * Logged in as `s.ahmadi` → Attempted password reset on `a.mohammadi` → Blocked (`Access Denied`).

![Delegation of Control Configuration](screenshots/04-delegate-control.png)
