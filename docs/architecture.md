# Active Directory Architecture (`ServerLab.local`)

## Organizational Unit (OU) Hierarchy

To keep management scalable and avoid applying policies directly to built-in containers (`Users` and `Computers`), all company objects are organized under the root OU **`AvaTech`**:

```text
ServerLab.local
└── AvaTech
    ├── Admin_Delegation
    ├── AvaTech_Users
    ├── Computers
    │   ├── Workstations_Dev
    │   ├── Workstations_Generals
    │   └── Workstations_IT
    ├── Departments
    │   ├── Developers
    │   ├── HR
    │   ├── IT-Support
    │   └── Sales
    ├── Groups
    │   ├── Organizational_Groups
    │   ├── Role_Access_Groups
    │   └── Service_Access_Groups
    └── Service_Accounts
