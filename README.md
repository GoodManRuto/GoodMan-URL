# goodman_url - C++ URL Threat & Phishing Auditor

**goodman_url** is a high-performance, command-line security tool written in **C++** designed to analyze URLs, detect potential phishing indicators, flag insecure protocols, and evaluate threat risk scores instantly.

---

##  Features

-  **High Performance:** Written in raw C++ for lightning-fast execution.
-  **Protocol Verification:** Detects unencrypted HTTP connections.
-  **Phishing Keyword Detection:** Scans URL structures for sensitive terms (`login`, `verify`, `secure`, etc.).
-  **TLD Risk Assessment:** Flags high-risk domain extensions.
-  **Risk Scoring System:** Generates a structured 0-100 risk score and threat report.

---

##  Compilation & Usage

### 1. Clone the repository
```bash
git clone https://github.com/GoodManRuto/GoodMan-URL.git
cd GoodMan-URL
```

### 2. Compile (needs a C++ compiler such as g++)
```bash
g++ goodman_url.cpp -o goodman_url
```

### 3. Scan a URL
```bash
./goodman_url https://example.com/login
```

## License
MIT License. Free to use and improve responsibly.
