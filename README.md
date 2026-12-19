# APC Payroll — installers

Installers only (no source code, no data). The APC Payroll app on each PC checks this place at start and every 10 minutes
and installs a newer version only if the release is signed with APC's private key.

- Current version: **2.38.6** — in 2 pieces (`Vetan-Payroll-Setup-2.38.6.exe.p1` … `.p2`); the app joins and checks them.
  SHA-256 of the whole installer: `6671b4f143b9f89b4eabb6c1566203a55e6241795b329830a7876208384cb6ca`
- Bridge version for older PCs: **2.16.1** — `Vetan-Payroll-Setup-2.16.1.exe`
- Pilot version (pilot PCs only, `latest-pilot.json`): **2.39.0**

To install on a new PC (or repair one): download **`APC-PAYROLL-Online-Setup.exe`** (small) and run it; the app then
updates itself to the current version at its first start.
