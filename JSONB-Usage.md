# 🐘💎 Working with JSONB (JSON Power)

PostgreSQL's **JSONB** is a revolutionary way to store and query JSON data with binary performance. 🚀💎

### 🐘 1. Storing Lua Tables directly!
Wait! We have native integration. You can pass a Lua table directly into a JSONB column without any `toJSON` calls! ✨

```lua
local playerData = {
    inventory = {"Sword", "Healing Potion", "Shield"},
    settings = {
        lang = "PL",
        vol = 80
    }
}

-- No toJSON() needed!
pgExec(connection, "INSERT INTO players (meta) VALUES ($1)", playerData)
```

### 💎 2. Reading JSONB back to Lua Tables
When you fetch a JSONB column, it arrives as a **Lua Table** automatically. 🦁🏹

```lua
pgFetchOne(connection, "SELECT meta FROM players WHERE name=$1", "Allerek", function(row)
    if row and row.meta then
        outputChatBox("First Item: " .. row.meta.inventory[1])
        outputChatBox("Language: " .. row.meta.settings.lang)
    end
end)
```

### 🚀 3. Querying INSIDE JSON (PostgreSQL logic)
Power up your SQL queries with JSON operators.

```lua
-- Find all players who have a "Sword" in their inventory list
pgQuery(connection, "SELECT name FROM players WHERE meta->'inventory' ? $1", "Sword", function(result)
    for i, row in ipairs(result) do
        outputChatBox("Knight: " .. row.name)
    end
end)
```

---

### ✨ Pro-Tip: Binary Speed (Powered by Glaze)
Our module uses **Glaze (C++23)** to transform between Lua and JSON. This is one of the fastest JSON libraries ever built, ensuring zero overhead. 🦁⚡️💎
