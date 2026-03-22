# Features & Design Overview

This page dives deep into **how** the MTA:SA PostgreSQL module works and the philosophy behind its design.

---

### 1. Why PostgreSQL for MTA:SA?
Standard MySQL modules are great, but PostgreSQL brings enterprise features to your game server.

#### JSONB Integration
PostgreSQL's **JSONB** (Binary JSON) is not just a storage format. It's fully **indexable**. 
- You can create a GIN index on your JSON column.
- Searching for a specific item inside 1,000,000 player inventories is extremely performant.

#### Geometric Types
MTA relies heavily on coordinates. PostgreSQL has native support for:
- `point` (x, y)
- `box` (Top-Left, Bottom-Right)
- `circle` (Center, Radius)
You can use native SQL operators like `@>` (contains) to check if a player's position is inside a zone directly in the database.

#### Native Arrays
Instead of creating complex link-tables for simple concepts like "Player Skins" or "Factions", you can use **Native Arrays** (`INT[]`, `TEXT[]`). 
- Our module allows you to interact with these using standard Lua tables and JSON mappings.

#### Full Text Search (FTS)
PostgreSQL can index large text blocks (like admin logs or player chat logs) for fast keyword searching, avoiding slow `LIKE %...%` queries.

---

### 2. Asynchronous Worker Architecture
Traditional modules may block the main thread under heavy loads. Synchronous queries can cause server stalls.

**The Implementation:**
- Every query you send via `pgQuery`, `pgExec`, etc., is pushed into a **Thread-Safe Queue**.
- A dedicated **Worker Thread** processes the PostgreSQL communication in the background.
- Once finished, the result is sent back to the main thread via a synchronization queue to trigger your Lua callback. This prevents frame drops during execution.

---

### 3. Monolith Design
Dependencies are statically linked to avoid DLL hell.

**The Implementation:**
- We link dependencies statically. OpenSSL, LibPQ, Intl, Iconv, Glaze, and Zlib are integrated into `mta_pgsql.dll`.
- You get a single robust file that works out of the box.

---

### 4. Modern C++23 Standard
- **Glaze (C++23 Backend)**: Ensuring minimal overhead in Lua<->PostgreSQL communication. 
- **Binary Stability**: Using modern C++ ensures memory safety and high performance.

---

### 5. Future Roadmap
- **LISTEN / NOTIFY**: Real-time cross-resource communication via Database events.
- **Linux x86_64 Support**: Expanding platform compatibility.
