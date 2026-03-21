# 📚 Full API Reference - Version 0.1.0a

### 🛡️ Connection API
- **`pgConnect(dsn_string)`**: Establish a new connection. 
  - Returns `connection_pointer` (userdata).
- **`pgClose(connection)`**: Disconnect from the database. 🔌

### ⚡️ Querying API (Asynchronous)
- **`pgQuery(connection, sql [, params...], callback)`**: Execute SELECT query in the worker thread.
  - `callback(result)`: `result` is a Lua table (result set).
- **`pgExec(connection, sql [, params...])`**: Execute DML commands (INSERT, UPDATE, DELETE).
  - No callback required.
- **`pgFetchOne(connection, sql [, params...], callback)`**: Fetch a single row.
  - `callback(row)`: `row` is a single Lua table (row mapping).
- **`pgFetchValue(connection, sql [, params...], callback)`**: Fetch a single value (e.g., `COUNT(*)`).
  - `callback(value)`: `value` is the first column of the first row.

### 🐘 Data Types & Mapping

| PostgreSQL Type | Lua Type      | Native Handling? |
|-----------------|---------------|-----------------|
| `INT`, `BIGINT` | `number`      | ✅              |
| `TEXT`, `VARCHAR`| `string`      | ✅              |
| `BOOLEAN`       | `boolean`     | ✅              |
| `NULL`          | `nil`         | ✅              |
| `JSONB`         | `table`       | ✅ (Powered by Glaze) |
| `DATE`, `TIMESTAMP`| `string` (ISO) | ✅              |

---

### ✨ Built-In Security
Our API uses **libpq-style parameter binding** (`$1`, `$2`, etc.). This automatically prevents **SQL Injection**! 🛡️🏹
