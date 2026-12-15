# Organ Sharing – Donor & Finder Application

A Flask + MySQL educational mini-project based on the supplied synopsis.

## Modules
1. Donor Registration and Donor Management
2. Recipient / Finder Request
3. Organ Information and Awareness
4. Search and Filtering (admin-only in this prototype)
5. Admin Verification and Record Management
6. Request Status Tracking

Also includes basic profile management and contact support.

## Important safety boundary
This is a college demonstration prototype. It does not identify medically suitable donors,
perform compatibility checks, expose donor contact details, match donors to recipients,
allocate organs, or arrange transplantation. Real organ donation and transplantation must
be managed through authorized hospitals and statutory systems. Use fictional test records only.

## Requirements
- Python 3.10+
- MySQL Server 8.x (or compatible)
- VS Code
- Chrome / Firefox / Edge

## Setup on Windows

### 1. Create and activate virtual environment
```powershell
python -m venv venv
venv\Scripts\activate
```
If PowerShell blocks activation, use Command Prompt:
```cmd
venv\Scripts\activate.bat
```

### 2. Install Python packages
```bash
pip install -r requirements.txt
```

### 3. Create the database
Start MySQL Server, then open MySQL Workbench or MySQL Command Line Client.
Run/import `schema.sql`.

The SQL script creates a database named `organ_sharing` and all required tables.

### 4. Configure database connection
Default settings in `app.py` are:
- host: localhost
- port: 3306
- user: root
- password: empty
- database: organ_sharing

If your MySQL root account has a password, set environment variables before running.

PowerShell example:
```powershell
$env:DB_HOST="localhost"
$env:DB_PORT="3306"
$env:DB_USER="root"
$env:DB_PASSWORD="YOUR_MYSQL_PASSWORD"
$env:DB_NAME="organ_sharing"
$env:SECRET_KEY="replace-with-a-long-random-secret"
python app.py
```

Command Prompt example:
```cmd
set DB_HOST=localhost
set DB_PORT=3306
set DB_USER=root
set DB_PASSWORD=YOUR_MYSQL_PASSWORD
set DB_NAME=organ_sharing
set SECRET_KEY=replace-with-a-long-random-secret
python app.py
```

### 5. Create the first administrator
Register a normal user through the website, then promote that account using MySQL Workbench:

```sql
USE organ_sharing;
UPDATE users SET role='admin' WHERE email='your-admin-email@example.com';
```

Log out and log in again to load the admin role into the session.

### 6. Run the application
```bash
python app.py
```
Open http://127.0.0.1:5000

## Test flow
1. Register a Donor account and submit donation interest.
2. Register a Finder account and submit a fictional assistance request.
3. Promote a test account to admin using the SQL command above.
4. Login as admin and review records.
5. Use Search & Filter to filter by organ category and city.
6. Update demo statuses and verify the dashboard.

## Notes
- Never use real patient medical details or identity documents in this prototype.
- Do not deploy the Flask development server or debug mode to production.
- Before real deployment, add CSRF protection, HTTPS, secure cookie settings, rate limiting,
  audit logging, access reviews, backups, privacy notices and a security assessment.
- A real-world service requires formal institutional/legal review and integration only with
  authorized transplant institutions and official processes.
