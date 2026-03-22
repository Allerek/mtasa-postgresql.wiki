# ⚡️ Asynchronous Querying Guide

### 🦁 Heart of the Module: All database queries run in the background. 🛡️🏹

#### 1. pgQuery / connection:query: Simple Query with Callback
This is used for **SELECT** statements that return data.

```lua
-- Procedural
pgQuery(connection, "SELECT name, level FROM players WHERE id > $1", 10, function(result)
    -- ...
end)

-- OOP Syntax
connection:query("SELECT name, level FROM players WHERE id > $1", 10, function(result)
    -- ...
end)
```

#### 2. pgExec / connection:exec: Execute Commands (DML)
Used for **INSERT, UPDATE, DELETE** where you don't need a result set.

```lua
-- Procedural
pgExec(connection, "INSERT INTO players (name, level) VALUES ($1, $2)", "Allerek", 100)

-- OOP Syntax
connection:exec("INSERT INTO players (name, level) VALUES ($1, $2)", "Allerek", 100)
```

#### 3. pgFetchOne / connection:fetchOne: Get a Single Record
Handy shortcut for fetching one row (like a single user's data).

```lua
-- Procedural
pgFetchOne(connection, "SELECT * FROM players WHERE id=$1", 1, function(row)
    if row then print(row.name) end
end)

-- OOP Syntax
connection:fetchOne("SELECT * FROM players WHERE id=$1", 1, function(row)
    if row then print(row.name) end
end)
```

#### 🏹 4. Transactions (WIP)
Currently, you can use raw `BEGIN`, `COMMIT`, and `ROLLBACK` commands via `pgExec`. ✨
```lua
pgExec(connection, "BEGIN")
-- ... your queries ...
pgExec(connection, "COMMIT")
```

---

### ✨ Pro-Tip: Zero Blocking!
Unlike old MySQL modules, our queries **NEVER block the main thread**. Your server's FPS will stay perfectly stable even during massive database heavy-lifting. ⚡️🚀🛡️
