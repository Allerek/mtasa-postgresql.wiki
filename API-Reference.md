# 📚 Full API Reference - Version 0.2.0a

### 🛡️ Connection API
- **`pgConnect(config)`**: Establish a new connection. 🔗
  - **`config`**: Can be a **DSN string** OR a **Lua Table**.
  - Possible Table Keys: `host`, `port`, `user`, `password`, `dbname`, `options`, `schema`. 
  - Returns `connection` (userdata) or `false` on failure.
- **`pgClose(connection)`**: Disconnect from the database. 🔌

### ⚡️ Querying API (Asynchronous)
- **`pgQuery(connection, sql [, params...], callback)`** / **`connection:query(...)`**: Execute SELECT query.
  - `callback(result)`: `result` is a Lua table (all rows).
- **`pgExec(connection, sql [, params...])`** / **`connection:exec(...)`**: Execute DML (INSERT, UPDATE, DELETE).
- **`pgFetchOne(connection, sql [, params...], callback)`** / **`connection:fetchOne(...)`**: Fetch a single row mapping.
  - `callback(row)`: `row` is a single Lua table.
- **`pgFetchValue(connection, sql [, params...], callback)`** / **`connection:fetchValue(...)`**: Fetch a single scalar value.

### Transaction API
- **`pgBegin(connection)`** / **`connection:begin_tx()`**: Start transaction.
- **`pgCommit(connection)`** / **`connection:commit()`**: Commit transaction.
- **`pgRollback(connection)`** / **`connection:rollback()`**: Rollback transaction.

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
