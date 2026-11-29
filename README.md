# Lab 6 – Metasploit Port Scanning

## 1. Introduction

This lab focuses on using the Metasploit Framework to perform TCP SYN port scanning. The purpose is to identify open TCP ports on a target host and compare the results with Nmap scanning.

## 2. Tools Used

- **Operating System:** Kali Linux
- **Tool:** Metasploit Framework v6.5.3-dev
- **Target:** scanme.nmap.org
- **Scanning Method:** TCP SYN Port Scan

## 3. Procedure

### Step 1: Open Metasploit

The Metasploit Framework was launched using the following command:

```bash
msfconsole
```

**Observation:**
- Metasploit Framework was successfully launched.
- Version 6.5.3-dev was displayed.
- The Metasploit command prompt was ready.

![Metasploit Console](10-metasploit-console.png)

### Step 2: Search Portscan Modules

The available port scanning modules were searched using the following command:

```bash
search portscan
```

**Observation:**
- Metasploit displayed several port scanning modules.
- The TCP SYN Port Scanner was found.
- The module was listed as `auxiliary/scanner/portscan/syn`.

![Search Portscan](/11-metasploit-portscan-search.png)

### Step 3: Choose SYN Port Scanning

The TCP SYN Port Scanner module was selected from the available Metasploit modules.
The SYN scan is a stealthy scanning technique used to identify open TCP ports on a target host.

- The TCP SYN Port Scanner module was successfully selected.
- The module path was `auxiliary/scanner/portscan/syn`.

![SYN Port Scanner Module](12-metasploit-syn-module.png)

### Step 4: Set Target IP Address

The target IP address was configured using the `RHOSTS` option.

### Step 5: Set the Target Port

The target port range was configured using the `PORTS` option.

### Step 6: Set the Number of Threads

The number of threads was configured to 20 using the `THREADS` option.

**Observation:**
- The target IP address was configured.
- The port range was set to 1–1000.
- The number of threads was set to 20.

![Metasploit Configuration](13-metasploit-configuration.png)

### Step 7: Run SYN Port Scanning

The SYN port scanning module was executed using the following command:

```bash
run
```

**Observation:**
- The scan was completed successfully.
- Metasploit scanned one host.
- However, port 8000 was not displayed as an open port in the scan output.

![Metasploit SYN Scan Result](14-metasploit-syn-scan.png)

### 4. Comparison Between Nmap and Metasploit

The scanning results from Nmap and Metasploit were different.

- Nmap successfully detected port `8000/tcp` as open.
- Metasploit completed the SYN port scan but did not display port 8000 as open.

**Result:** The results were not the same because Nmap detected an open port, while Metasploit did not report any open ports in its output.
