<html><head></head><body><h1>Overview</h1><p>APGUARD is a <strong>self-contained web application vulnerability scanner</strong>.</p><p>It helps security engineers discover vulnerabilities in web applications by sending automated attack payloads and analyzing responses.</p><hr><h2>Supported Deployment Modes</h2><h3>Desktop Application</h3><p>The desktop version uses <strong>Wails v2</strong> to package the scanner into a native executable.</p><p>Advantages:</p><ul><li><p>No browser required</p></li><li><p>Fully offline operation</p></li><li><p>Native window interface</p></li><li><p>Embedded frontend</p></li></ul><hr><h3>Standalone HTTP Server</h3><p>APGUARD can also run as a local server.</p><p>The backend runs in Go and serves the frontend over HTTP.</p><p>Default address:</p><pre><code>http://localhost:9272
</code></pre><p>Advantages:</p><ul><li><p>No desktop dependencies</p></li><li><p>Works on any system with Go installed</p></li><li><p>Easy to develop and debug</p></li></ul><hr><h2>Typical User Workflow</h2><ol><li><p>Launch the application</p></li><li><p>Login to the dashboard</p></li><li><p>Add a target web application</p></li><li><p>Launch a vulnerability scan</p></li><li><p>Review detected issues</p></li><li><p>Generate reports</p></li><li><p>Schedule recurring scans</p></li></ol><hr><h2>Core Technologies</h2>
Component | Technology
-- | --
Backend | Go
Desktop Runtime | Wails v2
Database | SQLite
Frontend | Vanilla JavaScript
Authentication | JWT
Password Security | bcrypt
Scheduling | Cron

</body></html>