# 🛡️ Features & Design Overview

This page dives deep into **how** the MTA:SA PostgreSQL module works and the philosophy behind its design. 🗺️🦁🏹

---

### 🐘 1. Why PostgreSQL for MTA:SA? (The Powerhouse)
Standard MySQL modules are great, but PostgreSQL brings "Enterprise" features to your game server.

#### 🐘💎 JSONB Mastery (Better than MySQL JSON)
PostgreSQL's **JSONB** (Binary JSON) is not just a storage format. It's fully **indexable**. 
- You can create a GIN index on your JSON column.
- Searching for a specific item inside 1,000,000 player inventories takes milliseconds. ⚡️

#### 🗺️ Geometric Types (Perfect for Games)
MTA is all about coordinates. PostgreSQL has native support for:
- `point` (x, y)
- `box` (Top-Left, Bottom-Right)
- `circle` (Center, Radius)
You can use native SQL operators like `@>` (contains) to check if a player's position is inside a zone **directly in the database**! 🦁🏹

#### 🗡️ Native Arrays
Instead of creating complex link-tables for simple things like "Player Skins" or "Factions", you can use **Native Arrays** (`INT[]`, `TEXT[]`). 
- Our module allows you to handle these as indexed Lua tables.

#### 🔍 Full Text Search (FTS)
PostgreSQL can index large text blocks (like admin logs or player chat logs) for incredibly fast keyword searching. No more slow `LIKE %...%` queries. 🦁🔍

---

### ⚡️ 2. Asynchronous Worker Architecture
The biggest problem with traditional database modules is **Main Thread Blocking**. When a query is slow, the whole server freezes (0 FPS). 🛑

**Our Solution:**
- Every query you send via `pgQuery`, `pgExec`, etc., is pushed into a **Thread-Safe Queue**.
- A dedicated **Worker Thread** picks up the query and talks to PostgreSQL in the background. 🏎️⚡️
- Once finished, the result is sent back to the main thread via a **Synchronization Queue** and triggers your Lua callback. No lags, ever. 🥂

---

### 🏗️ 3. The Monolith Philosophy
No one likes downloading 10 different `.dll` files only to find out one is missing. 

**Our Solution:**
- We link **everything** statically. OpenSSL, LibPQ, Intl, Iconv, Glaze, and Zlib are all "baked" into `mta_pgsql.dll`.
- You get a single, robust file that works out of the box. 🛡️💎🚀

---

### 🏛️ 4. Modern C++23 Standard
- **Glaze (C++23 Backend)**: One of the fastest JSON libraries ever built, ensuring zero overhead in Lua<->PostgreSQL communication. 
- **Binary Stability**: Using modern C++ ensures memory safety and extreme performance.

---

### 🚀 Future Roadmap
- **LISTEN / NOTIFY**: Real-time cross-resource communication via Database events. 📡
- **Linux x86_64 Support**: The expansion continues. 🐧🏙️
