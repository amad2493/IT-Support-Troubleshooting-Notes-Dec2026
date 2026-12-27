# Local SQL Server Express & ODBC Connectivity Notes

Troubleshooting checklist based on connecting a local Python Flask application to **Microsoft SQL Server Express** using `pyodbc` (documented during my UNITAR Project Paper, BiteBatch).

## 1. Confirm SQL Server Service Is Running

1. Press `Win + R`, type `services.msc`, and press Enter.
2. Locate **SQL Server (SQLEXPRESS)** (or your named instance).
3. Ensure its status is **Running** and startup type is **Automatic**.
4. If it is stopped, right-click and choose **Start**.

## 2. Check Protocols in SQL Server Configuration Manager

1. Open **SQL Server Configuration Manager**.
2. Go to **SQL Server Network Configuration > Protocols for SQLEXPRESS**.
3. Make sure **Shared Memory** is enabled for local access (and **TCP/IP** if connecting over localhost port or network).
4. Restart the SQL Server service after changing protocol settings.

## 3. Verify Login & Database in SSMS

1. Open **SQL Server Management Studio (SSMS)**.
2. Connect to `localhost\SQLEXPRESS` using **Windows Authentication** (confirm the exact instance name shown in SSMS).
3. Confirm the target database exists and tables are accessible.

## 4. Check Installed ODBC Driver Name

Run this quick Python check to see the exact driver names installed on Windows:

```python
import pyodbc
print(pyodbc.drivers())
```

Use an exact installed driver name in your connection string, for example:

```python
conn_str = (
    "DRIVER={SQL Server};"
    "SERVER=localhost\\SQLEXPRESS;"
    "DATABASE=BiteBatchDB;"
    "Trusted_Connection=yes;"
)
conn = pyodbc.connect(conn_str)
```

*(Note: newer setups often install `ODBC Driver 17 for SQL Server` or `ODBC Driver 18 for SQL Server`. With Driver 18 on local dev machines, `Encrypt=no;` or `TrustServerCertificate=yes;` may be required for self-signed local certificates.)*

## 5. Common Errors & Fixes

- **`Data source name not found`:** The `DRIVER={...}` name does not match what `pyodbc.drivers()` reports. Install the Microsoft ODBC Driver for SQL Server or update the string to match.
- **`Server does not exist or access denied`:** Wrong instance name (check `localhost\SQLEXPRESS` vs `.\SQLEXPRESS`), SQL Server service is stopped, or the Windows account lacks database permissions.
- **Permission error on tables:** Verify the Windows/SQL user has read/write access to the target database in SSMS under **Security > Logins**.
