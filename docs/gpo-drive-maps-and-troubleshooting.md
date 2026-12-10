# GPO Drive Maps, RSoP Verification, and Troubleshooting

## 1. Disabling Legacy GPO Link & Configuring `GPO-FS-Drive-Mappings`

1. In **Group Policy Management (`gpmc.msc`)**, disabled the link (**`Link Enabled: No`**) for `GPO-Drive-Mappings-and-Shortcuts` under `ServerLab.local/AvaTech/Departments` so legacy `\\ServerLab2026DC\...` mappings no longer win while preserving lab history.
2. Created and linked **`GPO-FS-Drive-Mappings`** under `ServerLab.local/AvaTech/Departments` and configured `User Configuration > Preferences > Windows Settings > Drive Maps` with `Action: Replace` pointing to `\\FS\...`.
3. Configured **Item-Level Targeting** on departmental drive items so users only receive drives matching their security group membership.

![GPO Link Status in Group Policy Management](../screenshots/02-gpmc-gpo-links.png)

![GPO Drive Maps Configuration for FS](../screenshots/03-gpo-drive-maps-settings.png)

## 2. Client Verification & `gpresult /h` Analysis

On Windows 10 clients:

* Cleared cached connections and refreshed policy:
  ```cmd
  net use * /delete /y
  gpupdate /force
  ```
* Verified connectivity and share visibility with `ping FS`, `net view \\FS`, and **This PC > Network locations**.
* Exported and inspected RSoP reports using `gpresult /h` (for example, `SERVERLAB\A.Mohammadi` and `SERVERLAB\R.rezaei`), then transferred reports and screenshots to the physical host via VMware Workstation **Shared Folders**.

![Mapped Network Drives on Windows 10 Client](../screenshots/04-client-mapped-drives.png)

![Client gpresult RSoP Report Verification](../screenshots/06-client-gpresult-report.png)

## 3. Key Troubleshooting Findings

* **Legacy GPO Still Active (`Action: Update`):** When `GPO-Drive-Mappings-and-Shortcuts` remained enabled (`Link Enabled: None` / active), `gpresult` showed `GPO-Drive-Mappings-and-Shortcuts` as the **Winning GPO** mapping `P:` and `S:` to `\\ServerLab2026DC\...`. Disabling its link and using `Replace` in `GPO-FS-Drive-Mappings` resolved the conflict.
* **Share Name Mismatches:** Typos in UNC paths such as `\\FS\Dep_IT$` and `\\FS\Dep_Sales$` (missing `t` compared to `dept_it$` and `Dept_Sales$`) caused lookup failures (`0x80070043`). Exact character-for-character matching with the SMB share names on `FS` fixed the mappings. * **Empty `net view \\FS` & Error Codes `0x80070043` / `0x80070015`:** An unaligned folder rename (`AvaTech$$` to `AvaTech`) or stopped `Server` (`LanmanServer`) service resulted in `There are no entries in the list.` on `net view \\FS` and failed Drive Maps (`0x80070043` / `0x80070015`) in `gpresult`. Fixing the folder/share alignment, starting required services, and re-running `gpupdate /force` + sign-out/sign-in restored normal drive mapping.
