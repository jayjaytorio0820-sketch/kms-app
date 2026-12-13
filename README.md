# KMS — Key Management System

Two Android apps built from one codebase:

- **KMS Driver** (`driver/`): login, Clearance Form (Name, Plate #, Unit #), Generate QR (valid 5 minutes)
- **KMS Operator** (`operator/`): login, live camera QR scanner, Details, Confirm Details, History

Shared page: `web/index.html`. Shared Android code: `common/`. Each app's role is set in `<module>/src/main/assets/role.js`.
GitHub Actions builds both APKs and pushes them to the `apk` branch.

Demo accounts: driver / 1234, helper / 1234 (Driver app); operator / 1234 (Operator app).

## Server and admin website

- Database/server: Supabase project `kms` (tables `accounts`, `sessions`, `clearances`; the apps and website talk to it only through `kms_*` functions).
- Admin website (GPS Operators only): `admin/index.html`, deployed on Vercel with root directory `admin`.
- Starter accounts: operator / 1234, driver / 1234, helper / 1234. Change these passwords in the website's Accounts page.
