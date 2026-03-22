# Quick Start & Installation Guide

Getting started with the module is straightforward.

### 1. Installation

1.  **Download**: Navigate to the **[Releases](https://github.com/Allerek/mtasa-postgresql/releases)** tab and download the latest `mta_pgsql_win64.dll`.
2.  **Rename & Move**: Ensure it's named **`mta_pgsql.dll`** (to assist with uniform server recognition) and place the module in your server modules folder:
    `[SERVER_ROOT]/x64/modules/mta_pgsql.dll`
3.  **Configure**: Open your `mtaserver.conf` and declare the module:
    ```xml
    <module src="mta_pgsql.dll" />
    ```
4.  **No Extraneous Files**: No external OpenSSL or PostgreSQL libraries are required in the server root. Everything is bundled together inherently.

---

### 2. Connecting to Database

The module supports two types of connection setups. Choose the one that best fits your project infrastructure. Both will return a native OOP connection Userdata pointer allowing subsequent access via `db:query()`.

#### A. Using a Configuration Table (Recommended)
This approach guarantees clear, readable parameters.
```lua
local db = pgConnect({
    host = "localhost",
    dbname = "mta_db",
    user = "username",
    password = "top_secret",
    port = 5432
})
```

#### B. Conventional DSN String
If your environment maintains databases with a single PostgreSQL connection string format natively:
```lua
local db = pgConnect("host=localhost dbname=mta_db user=username password=top_secret")
```

---

### 3. Verification using `test-resource`

Every build provides an open-source **`test-resource`** folder showcasing procedural alongside object-oriented database implementations. 
1.  Put it in your `resources/` directory.
2.  Run `start test-resource` inside the MTA Console.
3.  Check the server output log to verify sequence execution and view live metrics in your terminal.
