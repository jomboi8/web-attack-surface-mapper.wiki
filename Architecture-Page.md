# Architecture

APGUARD follows a layered architecture consisting of the following components:

Frontend
Backend API
Scanning Engine
Database

---

## Core Components

### Frontend

A single page application written in Vanilla JavaScript.

Provides:

* login interface
* target management
* scan dashboard
* reporting interface

---

### Backend

The backend is written in Go and exposes REST API endpoints.

Responsibilities include:

* authentication
* scan management
* vulnerability storage
* scheduling
* reporting

---

### Scan Engine

The scan engine performs automated vulnerability testing using concurrent goroutines.

Each parameter of a target URL is tested with attack payloads.

---

### Database

All data is stored in SQLite.

The database tracks:

* users
* targets
* scans
* vulnerabilities
* audit logs
