# Installation

## Requirements

Before installing APGUARD ensure the following tools are installed.

### Required

* Go 1.21+
* Node.js 18+
* build-essential
* SQLite3 development libraries

Install dependencies on Debian/Ubuntu/Kali:

```
sudo apt install build-essential libsqlite3-dev
```

---

## Clone Repository

```
git clone https://github.com/jomboi8/apguard.git
cd apguard
```

---

## Install Go Dependencies

```
go mod download
```

---

## Build Frontend

```
cd frontend
npm install
npm run build
cd ..
```

---

## Optional: Install Wails

```
go install github.com/wailsapp/wails/v2/cmd/wails@latest
```
