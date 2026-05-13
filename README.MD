# Network Reconnaissance & Threat Detection System
## Integrated Nmap & Splunk Security Monitoring Pipeline

---

## 1. Introduction
In modern Enterprise Security Architecture, continuous network visibility and immediate attack-surface discovery are critical components of proactive defense. Security operations teams must quickly recognize unauthorized configuration shifts, unexpected live hosts, or exposed high-risk services before external adversaries exploit them. 

This project demonstrates a production-grade security engineering workflow: executing advanced network reconnaissance via **Nmap**, establishing a structured data pipeline into **Splunk Enterprise**, and engineering custom search behaviors to parse, monitor, and audit infrastructure state changes over time.

---

## 2. Project Objectives
* **Automated Reconnaissance:** Map target network subnets to enumerate live hosts, active network interfaces, and exposed transport-layer ports.
* **Structured Log Extraction:** Export disparate network state indicators into standardized XML machine-readable formats.
* **Data Ingestion Pipeline:** Architect an ingestion pathway into a local Splunk SIEM deployment with explicit source-typing and index segmentation.
* **Security Analytics & Auditing:** Construct Search Processing Language (SPL) queries to parse service variations, detect unmapped hosts, and surface potential attack vectors.

---

## 3. Technology Stack & Lab Infrastructure
* **Network Scanner:** Nmap 7.95 (Deployed on a Kali Linux instance)
* **SIEM Platform:** Splunk Enterprise (Hosted locally on macOS architecture)
* **Hypervisor / Virtual Environment:** VMware Fusion
* **Target Network:** Isolated virtual private host-only subnet (Simulating a enterprise zone)
* **Log Structures:** Structured XML payloads converted to custom Splunk source types (`sourcetype=Nmap_logs`)

---

## 4. Methodology & Engineering Lifecycle

### 4.1 Automated Reconnaissance Execution
A series of targeted scans were structured on the Kali Linux platform to build a comprehensive asset inventory of the local environment.

#### Phase 1: Subnet Host Discovery (Ping Scan)
To identify active endpoints across the designated network space without triggering defensive rate-limiting or heavy alerting, an initial ping scan was executed:
```bash
nmap -sn 192.168.1.95/24
```
![Nmap Host Discovery](./images/nmap-host-discovery.png)

#### Phase 2: Target Port Range Analysis
Following host identification, an optimized port probe was directed at a target endpoint to verify top-tier entry channels:
```bash
nmap -p 1-1000 192.168.1.95
```
![Nmap Port Range Scan](./images/nmap-port-range-scan.png)

#### Phase 3: Comprehensive Service/OS Enumeration & Structured Export
To gather deep diagnostic markers—including application version strings, device characteristics, and underlying operating systems—an aggressive, version-detecting scan was formatted and printed to a structured XML document for platform ingestion:
```bash
nmap -sV -O -A -oX nmap_results.xml 192.168.1.95/24
```

### 4.2 Cross-Platform Data Pipeline Integration
To transition raw forensic telemetry out of the testing sandbox, a shared filesystem mount was established within VMware Fusion between the Kali Linux guest OS and the macOS host system. This setup routed the generated `nmap_results.xml` directly into a staging directory for ingestion.

![macOS File Transfer Pipeline](./images/macos-file-transfer.png)

### 4.3 Data Ingestion & Index Engineering
1. **Access Control:** Logged into the Splunk Enterprise Web Interface (`http://localhost:8000`).
2. **Ingestion Workflow:** Navigated through **Settings** → **Add Data** → **Upload**.
3. **Parsing Rules:** Uploaded the extracted `nmap_results.xml` data asset, mapping it to a dedicated index (`nmap_index`) and declaring a distinct source type constraint (`sourcetype = Nmap_logs`) to bypass raw text field truncation.

![Splunk XML Ingestion Verification](./images/splunk-xml-ingestion.png)

---

## 5. Security Analytics & SPL Query Architecture

Once indexed, Search Processing Language (SPL) expressions were developed to convert raw XML strings into actionable security fields.

### Query 1: Open Service Port Mapping
This query parses and extracts nested event blocks containing confirmed `"open"` port criteria to isolate reachable services on the network asset:
```spl
source="nmap_results.xml" host="Jekson-PC.local" index="nmap_" "open"
```
![Splunk Open Port Processing](./images/splunk-event-details.png)

### Query 2: Fingerprinting Service Component & Protocol Varieties
This logic extracts and categorizes operational banners, such as web service daemons (`http`), Universal Plug and Play frameworks (`upnp`), or virtual machine network protocols (`vce`), helping security teams assess vulnerable open software banners:
```spl
index="nmap_index" sourcetype="Nmap_logs" "portprotocol"

| table host, portid, service_name, product, version
```
![Splunk Service Banner Extraction](./images/splunk-service-detection.png)

---

## 6. Project Results & Key Takeaways
* **Asset Discovery Verification:** Successfully established a rapid, reproducible framework for auditing and indexing subnets to capture rogue hardware devices.
* **Attack Surface Reduction:** Discovered exposed software frameworks (including active `http` engines and `gRPC` listeners) that could act as exploitation pathways if left unpatched.
* **Centralized Data Aggregation:** Demonstrated a clean transition from short-lived terminal outputs to a structured, persistent security log repository within a SIEM environment.

---

## 7. Strategic Security Recommendations
* **Automated Scan Scheduling:** Move away from manual script execution by scheduling Nmap tasks as daily cron jobs that auto-forward outputs to a monitoring directory.
* **Continuous Configuration Auditing:** Implement automated daily lookup alerts in Splunk to flag instances where the day's active port count exceeds historical baselines (`| inputlookup baseline_network`).
* **Vulnerability Context Enrichment:** Pair raw port discovery data with active vulnerability scanners (e.g., OpenVAS or Nessus) to overlay known CVE data directly onto open service banners.
