
# 🛡️ Smart Honeypot — Attack Monitoring & Threat Intelligence Dashboard

A Python-based cybersecurity honeypot designed to simulate vulnerable services, capture suspicious interactions, monitor attacker activity, and visualize collected security events through a Security Operations Center (SOC) dashboard.

The project uses a Flask-based honeypot server to receive simulated attacks and a Streamlit dashboard to analyze the collected information. Kali Linux is used as the testing environment, while the honeypot server can run on a separate Windows host.

---

## 1. Project Overview

Traditional security monitoring systems primarily focus on detecting and blocking suspicious network activity. A honeypot takes a different approach by providing a controlled environment that attracts and records unauthorized interactions.

Smart Honeypot is a lightweight cybersecurity monitoring project that captures simulated malicious activity directed toward a monitored web application.

The server runs on Flask and provides a simulated login environment. When a client submits suspicious input, the application records relevant information, including the source IP address, timestamp, submitted username, attempted input, and browser or client User-Agent.

A separate Streamlit dashboard reads the collected attack logs and presents them in a visual format for security analysis.

The system can be tested using Kali Linux running inside Oracle VirtualBox. This allows security researchers and students to generate controlled test traffic without interacting with external systems.

### How it works

1. The honeypot server starts on the host machine.
2. Kali Linux connects to the server through a configured virtual network.
3. Simulated login attempts and other supported interactions are submitted.
4. Flask records the incoming activity.
5. Attack information is stored in a CSV log.
6. The Streamlit dashboard reads the logs and displays attack statistics.
7. Geographic information is displayed when the source IP can be resolved using the configured GeoIP database.

---

## 2. Project Objectives

The primary objectives are:

- Understand how honeypots collect information about suspicious activity.
- Simulate common web-based attacks in an isolated laboratory environment.
- Monitor repeated login attempts and suspicious input.
- Capture source IP addresses and request metadata.
- Maintain structured attack logs.
- Classify suspicious activity using risk-scoring rules.
- Visualize collected security events through a SOC dashboard.
- Understand the practical relationship between network security, attack monitoring, and threat intelligence.

---

## 3. System Architecture

The system follows a client-server architecture.

### Components

**1. Attacker / Testing Machine**

Kali Linux acts as the testing environment. Security testing utilities such as cURL and Netcat are used to generate controlled requests.

**2. Honeypot Server**

The Flask application receives incoming HTTP requests and records interactions with the simulated web application.

**3. Attack Logging Engine**

The logging component stores request information in a structured CSV file for subsequent analysis.

**4. Risk Classification Module**

Collected information is evaluated using predefined rules to assign risk classifications to supported events.

**5. GeoIP Module**

The GeoIP database is used to resolve geographic information for publicly routable IP addresses when a matching record is available.

**6. SOC Dashboard**

The Streamlit application reads the attack records and presents statistics, charts, timelines, risk classifications, and available geographic information.

### Architecture Flow

Kali Linux → Network Connection → Flask Honeypot → Attack Logging → CSV Storage → Risk Analysis → Streamlit SOC Dashboard

---

## 4. Features

### Honeypot Server
- Flask-based simulated login environment.
- Accepts incoming HTTP requests.
- Captures submitted usernames and attempted passwords.
- Records source IP addresses.
- Captures User-Agent information.
- Stores attack timestamps.
- Supports additional monitored endpoints where configured.

### Attack Monitoring
- Tracks incoming interactions.
- Maintains structured CSV-based attack records.
- Identifies repeated attempts.
- Supports classification of suspicious input and uploaded file types.

### Risk Classification
The dashboard includes rule-based risk classification for supported file types and suspicious inputs.

Example classifications:

| Risk Level | Example |
|---|---|
| HIGH | Executable and script file extensions |
| MEDIUM | PHP, Python and JavaScript files |
| LOW | Ordinary text and image files |
| UNKNOWN | Unrecognized file types |

These classifications are heuristic indicators and do not establish that a file is malicious.

### SOC Dashboard
- Total attack statistics.
- Unique attacker IP statistics.
- Attack-type distribution.
- Latest attack activity.
- Repeated-attempt monitoring.
- Uploaded file-type analysis.
- Risk distribution charts.
- Attacker IP visualizations.
- Attack timeline.
- Geographic mapping when available.

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Flask | Honeypot web server |
| Streamlit | SOC dashboard |
| Pandas | Log processing and analysis |
| Matplotlib | Data visualization |
| GeoIP2 | IP geolocation lookup |
| CSV | Attack log storage |
| Kali Linux | Security testing environment |
| Oracle VirtualBox | Virtual machine environment |
| cURL | HTTP request simulation |
| Netcat | Network connectivity testing |

