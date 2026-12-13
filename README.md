# KMS — Key Management System

Two Android apps built from one codebase:

- **KMS Driver** (`driver/`): login, Clearance Form (Name, Plate #, Unit #), Generate QR (valid 5 minutes)
- **KMS Operator** (`operator/`): login, live camera QR scanner, Details, Confirm Details, History

Shared page: `web/index.html`. Shared Android code: `common/`. Each app's role is set in `<module>/src/main/assets/role.js`.
GitHub Actions builds both APKs and pushes them to the `apk` branch.

Demo accounts: driver / 1234, helper / 1234 (Driver app); operator / 1234 (Operator app).
