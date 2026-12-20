# Network Reconnaissance & Security Assessment Lab

## Project Overview

This project demonstrates practical network reconnaissance and security assessment using **Nmap** in a controlled virtual lab environment.

The objective is to identify reachable hosts, discover open and filtered TCP ports, detect running services and versions, examine HTTP responses, and evaluate the limitations of operating system detection.

All scans were performed using VirtualBox Kali Linux against a Kali Linux instance running in WSL.

## Objectives

- Perform host discovery.
- Identify open and filtered TCP ports.
- Conduct a full TCP port scan.
- Detect service names and versions.
- Use Nmap default scripts to collect HTTP information.
- Attempt operating system detection.
- Interpret scan results and document security observations.

## Lab Environment

| Component | Details |
|---|---|
| Scanner | Kali Linux (VirtualBox) |
| Target | Kali Linux (WSL) |
| Scanner IP | 10.0.2.16 |
| Target IP | 172.20.61.64 |
| Network Tool | Nmap 7.99 |
| Service Testing | Python HTTP Server |
| Target Service Port | TCP 8000 |

**Target HTTP Server Command:**

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

**Lab note:** The scanner and target operate in separate virtualized networking environments. This may influence host discovery, port visibility, and OS fingerprinting results.

## Network Topology

```text
VirtualBox Kali Linux
Scanner: 10.0.2.16
        |
        | Scan traffic
        v
WSL Kali Linux
Target: 172.20.61.64
        |
        v
Python HTTP Server
TCP Port: 8000
```

*Note: This diagram shows the logical scanning relationship, not a direct physical network connection.*

## Methodology and Scan Results

### 1. Host Discovery

**Command:**

```bash
sudo nmap -sn 172.20.61.64
```

**Purpose:**

Checks whether the target host is reachable without performing a port scan.

**Result:**

- Nmap successfully detected the target host as up.

**Evidence:** `scans/host_discovery.txt`

### 2. Selected TCP Port Scan

**Command:**

```bash
sudo nmap -sS -p 22,53,80,443,3306,8000,8080 172.20.61.64
```

**Purpose:**

Performs a TCP SYN scan against seven selected ports.

**Results:**

Before starting the HTTP server, all seven selected ports were reported as filtered.

After starting the Python HTTP server on TCP port 8000:

- TCP 8000: Open
- Other selected ports: Filtered

**Interpretation:**

The change in port 8000 status demonstrated how an active network service can be detected through Nmap scanning.

**Evidence:** `scans/selected_ports_scan.txt`

### 3. Full TCP Port Scan

**Command:**

```bash
sudo nmap -sS -p- 172.20.61.64
```

**Purpose:**

Scans all 65,535 TCP ports to identify accessible services.

**Results:**

| Finding | Result |
|---|---:|
| Total TCP ports scanned | 65,535 |
| Open ports | 1 |
| Filtered ports | 65,534 |
| Closed ports | 0 |

**Identified open port:**

| Port | State | Service |
|---|---|---|
| 8000/tcp | Open | HTTP |

**Interpretation:**

Only TCP port 8000 returned a response indicating an open service. The remaining ports were classified as filtered because Nmap received no definitive response.

Filtered ports should not be interpreted as confirmed closed ports.

**Evidence:** `scans/full_tcp_scan.txt`

### 4. Service and Version Detection

**Command:**

```bash
sudo nmap -sV -p 8000 172.20.61.64
```

**Purpose:**

Attempts to identify the service and version running on an open port.

**Results:**

| Attribute | Detection |
|---|---|
| Port | 8000/tcp |
| State | Open |
| Service | HTTP |
| Server | SimpleHTTPServer 0.6 |
| Python Version | 3.13.12 |

**Interpretation:**

Nmap successfully identified the Python HTTP server running on TCP port 8000.

**Evidence:** `scans/service_detection.txt`

### 5. Default Script Scanning

**Command:**

