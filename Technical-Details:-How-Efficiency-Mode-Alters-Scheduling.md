# Technical Details: How Efficiency Mode Alters Scheduling

---

## What Changes Internally?

When Efficiency Mode is enabled, Windows:

1. Lowers the process priority class  
2. Enables power throttling flags  
3. Applies EcoQoS scheduling policies  
4. Reduces scheduler execution frequency  

This impacts how often a process receives execution time.

CPU usage percentage alone does not represent scheduling priority.

---

## Why Low CPU Usage Does Not Mean High Performance

You may observe:

- 5% CPU usage  
- Minimal system load  
- Yet visible input lag  

This occurs because the scheduler deprioritizes specific processes.

> The system is not overloaded — it is intentionally limiting execution priority.