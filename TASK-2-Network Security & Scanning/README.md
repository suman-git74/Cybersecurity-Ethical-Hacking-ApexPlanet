# Task 2: Network Security & Scanning

**Internship:** Cybersecurity & Ethical Hacking — ApexPlanet Software Pvt. Ltd.  
**Lab Environment:** Kali Linux (Scanner/Analyst) & Metasploitable2 (`192.168.56.3`)

---

## Objective
Conduct passive and active reconnaissance, perform port and service enumeration, run vulnerability assessments, analyze captured network packets, and configure basic host firewall rules in an isolated lab environment.

---

## Steps Completed

### 1. Reconnaissance
* **Passive Reconnaissance:** Ran `whois` and `nslookup` queries (`lookup_whois.txt`), tested search dorks, and practiced Shodan filter queries without touching the target directly.
* **Active Reconnaissance:** Identified active hosts on the lab subnet using a ping sweep (`nmap -sn`) and checked service banners on open ports.

### 2. Port & Service Scanning (Nmap)
* Executed TCP SYN scans (`-sS`), service version detection (`-sV`), OS detection (`-O`), and UDP scans (`-sU`) against the target environment.
* Saved scan reports and outputs (`nmap.txt`, `nmap_tcp_sv_os.txt`, `nmap_connect_os.txt`, `nmap_udp.txt`, `nmap_udp1.txt`).

### 3. Vulnerability Scanning (Nessus Essentials)
* Scanned target host `192.168.56.3` in Nessus Essentials and reviewed findings across **Critical**, **High**, **Medium**, and **Low** severity levels.
* Saved exported scan reports (PDF/HTML) for reference.

### 4. Packet Analysis (Wireshark)
* Captured and analyzed network traffic (`eth0.pcapng`, `eth2 scan.pcapng`, `ftp.pcapng`, `http.pcapng`).
* Used display filters to inspect protocols and traffic behavior (such as HTTP, FTP, DNS, and scan/flood traffic).

### 5. Firewall Basics (`iptables`)
* Configured `iptables` rules on the target host to allow selected ports (such as TCP `22` and `80`) and drop others (such as TCP `21` and `23`).
* Confirmed via Nmap scanning that dropped ports appeared as **`filtered`** while allowed ports remained accessible.

---

## Key Risks & Mitigations
* **Unencrypted / Legacy Services:** Avoid plaintext protocols like FTP (port 21) and Telnet (port 23) where possible; use encrypted alternatives such as SFTP/FTPS and SSH.
* **Unnecessary Open Ports:** Close unused services and restrict network access using host/network firewall rules.
* **Outdated & Vulnerable Software:** Patch operating systems and services regularly and address Critical/High vulnerabilities promptly.

---

## Repository Contents
* Nmap scan files (`nmap.txt`, `nmap_tcp_sv_os.txt`, `nmap_connect_os.txt`, `nmap_udp.txt`, `nmap_udp1.txt`)
* Reconnaissance output (`lookup_whois.txt`)
* Nessus scan reports (PDF/HTML)
* Wireshark packet captures (`.pcapng`)
* Screenshots and walkthrough video (`WEEK 2.mp4`)