# Welcome to MTA:SA PostgreSQL Wiki

A high-performance, asynchronous, and memory-safe PostgreSQL module for Multi Theft Auto.

This module is designed for developers who need robust performance and modern database features like **JSONB**, without blocking the server's execution thread.

### Navigation
- **[[Home]]**
- **[[Quick Start & Installation|Installation]]**
- **[[Features & Design Overview|Features-Overview]]**
- **[[Asynchronous Querying Guide|Async-Queries]]**
- **[[Working with JSONB|JSONB-Usage]]**
- **[[Full API Reference|API-Reference]]**

---

### Why use this module?
- **Zero Frame Drops**: Everything executes asynchronously.
- **Modern C++23 Power**: Utilizing native C++ standards for execution speed and memory safety.
- **Monolith Build**: Core dependencies are statically compiled, eliminating external DLL requirements.
- **Native JSON Support**: Automatically marshals Lua tables safely into PostgreSQL JSONB constructs.
- **OOP and Procedural Options**: Exposes fully-typed Userdata allowing you to build natively with Object-Oriented paradigms.

> _This is an Alpha/Beta version. Please report any issues on the issue tracker._
