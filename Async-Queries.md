# ⚡️ Asynchronous Querying Guide

### 🦁 Heart of the Module: All database queries run in the background. 🛡️🏹

#### ⚡️ 1. pgQuery: Simple Query with Callback
This is used for **SELECT** statements that return data.

```lua
-- Simple query with one parameter ($1)
pgQuery(connection, "SELECT name, level FROM players WHERE id > $1", 10, function(result)
    if result then
        for i, row in ipairs(result) do
            outputChatBox("Found Player: " .. tostring(row.name) .. " (Level: " .. tostring(row.level) .. ")")
        end
    else
        outputDebugString("Query error or no rows found.")
    end
end)
```

#### 🛡️ 2. pgExec: Execute Commands (DML)
Used for **INSERT, UPDATE, DELETE** where you don't need a result set.

```lua
-- Insert new player record
pgExec(connection, "INSERT INTO players (name, level) VALUES ($1, $2)", "Allerek", 100)
```

#### 🐘 3. pgFetchOne: Get a Single Record
Handy shortcut for fetching one row (like a single user's data).

```lua
pgFetchOne(connection, "SELECT * FROM players WHERE id=$1", 1, function(row)
    if row then
        outputChatBox("Loaded " .. row.name)
    end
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
