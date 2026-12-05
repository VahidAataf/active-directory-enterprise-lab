# Group Policy Objects (GPO) Documentation

All GPOs were created and linked in **Group Policy Management (`gpmc.msc`)** across `ServerLab.local` to enforce baseline security, workstation hardening, desktop restrictions, removable media control, and user environment mappings.

![Group Policy Management Overview](../screenshots/05-gpmc-overview.png)

---

## 1. `GPO_Base_Security_Audit`

* **Linked OU:** `AvaTech` (Link Order: 1)
* **Purpose:** Enforces domain-wide account lockout protection against brute-force login attempts.
* **Configuration Path:**
  `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy`
* **Settings Applied:**
  * **Account lockout threshold:** `5 invalid logon attempts`
  * **Account lockout duration:** `2 minutes`
  * **Reset account lockout counter after:** `2 minutes`

---

## 2. `GPO-Workstation-Hardening-LockScreen`

* **Linked OU:** `AvaTech/Computers`
* **Purpose:** Protects unattended workstations and prevents automatic execution of removable media.
* **Configuration Paths & Settings:**
  * `Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options`
    * **Interactive logon: Machine inactivity limit:** `120 seconds`
  * `Computer Configuration > Policies > Administrative Templates > Windows Components > AutoPlay Policies`
    * **Turn off AutoPlay:** `Enabled` (`All drives`)

---

## 3. `GPO-Desktop-Restrication`

* **Linked OU:** `AvaTech/Computers`
* **Purpose:** Restricts non-essential Control Panel applets for standard workstation users.
* **Configuration Path:**
  `User Configuration > Policies > Administrative Templates > Control Panel`
* **Settings Applied:**
  * **Hide specified Control Panel items:** `Enabled`
  * **List of disallowed Control Panel items:** `Accessibility`

---

## 4. `GPO-Removable-Storage-Control`

* **Linked OU:** `AvaTech/Computers`
* **Purpose:** Prevents unauthorized data exfiltration by blocking write access to removable/WPD devices while exempting authorized personnel.
* **Configuration Path:**
  `Computer Configuration > Policies > Administrative Templates > System > Removable Storage Access`
* **Settings Applied:**
  * **WPD Devices: Deny write access:** `Enabled`
* **Security Filtering & Exception Override:**
  * Configured custom permissions under the **Delegation** tab for **`SERVERLAB\G_No_USB_Exempt`** (`Apply group policy: Deny`) so members of the exemption group retain write access while standard users are blocked.

![Removable Storage Control and Exemption Delegation](../screenshots/06-gpo-usb-exception.png)

---

## 5. `GPO-Drive-Mappings-and-Shortcuts`

* **Linked OU:** `AvaTech/Departments`
* **Purpose:** Standardizes access to shared network folders and desktop shortcuts for departmental staff.
* **Configuration Path:**
  `User Configuration > Preferences > Windows Settings > Drive Maps / Shortcuts`

---

## Verification & Troubleshooting Workflow

To validate policy delivery and inheritance on domain-joined Windows 10 clients:

```cmd
gpupdate /force
gpresult /r
gpresult /h report.html
