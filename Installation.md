# 🚀 Quick Start & Installation Guide

Getting started with our **Monolith** module is easier than ever. 🦁🛡️💎

### 🛡️ 1. Installation

1.  **Download it**: Go to the **[Releases](https://github.com/Allerek/mtasa-postgresql/releases)** tab and grab the latest `mta_pgsql_win64.dll`.
2.  **Rename & Move**: Rename it back to **`mta_pgsql.dll`** (for server recognition) and put it in:
    `[SERVER_ROOT]/x64/modules/mta_pgsql.dll`
3.  **Configure**: Open your `mtaserver.conf` and add:
    ```xml
    <module src="mta_pgsql.dll" />
    ```
4.  **No more DLLs**: You don't need any external OpenSSL/PostgreSQL libraries in the server root! 🐘✨

---

### 🏛️ 2. First Connection (DSN String)

The module uses a standard "Connection String" (DSN) to reach the database.

**Basic Setup:**
```lua
local connection = pgConnect("host=localhost dbname=mta_db user=player password=top_secret")
if connection then
    outputDebugString("PostgreSQL is online! 🚀")
end
```

**Common Parameters:**
- `host`: Database server IP or domain.
- `port`: Default is 5432.
- `dbname`: Your database name.
- `user`: Database username.
- `password`: Database password.
- `sslmode`: `require` (if you need encryption).

---

### 🏹 3. Testing with `test-resource`

Each release comes with a **`test-resource`** folder. 
1.  Put it in your `resources/` directory.
2.  Run `/start test-resource`.
3.  Check the server log to see the asychronous magic happen! 🛡️
