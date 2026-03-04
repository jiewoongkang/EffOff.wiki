# EffOff Architecture & Design Philosophy

---

## Design Goals

EffOff was created to be:

- Lightweight  
- Safe  
- Non-invasive  
- Automatic  
- Simple to use  

It does not:

- Modify system files  
- Patch kernel components  
- Install drivers  
- Interfere with Windows updates  

---

## How It Works

EffOff:

1. Registers at Windows startup  
2. Monitors process scheduling attributes  
3. Detects Efficiency Mode flags  
4. Restores standard scheduling priority  

All operations occur within normal user-level permissions.

---

## Intended Users

EffOff may be useful for:

- Developers  
- Gamers  
- Content creators  
- Power users  
- Anyone experiencing lag despite low CPU usage  

Especially users who think:

> “My PC isn’t busy, but it still feels slow.”