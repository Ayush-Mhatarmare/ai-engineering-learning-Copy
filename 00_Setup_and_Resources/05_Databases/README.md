## PostgreSQL

- Version: 18.7
- Executable: `C:\Program Files\PostgreSQL\18\bin\psql.exe`
- Windows service: `postgresql-x64-18`
- Service status: Running
- Connection target: localhost:5432
- Database listing verification: Authentication failed; pending verification.

## MySQL

- Version: 8.4.13 Community Server
- Executable: `C:\Program Files\MySQL\MySQL Server 8.4\bin\mysql.exe`
- Windows service: `MySQL84`
- Service status: Running
- Database listing verification: Authentication failed; pending verification.
### MySQL Database Verification

**Authentication:** Successful

**Database:** `ai_learning`

**Tables:**
- `students`

**students table schema:**

| Column | Data type | Constraints |
|---|---|---|
| student_id | INT | Primary Key, Auto Increment, NOT NULL |
| name | VARCHAR(100) | NOT NULL |
| age | INT | NULL |
| course | VARCHAR(100) | NULL |

**Verified commands:**
- `SHOW DATABASES;`
- `USE ai_learning;`
- `SHOW TABLES;`
- `DESCRIBE students;`

**Verification status:** Successful

## Verification Commands

PostgreSQL:
```powershell
psql --version
where.exe psql
Get-Service *postgres*
```

MySQL:
```powershell
mysql --version
where.exe mysql
Get-Service *mysql*
```

**Verification date:** 2026-12-14

**Note:** Database authentication still needs to be verified. No passwords are recorded in this document.
