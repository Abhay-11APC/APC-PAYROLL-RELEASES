# APC Payroll — installers

Installers only (no source code, no data). The APC Payroll app on each PC checks this place at start and every 10 minutes
and installs a newer version only if the release is signed with APC's private key.

- Current version: **2.54.4** — in 2 pieces (`Vetan-Payroll-Setup-2.54.4.exe.p1` … `.p2`); the app joins and checks them.
  SHA-256 of the whole installer: `c13440e5850d10c5a9f3a799e5a4b8019c0f86c590ce9cf2d7106649ccc2505c`
- Bridge version for older PCs: **2.16.1** — `Vetan-Payroll-Setup-2.16.1.exe`

To install on a new PC (or repair one): download **`APC-PAYROLL-Online-Setup.exe`** (small) and run it; the app then
updates itself to the current version at its first start.
