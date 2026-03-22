# Working with JSONB

PostgreSQL's **JSONB** is an advanced way to store and query JSON data with binary performance.

### 1. Storing Lua Tables directly
There is native integration. You can pass a Lua table directly into a JSONB column without any manual `toJSON` calls.

```lua
local playerData = {
    inventory = {"Sword", "Healing Potion", "Shield"},
    settings = {
        lang = "PL",
        vol = 80
    }
}

-- The table is serialized automatically by the module's C++ Backend
connection:exec("INSERT INTO players (meta) VALUES ($1)", playerData)
```

### 2. Connecting JSON arrays to TEXT[] 
If you prefer working with native Postgres `TEXT[]` array columns, you can simply cast the JSON variable passed by the module:
```lua
local myItems = {"Wood", "Stone", "Iron"}
connection:exec("INSERT INTO players (inventory_array) VALUES (ARRAY(SELECT jsonb_array_elements_text($1::jsonb)))", myItems)
```

### 3. Reading JSONB back to Lua Tables
When you fetch a JSONB column, it arrives automatically parsed as a **Lua Table**.

```lua
connection:fetchOne("SELECT meta FROM players WHERE name=$1", "Allerek", function(row)
    if row and row.meta then
        print("First Item: " .. row.meta.inventory[1])
        print("Language: " .. row.meta.settings.lang)
    end
end)
```

### 4. Querying inside JSON 
Leverage SQL logic to query natively inside your stored JSON structures.

```lua
-- Find all players who have a "Sword" in their inventory list
connection:query("SELECT name FROM players WHERE meta->'inventory' ? $1", "Sword", function(result)
    for i, row in ipairs(result) do
        print("Found matching player: " .. row.name)
    end
end)
```

---

### Implementation Reference
The module pairs **Glaze (C++23)** to transform data between the Lua Stack and JSON. This minimizes overhead when parsing and serializing JSON internally.