---

## 6. Project Structure

The expected project directory is:

```text
smart-honeypot/
│
├── app.py
│
├── dashboard.py
│
├── requirements.txt
│
├── README.md
│
├── .gitignore
│
├── templates/
│   └── login.html
│
├── data/
│   └── attacks.csv
│
└── GeoLite2-City.mmdb
```

Additional files may be present depending on the enabled features.

### File Description

| File / Directory | Description |
|---|---|
| app.py | Main Flask honeypot application |
| dashboard.py | Streamlit monitoring dashboard |
| requirements.txt | Python dependencies |
| templates/ | HTML templates |
| login.html | Simulated login interface |
| data/ | Attack log storage |
| attacks.csv | Captured attack records |
| GeoLite2-City.mmdb | Optional geographic IP database |
| .gitignore | Excludes local and sensitive files |

The CSV log and GeoIP database are runtime resources. They do not need to be committed to the public repository.

---

## 7. System Requirements

### Host Machine

- Windows 10 or Windows 11
- Python 3.10 or later
- Oracle VirtualBox
- Minimum 4 GB RAM recommended
- Network connectivity between the host and testing VM

### Testing Machine

- Kali Linux
- cURL
- Netcat
- Network connectivity to the honeypot server

### Python Dependencies

The following packages are used by the project:

```text
Flask
streamlit
pandas
matplotlib
geoip2
```

Install the dependencies using:

```bash
pip install -r requirements.txt
```

---

## 8. Installation and Setup

### Step 1: Download the Repository

Clone the project:

```bash
git clone https://github.com/YOUR-USERNAME/smart-honeypot-attack-monitor.git
```

Navigate into the project directory:

```bash
cd smart-honeypot-attack-monitor
```

Alternatively, users can download the repository as a ZIP file from GitHub and extract it.

### Step 2: Create a Virtual Environment

On Windows Command Prompt:

```cmd
python -m venv venv
```

Activate it:

```cmd
venv\Scripts\activate
```

### Step 3: Install Dependencies

```cmd
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Prepare the Data Directory

Create the data directory if it does not already exist:

```cmd
mkdir data
```

The application should initialize the attack log with its expected headers when configured to do so.

If the application does not automatically initialize the file, create it using the CSV schema expected by the current version of app.py.

### Step 5: Configure GeoIP (Optional)

Download the GeoLite2 City database from MaxMind.

Place the database in the project root:

```text
GeoLite2-City.mmdb
```

The database requires a valid MaxMind account and is subject to its licensing terms.

If geolocation is not configured, the remaining monitoring features can still operate without geographic mapping.

---

## 9. Running the Honeypot

Two terminals are required on the Windows host.

### Terminal 1 — Flask Honeypot Server

Open Command Prompt inside the project directory.

Activate the virtual environment:

```cmd
venv\Scripts\activate
```

Start the Flask server:

```cmd
python app.py
```

Expected output:

```text
* Serving Flask app 'app'
* Running on http://127.0.0.1:5000
* Running on http://HOST-IP:5000
```

The server listens on port 5000.

Keep this terminal running.

### Terminal 2 — Streamlit SOC Dashboard

Open another Command Prompt in the project directory.

Activate the environment:

```cmd
venv\Scripts\activate
```

Start the dashboard:

```cmd
streamlit run dashboard.py
```

Open the address displayed in the terminal, normally:

```text
http://localhost:8501
```

The dashboard reads the attack logs generated by the Flask application.

---

## 10. Connecting Kali Linux

Kali Linux can be used as a separate testing machine inside Oracle VirtualBox.

### Step 1: Configure VirtualBox Networking

Open VirtualBox.

Select the Kali Linux virtual machine.

Navigate to:

Settings → Network → Adapter 1

Choose a network mode that allows the VM to reach the Windows host.

Two possible configurations are:

**Option A: Bridged Adapter**

Both the Windows host and Kali VM connect through the same physical network.

**Option B: Host-Only Adapter**

A private network is created between the Windows host and Kali VM.

For host-only networking, configure the corresponding adapter on both sides.

Do not assume that the Windows Wi-Fi address and the host-only adapter address are interchangeable.

### Step 2: Find the Windows Host IP

On Windows, open Command Prompt:

```cmd
ipconfig
```

Identify the IPv4 address belonging to the network adapter shared with Kali.

### Step 3: Find the Kali IP

Open the Kali terminal:

```bash
ip a
```

Identify the IPv4 address assigned to the active interface.

### Step 4: Test Network Connectivity

From Kali:

```bash
ping WINDOWS_HOST_IP
```

Replace `WINDOWS_HOST_IP` with the actual address of the Windows adapter reachable from Kali.

### Step 5: Check Port 5000

From Kali:

```bash
nc -zv WINDOWS_HOST_IP 5000
```

A successful connection indicates that the honeypot port is reachable.

If the connection fails, check the VirtualBox network configuration, Flask server status, and Windows Firewall inbound rules.

### Step 6: Open the Honeypot

From the Kali browser, visit:

```text
http://WINDOWS_HOST_IP:5000
```

The simulated login page should appear.

---

## 11. Attack Simulation and Testing

All demonstrations must be performed against the locally owned honeypot server or another explicitly authorized laboratory environment.

Open a Kali Linux terminal for the following simulations.

Replace `WINDOWS_HOST_IP` with the reachable Windows host address.

### Test 1: Basic HTTP Connectivity

```bash
curl -i http://WINDOWS_HOST_IP:5000/
```

Purpose:

Checks whether the honeypot web application responds to HTTP requests.

Expected result:

The simulated login page or its HTML response should be returned.

### Test 2: Simulated Login Attempt

```bash
curl -X POST http://WINDOWS_HOST_IP:5000/ \
-d "username=admin&password=TestPassword123"
```

Purpose:

Submits dummy credentials to the simulated login endpoint.

Expected result:

The application returns its configured login response and records the interaction.

### Test 3: Repeated Login Attempts

```bash
for i in {1..10}; do
  curl -s -X POST http://WINDOWS_HOST_IP:5000/ \
  -d "username=admin&password=TestPass$i"
