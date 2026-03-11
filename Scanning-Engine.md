<html><head></head><body><h1>Scanning Engine</h1><p>The scanning engine is responsible for performing vulnerability detection.</p><hr><h2>Scan Process</h2><p>When a scan is started the following steps occur:</p><ol><li><p>A scan record is created in the database</p></li><li><p>The scan engine launches a background goroutine</p></li><li><p>The engine sends HTTP requests containing attack payloads</p></li><li><p>Responses are analyzed for vulnerability indicators</p></li><li><p>Detected vulnerabilities are stored in the database</p></li></ol><hr><h2>Concurrency Model</h2><p>APGUARD uses Go goroutines to scan parameters concurrently.</p><p>This improves scan speed while maintaining efficient resource usage.</p><hr><h2>Detection Methods</h2>
Vulnerability | Detection
-- | --
SQL Injection | Database error messages
XSS | Payload reflection in HTML
LFI | File content patterns
Misconfiguration | Response headers or directory listing

</body></html>