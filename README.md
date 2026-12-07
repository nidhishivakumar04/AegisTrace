# AegisTrace
AegisTrace is a lightweight Mini SIEM & Defensive Security Workbench built using only the Python standard library (no pip install needed), with both a CLI and a local Web Dashboard. It demonstrates three core cybersecurity pillars:

1.Mini SIEM Log Intrusion Detector (log_analyzer.py)
Parses Apache/Nginx web access logs and Linux SSH auth logs.
Detects SQL Injection, XSS, Path Traversal, OS Command Injection, security scanners (Nikto, sqlmap), directory enumeration bursts, and sliding-window SSH/login brute-force attacks (including post-brute-force compromise).
Tags every alert with MITRE ATT&CK IDs (T1190, T1110, T1083, T1059, T1595), calculates an overall risk score (0–100), and exports Text, JSON, or Markdown reports.

2.Offline Phishing URL Inspector (url_inspector.py)
Inspects URLs statically (no network calls) for raw IP hostnames, @ authority masking, Punycode/IDN homographs, Levenshtein brand typosquatting (e.g., paypa1.com), high-risk TLDs, URL shorteners, and unencrypted HTTP login endpoints.

3.Password Entropy & Cryptography Lab (crypto_lab.py)
Audits password entropy (raw & effective bits), checks dictionary/leetspeak/sequence weaknesses, and estimates crack times for throttled online vs. GPU SHA-256 vs. PBKDF2 attacks.
Compares legacy MD5 and unsalted SHA-256/SHA-512 against salted PBKDF2-HMAC-SHA256 with constant-time verification (hmac.compare_digest).