done
```

Purpose:

Generates repeated login interactions for testing monitoring and frequency-based detection.

Expected result:

Multiple entries should appear in the attack log.

### Test 4: SQL Injection String Simulation

```bash
curl -X POST http://WINDOWS_HOST_IP:5000/ \
-d "username=admin' OR '1'='1&password=dummy"
```

Purpose:

Submits a commonly used SQL injection test string to observe how the honeypot records suspicious input.

Expected result:

The submitted value should be recorded as an interaction. This test does not establish that SQL injection is exploitable.

### Test 5: Cross-Site Scripting String Simulation

```bash
curl -X POST http://WINDOWS_HOST_IP:5000/ \
-d-urlencode "username=<script>alert('test')</script>" \
-d "password=dummy"
```

Purpose:

Tests whether the honeypot captures a script-like input string.

Expected result:

The submitted input should appear in the corresponding log field if request handling and logging are configured correctly.

### Test 6: Network Port Verification

```bash
nc -zv WINDOWS_HOST_IP 5000
```

Purpose:

Checks whether the Flask service is accessible from the Kali testing environment.

Expected result:

A successful TCP connection to port 5000.

### Test 7: File Upload Simulation

If the optional `/upload` endpoint is implemented and enabled, create a harmless test file in Kali:

```bash
echo "This is a harmless honeypot test file." > test.txt
```

Submit it:

```bash
curl -X POST http://WINDOWS_HOST_IP:5000/upload \
-F "file=@test.txt"
```

Purpose:

Tests the application's file-upload monitoring functionality.

Expected result:

The application should record the upload if the endpoint is configured to process and log it.

Note: The `/upload` route is not part of Flask's default functionality. It must exist in app.py before this test can work.

### Test 8: Verify Attack Logs

On Windows, open the project directory.

Navigate to:

```text
data/attacks.csv
```

Open the CSV file using Excel or a text editor.

Check the recorded information, including:

- Timestamp
- IP Address
- Username
- Password/File
- User-Agent
- Attack Type, if supported by the current version

The exact columns depend on the logging configuration.

---

## 12. SOC Dashboard

The Streamlit dashboard provides a visual representation of captured attack activity.

Available dashboard sections include:

**Attack Statistics**

Displays total interactions, unique source IP addresses, and attack-type counts.

**Live Attack Feed**

Shows recent recorded events.

**Threat Detection**

Identifies repeated activity based on configured attempt thresholds.

**Risk Distribution**

Displays the distribution of assigned risk classifications.

**Uploaded File Analysis**

Shows file-type statistics for monitored uploads or file-related log entries.

**Top Attacker IPs**

Displays IP addresses associated with the highest number of recorded interactions.

**Most Targeted Usernames**

Shows usernames appearing most frequently in the collected records.

**Attack Timeline**

Visualizes recorded events according to their timestamps.

**Attacker Location Map**

Displays geographic locations when valid public IP information can be resolved using the GeoIP database.

Private, loopback, and certain reserved IP addresses generally cannot be mapped to a public geographic location.

---

## 13. Understanding Attack Logs

The honeypot stores collected interactions in CSV format.

Example of illustrative test data:

| Timestamp | IP Address | Username | Password/File |
|---|---|---|---|
| 2026-01-01 10:00 | 192.0.2.10 | admin | Test123 |
| 2026-01-01 10:01 | 192.0.2.10 | root | dummy |
| 2026-01-01 10:03 | 192.0.2.20 | user | test.txt |

The IP addresses above are documentation-only examples.

The log file serves as the primary data source for dashboard analysis.

---

## 14. Geolocation Configuration

The project optionally uses the MaxMind GeoLite2 City database.

The database maps eligible public IP addresses to approximate geographic information.

Geolocation is not guaranteed for every event.

Reasons for missing geographic information include:

- Private network addresses.
- Localhost addresses.
- Reserved IP ranges.
- Missing database records.
- Database configuration errors.

The location shown should be interpreted as an approximate network location rather than the attacker's verified physical location.

---

## 15. Troubleshooting

| Problem | Possible Cause | Suggested Solution |
|---|---|---|
| Flask server does not start | Missing dependencies | Install requirements |
| Port 5000 unavailable | Another process uses the port | Check running processes |
| Kali cannot connect | Incorrect network mode | Check VirtualBox adapters |
| Connection refused | Flask server stopped | Start app.py |
| No attack records | Incorrect endpoint or logging issue | Verify request route and CSV path |
| Dashboard crashes | Missing or empty CSV | Initialize CSV with expected headers |
| KeyError in dashboard | CSV column mismatch | Match dashboard column names with CSV headers |
| No map locations | Private IP addresses | Test with suitable public IP data |
| Upload fails | Upload route unavailable | Verify the `/upload` implementation |

---

## 16. Security Considerations

This project is intended for controlled cybersecurity research and educational demonstrations.

Important precautions:

- Deploy the honeypot only in an authorized environment.
- Do not expose the development Flask server directly to the public internet.
- Do not use real passwords or confidential credentials during demonstrations.
- Do not commit captured credentials, attack logs, or private datasets to GitHub.
- Treat uploaded files as untrusted input.
- Avoid executing uploaded files.
- Restrict network access to the laboratory environment.
- Use appropriate firewall rules.

The Flask development server is intended for local testing, not production deployment.

---

## 17. Limitations

The current prototype has several limitations:

- The application uses a lightweight Flask architecture.
- Risk classification is based on predefined rules rather than a trained AI model.
- Geolocation depends on the availability and accuracy of the external GeoIP database.
- CSV storage is suitable for small-scale demonstrations but is not designed for large-scale concurrent deployments.
- Attacker identification is based on observable network and request information, which may be affected by proxies, NAT, or VPNs.
- The current monitoring capabilities depend on the endpoints implemented in the Flask application.

---

## 18. Future Enhancements

Potential extensions include:

1. AI-assisted attacker behavior classification.
2. Psychological deception mechanisms that simulate successful compromise.
3. Dynamic generation of deceptive credentials and database records.
4. Fake API key and credential reuse monitoring.
5. Behavioral fingerprinting of repeated interactions.
6. Adaptive deception based on attacker activity.
7. Multi-layer simulated enterprise environments.
8. Database-backed attack storage.
9. Real-time alert notifications.
10. Integration with SIEM and enterprise SOC platforms.
11. Distributed honeypot deployment.
12. Automated attack sequence visualization.

These are proposed extensions and should not be interpreted as implemented features of the current prototype.

---

## 19. Contributing

Contributions, improvements, and suggestions are welcome.

To contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Make the required changes.
4. Test your implementation.
5. Submit a pull request describing the changes.

Please avoid submitting real credentials, private attack logs, or sensitive information.

---


## Author and Project Information

**Project:** Smart Honeypot — Attack Monitoring & Threat Intelligence Dashboard

**Category:** Cybersecurity / Network Security / Cyber Deception

**Primary Purpose:** Educational security research, controlled attack simulation, and threat monitoring.

**Repository:** https://github.com/YOUR-USERNAME/smart-honeypot-attack-monitor
