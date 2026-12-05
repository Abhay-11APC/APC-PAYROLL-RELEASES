# APC Payroll — installers

Installers only (no source code, no data). The APC Payroll app on each PC checks this place at start and every 10 minutes
and installs a newer version only if the release is signed with APC's private key.

- Current version: **2.30.5** — in 2 pieces (`Vetan-Payroll-Setup-2.30.5.exe.p1` … `.p2`); the app joins and checks them.
  SHA-256 of the whole installer: `c2df0eb6577d139dc2cf82b72b62134e25a685205ca73a1d4baa134351813c8b`
- Bridge version for older PCs: **2.16.1** — `Vetan-Payroll-Setup-2.16.1.exe`

To install on a new PC (or repair one): download **`APC-PAYROLL-Online-Setup.exe`** (small) and run it; the app then
updates itself to the current version at its first start.
