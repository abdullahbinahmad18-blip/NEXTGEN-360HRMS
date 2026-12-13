# NEXTGEN 360° HRM (demonstration build)
Stack: Node.js + Express, SQLite (better-sqlite3), vanilla JS single-page UI. Demo data only.
## Run on Windows (Node.js 18+ from nodejs.org)
    cd nextgen360
    npm install
    npm start
Open http://localhost:3000. The database (data.db) is created and seeded on first start.
## Reset demo data
    npm run reset
    npm start
## Demo accounts (local demo only)
| Role | Username | Password |
|---|---|---|
| Employee, Marketing (EMP001) | ahmad | Ahmad@Mkt#2026 |
| Employee, HR (EMP002) | sara | Sara@HR#2026 |
| Employee, IT (EMP003) | ali | Ali@IT#2026 |
| HR Manager | admin_manager | Manager@HR#2026 |
| HR Officer | hr_officer | Officer@HR#2026 |
| System Administrator | system_admin | SysAdmin@360#2026 |
## Structure
server.js (API, schema, seed, auth) · public/index.html (UI) · data.db (generated)
## Not implemented
File uploads for complaints, report export, department leave calendars, admin settings page, audit-log viewer (logs are written to the audit table), rate limiting, React/Tailwind, automated test suite.