```bash
sudo nmap -sC -p 8000 172.20.61.64
```

**Purpose:**

Runs Nmap's default script set against the specified port to collect additional service information.

**Result:**

```text
8000/tcp open http-alt
|_http-title: Directory listing for /
```

**Interpretation:**

The HTTP script identified a directory listing as the page title returned by the Python HTTP server.

**Evidence:** `scans/default_script_scan.txt`

### 6. Operating System Detection

**Command:**

```bash
sudo nmap -O 172.20.61.64
```

**Purpose:**

Attempts to identify the target operating system through TCP/IP stack fingerprinting.

**Result:**

Nmap generated several possible device and operating system guesses but warned that the results might be unreliable.

The scan could not identify at least one open and one closed TCP port, limiting fingerprinting accuracy.

**Interpretation:**

Operating system identification was inconclusive. No specific operating system identification is claimed from this scan.

**Evidence:** `scans/os_detection.txt`

## Key Findings

1. The target host was detected as up by the VirtualBox Kali scanner.
2. TCP port 8000 was identified as open.
3. The Python HTTP server was successfully detected.
4. Nmap identified the HTTP page title as a directory listing.
5. The full TCP scan classified 65,534 ports as filtered.
6. Operating system detection was inconclusive.

## Security Observations

- Exposed HTTP services should be reviewed to ensure they provide only intended information.
- Directory listings can reveal filenames and directory contents to remote users.
- Services should be restricted to trusted interfaces and networks where appropriate.
- Firewall rules should be reviewed to control unnecessary network exposure.
- Service and version information can help administrators identify software requiring security updates.

**Note:** These are general security observations. This lab did not establish that the target was vulnerable or compromised.


## Scan Evidence and Screenshots

The following screenshots provide visual evidence of the Nmap scans performed during this lab.

### 1. Host Discovery
![Host Discovery](screenshots/host_discovery.png)

### 2. Selected TCP Port Scan
![Selected TCP Port Scan](screenshots/selected_ports_scan.png)

### 3. Full TCP Port Scan
![Full TCP Port Scan](screenshots/full_tcp_scan.png)

### 4. Service and Version Detection
![Service Detection](screenshots/service_detection.png)

### 5. Default Script Scan
![Default Script Scan](screenshots/default_script_scan.png)

### 6. Operating System Detection
![OS Detection](screenshots/os_detection.png.

## Project Structure

```text
nmap-network-scanning/
├── README.md
├── scans/
│   ├── host_discovery.txt
│   ├── selected_ports_scan.txt
│   ├── full_tcp_scan.txt
│   ├── service_detection.txt
│   ├── default_script_scan.txt
│   └── os_detection.txt
└── screenshots/
        ├── default_script_scan.png
        ├── full_tcp_scan.png
        ├── host_discovery.png
        ├── os_detection.png
        ├── selected_ports_scan.png
        └── service_detection.png
```

## Tools and Technologies

- Kali Linux
- Nmap 7.99
- VirtualBox
- Windows Subsystem for Linux (WSL)
- Python 3.13.12
- Linux terminal

## Learning Outcomes

Through this project, I gained practical experience in:

- Network host discovery.
- TCP SYN port scanning.
- Full TCP port enumeration.
- Service and version detection.
- Nmap scripting basics.
- Operating system fingerprinting.
- Interpreting open and filtered port states.
- Documenting network assessment results.

## Future Improvements

- Perform UDP scanning.
- Explore additional Nmap scripts.
- Capture and analyze scan traffic using Wireshark.
- Compare firewall filtering behavior.
- Test against additional controlled lab machines.
- Improve network exposure assessment and reporting.

## Ethical Considerations

All scanning activities were conducted against a controlled lab target for educational purposes.

Network scanning should only be performed on systems for which permission has been granted.

---

**Author:** Zubair Hassan

**Project:** Network Reconnaissance & Security Assessment Lab

**Focus Area:** Network Security, Monitoring & Auditing
