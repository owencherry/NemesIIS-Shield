# NemesIIS-Shield

Minimalist, dependency-free PowerShell and WAF toolkit for post-patch compromise assessment, `machineKey` rotation, and exposure auditing against **NemesIIS (`CVE-2026-142748` / `CVE-2026-105519`)**.

## Why This Exists

Installing Microsoft's security updates closes the pre-authentication RCE vector, **but does not evict existing web shells or invalidate previously extracted `machineKey` secrets**. If an IIS server was internet-facing prior to patching, full remediation requires verifying that no compiler artifacts (`vbc.exe` / `csc.exe`) were triggered and rotating cryptographic keys across application pools.

## Components & Permissions

| Component | Mode | Required Privileges | Purpose |
| :--- | :--- | :--- | :--- |
| `scripts/Invoke-NemesIISAudit.ps1` | **Read-Only** | Log / Event Reader | Scans IIS logs, Windows Event Logs, and `Temporary ASP.NET Files` for IoCs; exports JSON/CSV. |
| `scripts/Invoke-NemesIISRemediation.ps1` | **Write** (`-WhatIf`) | Local Administrator | Backs up configs and rotates `AES`/`HMACSHA256` `machineKey` values across IIS pools. |
| `rules/waf-virtual-patch.rules` | **Edge Block** | WAF Admin | Virtual patch signatures for Cloudflare, AWS WAF, and ModSecurity. |

## Usage

Clone the repository, audit the scripts line by line, and validate on a single staging server first:

```powershell
git clone https://github.com
cd NemesIIS-Shield

# 1. Run non-intrusive audit and export report (Safe for production)
Set-ExecutionPolicy Bypass -Scope Process -Force
.\scripts\Invoke-NemesIISAudit.ps1 -ExportReport "C:\Temp\NemesIIS_Audit.json"

# 2. Preview key rotation without modifying files (Dry Run)
.\scripts\Invoke-NemesIISRemediation.ps1 -BackupConfig -RotateMachineKey -WhatIf

# 3. Apply key rotation (after installing official Microsoft patches + reboot)
.\scripts\Invoke-NemesIISRemediation.ps1 -BackupConfig -RotateMachineKey -Confirm
```

## Example Audit Output

```text
[INFO] Host: IIS-PROD-04 | OS: Windows Server 2022 | PowerShell: 5.1.20348.2849
[INFO] Scanning IIS W3C logs and Event Logs for NemesIIS exploitation patterns...
[PASS] No suspicious vbc.exe or csc.exe child processes spawned by w3wp.exe.
[PASS] No unauthorized App_Web_*.dll artifacts found in Temporary ASP.NET Files.
[WARN] Site 'InternalERP' (C:\inetpub\wwwroot\erp\web.config):
       - machineKey predates OOB patch installation (rotation recommended).

Audit complete. Report exported to: C:\Temp\NemesIIS_Audit.json
```

## Scope & Operational Notes

* **Zero External Calls:** Plain-text PowerShell using native .NET cryptographic libraries (`RNGCryptoServiceProvider`). No `Invoke-WebRequest`, no Base64 payloads, and no third-party modules.
* **Session Invalidation:** Rotating `machineKey` triggers an ASP.NET AppDomain recycle and invalidates active Forms Authentication cookies and ViewState tokens.
* **Patches First:** Always apply Microsoft's official December 2026 updates (`CVE-2026-142748` / `CVE-2026-105519`) and perform a full server reboot before rotating keys.

## Contact & License

* **License:** MIT — see `LICENSE` for details.
* **Incident Triage:** If your audit report flags confirmed `vbc.exe` / `csc.exe` execution anomalies or pre-patch compromise on a large IIS farm and you need a second pair of eyes for forensic triage
