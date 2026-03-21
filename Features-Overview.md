# 🛡️ Features & Design Overview

This page dives deep into **how** the MTA:SA PostgreSQL module works and the philosophy behind its design. 🗺️🦁🏹

---

### ⚡️ 1. Asynchronous Worker Architecture
The biggest problem with traditional database modules is **Main Thread Blocking**. When a query is slow, the whole server freezes (0 FPS). 🛑

**Our Solution:**
- Every query you send via `pgQuery`, `pgExec`, etc., is pushed into a **Thread-Safe Queue**.
- A dedicated **Worker Thread** picks up the query and talks to PostgreSQL in the background.
- Once finished, the result is sent back to the main thread via a **Synchronization Queue** and trigger your Lua callback. 🏎️⚡️

### 🐘💎 2. Native JSONB Integration (Powered by Glaze)
PostgreSQL's JSONB is incredibly powerful, but manually converting strings in Lua is slow and painful. 

**Our Solution:**
- We use **[Glaze](https://github.com/stephenberry/glaze)**, a high-performance C++23 JSON library.
- When you pass a Lua table as a parameter, we serialize it to binary JSON internaly. 
- When you fetch a JSONB column, we deserialize it back to a Lua Table automatically.
- This is significantly faster than any `toJSON`/`fromJSON` calls in Lua! 🐘✨🚀

### 🏹 3. Parameter Binding & Security
Stop using `string.format` for SQL queries! It leads to SQL Injection. ⚠️

**Our Solution:**
- We use **Internal Parameter Binding** (`$1`, `$2`, etc.).
- Values are sent separately from the SQL string. PostgreSQL handles the sanitization.
- This makes your database 100% immune to common SQL Injection attacks. 🛡️🛡️

### 🏗️ 4. The Monolith Philosophy
No one likes downloading 10 different `.dll` files only to find out one is missing or has the wrong version. 

**Our Solution:**
- We link **everything** statically. OpenSSL, LibPQ, Intl, Iconv, Glaze, and Zlib are all "baked" into `mta_pgsql.dll`.
- You get a single, robust file that works out of the box. 🥂🛡️💎

### 🏛️ 5. Modern C++23 Standard
We believe in using the best tools available. 
- **C++23** allows us to write safer, cleaner, and faster code.
- We use modern features like `std::expected` for error handling and `std::jthread` for lifecycle management.

---

### 🚀 Future Roadmap
- **Linux Support (x86_64)**: Coming soon! 🐧
- **Connection Pooling**: To handle hundreds of simultaneous connections. ⚡️
- **Prepared Statement Cache**: For even faster repeated queries. 🏎️
