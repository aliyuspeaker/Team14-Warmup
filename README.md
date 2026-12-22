# Team 14 — To-Do List App

**ATF AI Challenge | Team Warmup Exercise**

A secure, fast, and easy-to-use To-Do List web application built by Team 14. Each user can create an account, create multiple custom lists, manage tasks, and access their data from any device.

**Live Demo:** https://aliyuspeaker.github.io/Team14-Warmup/
**Repository:** https://github.com/aliyuspeaker/Team14-Warmup

---

## Features

### 1. Authentication
- Sign up and login with email and password
- Passwords are never stored in plain text
- Passwords are hashed with SHA-256 using Web Crypto API before storage
- Each user sees only their own lists and tasks
- Session persistence — user stays logged in after refresh

### 2. List Management
- Create unlimited custom lists with custom names (e.g. School, Work, Home)
- Rename any list
- Delete any list with confirmation
- Switch between lists easily
- Each list shows its task count
- Minimum of one list is always kept

### 3. Task Management
- Add new tasks to the current list
- Edit task text
- Delete tasks with confirmation
- Mark tasks as Completed / Open with checkbox
- Filter tasks: All / Open / Completed
- Clear all Completed tasks
- Live statistics: Total, Open, Completed

### 4. Server Storage
- All user data is stored on a server (KVDB) via HTTPS REST API
- Data is NOT stored only in LocalStorage
- LocalStorage is used only as an offline cache / fallback
- Data persists across devices and browsers
- If the server is temporarily unavailable, the app falls back to cached data and syncs on the next save

### 5. Security
- HTTPS only via GitHub Pages
- SHA-256 password hashing
- No plain-text passwords anywhere in storage
- Per-user data isolation
- No sensitive data in URLs

---

## Test Account (For Evaluation)

**Email:** test@