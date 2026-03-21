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

### 🏛️ 2. Connecting to Database

The module supports two ways to connect. Pick your favorite! 🤜🦁🤛

#### A. The Professional Table way (Recommended)
This is clean, readable, and very Lua-centric.
```lua
local connection = pgConnect({
    host = "localhost",
    dbname = "mta_db",
    user = "username",
    password = "top_secret",
    port = 5432
})
```

#### B. The Classic DSN String
Standard PostgreSQL connection string.
```lua
local connection = pgConnect("host=localhost dbname=mta_db user=username password=top_secret")
```

---

### 🏹 3. Testing with `test-resource`

Each release comes with a **`test-resource`** folder. 
1.  Put it in your `resources/` directory.
2.  Run `/start test-resource`.
3.  Check the server log to see the asynchronous magic happen! 🛡️
