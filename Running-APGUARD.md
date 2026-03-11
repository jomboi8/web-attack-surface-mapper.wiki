# Running APGUARD

APGUARD can run in two different modes.

---

## HTTP Server Mode

This mode runs the backend server and serves the frontend to the browser.

Start the server:

```
go run ./cmd/server/
```

Open:

```
http://localhost:9272
```

---

## Desktop Mode

Run using Wails.

```
wails dev
```

---

## Production Desktop Build

To build the standalone executable:

```
wails build
```

The compiled binary will be located in:

```
build/bin/apguard
```
