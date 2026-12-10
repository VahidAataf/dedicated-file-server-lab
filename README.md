# Dedicated File Server (`FS`) Lab in Active Directory (`ServerLab.local`)

A hands-on Windows Server Active Directory lab extending the **AvaTech** (`ServerLab.local`) environment by provisioning a standalone File Server (`FS`), configuring departmental SMB shares and NTFS permissions, deploying GPO Drive Maps with Item-Level Targeting, and troubleshooting client access and RSoP reports.

## Lab Environment

* **Hypervisor:** VMware Workstation (using Shared Folders to transfer `gpresult` HTML reports and screenshots to the physical host)
* **Domain:** `ServerLab.local` (`ServerLab2026DC`)
* **Dedicated File Server:** Domain-joined Windows Server (`FS`)
* **Domain Clients:** Windows 10 domain workstations (tested with accounts such as `SERVERLAB\A.Mohammadi` and `SERVERLAB\R.rezaei`)
* **Tools Used:** Server Manager (`File and Storage Services > Shares`), File Explorer (`Sharing` & `Security` tabs), Group Policy Management (`gpmc.msc`), `gpupdate /force`, `gpresult /h`, `net use`, and `net view`

## Key Objectives Implemented

1. **Standalone File Server & SMB Shares:** Provisioned `FS` in `ServerLab.local` and created hidden departmental and shared SMB shares (`public$`, `Dept_Sales$`, `dept_it$`, and `Dept_HR_Secure$`). 2. **Least-Privilege Share & NTFS Permissions:** Configured `Authenticated Users` (`Change`) at the SMB share layer, scoped NTFS permissions to department security groups, enabled Access-Based Enumeration on shares, and avoided double-dollar (`$$`) folder naming pitfalls.
3. **GPO Drive Maps & Item-Level Targeting:** Disabled the legacy `GPO-Drive-Mappings-and-Shortcuts` link on `ServerLab.local/AvaTech/Departments`, deployed `GPO-FS-Drive-Mappings` with `Replace` action targeting `\\FS\...`, and scoped departmental drives via Item-Level Targeting.
4. **End-to-End Troubleshooting & RSoP Validation:** Resolved share name mismatches (`Dep_IT$`/`Dep_Sales$` vs. `dept_it$`/`Dept_Sales$`), empty `net view` output (`LanmanServer` / folder rename recovery), and client error codes (`0x80070043` and `0x80070015`) verified via `gpresult /h`.

## Repository Structure

* [`docs/fs-shares-and-ntfs.md`](docs/fs-shares-and-ntfs.md) — Share provisioning on `FS`, Share vs. NTFS permission design, and Access-Based Enumeration behavior.
* [`docs/gpo-drive-maps-and-troubleshooting.md`](docs/gpo-drive-maps-and-troubleshooting.md) — GPO replacement workflow, Item-Level Targeting, RSoP analysis (`gpresult /h`), and error resolution.
* `screenshots/` — Visual evidence of shares on `FS`, GPO links, Drive Maps settings, client drive views, and RSoP verification.

## Visual Overview

![SMB Shares on Dedicated File Server FS](screenshots/01-fs-smb-shares.png)

![Mapped Network Drives on Windows 10 Client](screenshots/04-client-mapped-drives.png)
