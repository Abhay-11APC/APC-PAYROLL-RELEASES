# APC Payroll — installers

Installers only (no source code, no data). The APC Payroll app on each PC checks this place at start and every 10 minutes
and installs a newer version only if the release is signed with APC's private key.

- Current version: **2.39.2** — in 2 pieces (`Vetan-Payroll-Setup-2.39.2.exe.p1` … `.p2`); the app joins and checks them.
  SHA-256 of the whole installer: `8e0c4aa05fd8f5599f28879bf4ee39df0cf29ad2829309880b7d85043604936d`
- Bridge version for older PCs: **2.16.1** — `Vetan-Payroll-Setup-2.16.1.exe`
- Pilot version (pilot PCs only, `latest-pilot.json`): **2.47.0**

To install on a new PC (or repair one): download **`APC-PAYROLL-Online-Setup.exe`** (small) and run it; the app then
updates itself to the current version at its first start.
