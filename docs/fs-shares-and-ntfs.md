# File Server (`FS`) Shares, NTFS Permissions, and Access-Based Enumeration

## 1. SMB Shares Provisioned on `FS`

On the domain-joined file server `FS`, four hidden SMB shares were created under **Server Manager > File and Storage Services > Shares** to separate departmental data from general shared files:

| SMB Share Name | Purpose | Drive Letter Mapped in Lab |
| :--- | :--- | :--- |
| `public$` | Shared company-wide files for domain users | `Z:` |
| `Dept_Sales$` | Sales department workspace (`G_Sales`) | `Y:` |
| `dept_it$` | IT department workspace (`G_Dep_IT` / IT group) | `X:` |
| `Dept_HR_Secure$` | Restricted HR workspace (`G_HR`) | `H:` |

![SMB Shares on Dedicated File Server FS](../screenshots/01-fs-smb-shares.png)

## 2. Share Permissions vs. NTFS Permissions

* **Share Permissions (`Properties > Sharing > Advanced Sharing > Permissions`):** Granted `Authenticated Users` **Change** so authenticated domain sessions can traverse the SMB share while enforcing access boundaries at the NTFS layer.
* **NTFS Permissions (`Properties > Security`):** Scoped access to each department's security group rather than granting broad access to all domain users, and managed inheritance on restricted folders.
* **Folder Naming Lesson:** Renaming a parent share directory after share creation (such as changing `AvaTech$$` to `AvaTech`) can break existing share paths or `net view` / SMB behavior until share paths and services are aligned cleanly.

## 3. Access-Based Enumeration vs. Separate Mapped Drives

Enabling **Enable access-based enumeration** in a share's **Settings** hides subfolders and files within that share when a user lacks read permissions to them. However, when each department has its own top-level SMB share mapped as a separate drive letter (`H:`, `X:`, `Y:`, `Z:`), hiding unauthorized department drives is achieved through **Item-Level Targeting** in Drive Maps rather than Access-Based Enumeration alone.

![Share Settings with Access-Based Enumeration](../screenshots/05-share-access-based-enumeration.png)
