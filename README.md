# Technical Report: Oracle 21c Pluggable Database Configuration and Management
## Case Study: Multitenant Architecture Implementation (INSY 8311)

---

## 1. Candidate Identification
*   **Candidate Name:** Nganji Jaden Alan
*   **Student Identifier:** 29351
*   **Module:** INSY 8311 – Database Development with PL/SQL
*   **Lead Instructor:** Eric Maniraguha

---

## 2. Technical Environment & Infrastructure
This implementation was conducted using the following specifications:
*   **Database Engine:** Oracle Database 21c Enterprise Edition
*   **Deployment Model:** Multitenant Container Architecture
*   **Root Container:** `CDB$ROOT`
*   **Interface Tools:** Command Line Interface (CMD), Oracle SQL Developer, and EM Express
*   **Host OS:** Microsoft Windows

---

## 3. Objective Statement
The primary goal of this submission is to demonstrate proficiency in Oracle 21c Multitenant operations, including the lifecycle management of Pluggable Databases (PDBs), container context switching, local user administration, and graphical monitoring via web-based management consoles.

---

## 4. Technical Procedure - Task 1: Primary PDB Deployment
Deployment of a persistent pluggable database for application development.

### 4.1 Deployment Parameters
| Parameter | Value |
| :--- | :--- |
| **PDB Name** | `ja_pdb_29351` |
| **Administrative Account** | `pdbadmin` |
| **Local Application User** | `jaden_plsqlauca_29351` |

### 4.2 Implementation Methodology
1. Established a SYSDBA connection to the CDB.
2. Verified the session context within the root container.
3. Executed the `CREATE PLUGGABLE DATABASE` statement with defined naming conventions.
4. Transitioned the PDB from `MOUNTED` to `READ WRITE` status.
5. Aligned the session container with the target PDB.
6. Provisioned a local user account for application-level access.
7. Assigned requisite roles and system privileges to the new user.
8. Confirmed connectivity and schema accessibility.

**Verification Artifacts:**
*   `1_pdb_creation.png`
*   `2_pdb_open.png`
*   `3_user_created.png`
*   `4_session_set_container.png`
*   `5_temp_pdb_create.png`
*   `6_tempdb_close.png`
*   `7_tempdb_delete.png`
*   `8_oem.png`

---

## 5. Technical Procedure - Task 2: Ephemeral PDB Lifecycle
Simulation of temporary environment provisioning and decommissioning.

### 5.1 Procedural Steps
1. Provisioned an auxiliary PDB (`ja_to_delete_pdb_29351`).
2. Validated operational status and container visibility.
3. Executed a clean shutdown of the ephemeral instance.
4. Performed a `DROP PLUGGABLE DATABASE` operation, ensuring the removal of all physical datafiles.
5. Conducted a final audit of the `v$pdbs` view to confirm complete deletion.

**Verification Artifacts:**
*   `05_tempdb_create.png`
*   `06_tempdb_close.png`
*   `07_tempdb_delete.png`

---

## 6. Administrative Monitoring - Task 3: EM Express Integration
Validation of remote administration services.

*   **Service URL:** `https://localhost:5500/em`
*   **Monitoring Scope:** Database health, instance status, and multitenant topology overview.

**Verification Artifacts:**
*   `08_oem.png`

---

## 7. File System Hierarchy
```
oracle_pdb_ass_II_29351_jaden/
└── Screenshots/
    ├── 1_pdb_creation.png
    ├── 2_pdb_open.png
    ├── 3_user_created.png
    ├── 4_session_set_container.png
    ├── 5_tempdb_create.png
    ├── 6_tempdb_close.png
    ├── 7_tempdb_delete.png
    └── 8_oem.png
```

---

## 8. Integrity Statement
I, Nganji Jaden Alan, declare that the configurations and command executions documented herein are my original work, performed within an Oracle 21c environment. All visual evidence provided is authentic and reflects the procedural results of my implementation.
