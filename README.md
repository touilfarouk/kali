# 🖥️ Local Network Discovery & Windows Inventory

<p align="center">
  <strong>Network Reconnaissance • Windows Enumeration • Asset Discovery</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2011-blue?logo=windows" alt="Windows 11">
  <img src="https://img.shields.io/badge/Environment-Kali%20Linux-purple?logo=kalilinux" alt="Kali Linux">
  <img src="https://img.shields.io/badge/WSL2-Enabled-blue?logo=linux" alt="WSL2">
  <img src="https://img.shields.io/badge/Nmap-7.99-red?logo=linux" alt="Nmap">
  <img src="https://img.shields.io/badge/Status-In%20Progress-orange" alt="In Progress">
</p>

---

## 📌 Project Overview

This project documents a practical network reconnaissance and Windows asset discovery exercise using **Kali Linux running inside WSL2 on Windows 11**.

The objective is to discover, identify, and inventory approximately **70 Windows computers** connected to a local network.

The investigation combines network discovery, port scanning, service identification, NetBIOS enumeration, SMB analysis, and operating system fingerprinting.

The ultimate goal is to produce a structured inventory of network devices and identify Windows machines, including potentially legacy systems such as Windows 7.

> **Authorization:** All reconnaissance activities must be performed exclusively on networks and devices for which explicit authorization has been granted.

## 🎯 Project Objectives

Build a network inventory containing the following information:

| Attribute | Description |
|---|---|
| IP Address | Device IPv4 address |
| MAC Address | Physical network address |
| Manufacturer | Network adapter vendor |
| Hostname | Computer name |
| Operating System | Windows version / OS fingerprint |
| Open Ports | Exposed TCP services |
| SMB Availability | SMB service status |
| SMB Signing | SMB security configuration |
| Domain / Workgroup | Windows network membership |
| Device Classification | Windows PC, server, gateway, etc. |

## 🧰 Technology Stack

### Operating Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 11 |
| Virtual Environment | WSL2 |
| Linux Distribution | Kali Linux |
| Network Interface | eth0 |
| Network Mode | WSL2 NAT |
| Target Network | `192.168.100.0/24` |

### Reconnaissance Tools

| Tool | Version | Purpose |
|---|---|---|
| Nmap | 7.99 | Network discovery and port scanning |
| Netdiscover | 0.21 | ARP-based network discovery |
| ARP Scan | 1.10.0 | MAC address and vendor discovery |
| NetExec | 1.5.1 | SMB enumeration |
| Nbtscan | Installed | NetBIOS hostname discovery |
| SMBClient | 4.24.6 | SMB connectivity and enumeration |

---

## 📁 Project Structure

The following structure is recommended for organizing the investigation:

```text
network-discovery/
│
├── README.md
│
├── scans/
│   ├── discovery/
│   │   ├── network_discovery.nmap
│   │   ├── network_discovery.gnmap
│   │   └── network_discovery.xml
│   │
│   ├── services/
│   │   ├── windows_services.nmap
│   │   ├── windows_services.gnmap
│   │   └── windows_services.xml
│   │
│   └── candidates/
│       ├── windows_candidates_all.nmap
│       ├── windows_candidates_all.gnmap
│       └── windows_candidates_all.xml
│
├── inventory/
│   ├── devices.csv
│   ├── windows_hosts.csv
│   └── network_inventory.xlsx
│
└── documentation/
    └── technical-notes.md
```

---

# 🔎 1. Environment Configuration

## 1.1 Kali Linux Network Configuration

Check the Linux network interfaces and routing table.

```bash
ip -br addr
ip route
```

**Observed configuration:**

| Component | Value |
|---|---|
| Kali IP | `172.22.175.164` |
| Interface | `eth0` |
| WSL Gateway | `172.22.160.1` |
| WSL Subnet | `172.22.160.0/20` |
| Target LAN | `192.168.100.0/24` |

## 1.2 Windows Network Configuration

Run the following commands in Windows PowerShell:

```powershell
ipconfig
wsl --version
wsl --list --verbose
```

**Observed configuration:**

| Component | Value |
|---|---|
| Ethernet IPv4 | `192.168.100.183` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.100.1` |
| WSL Package Version | `3.0.5.0` |
| Kali Distribution | WSL2 |

> **Note:** Windows PowerShell commands and Kali Linux commands are executed in different environments.

---

# 📦 2. Install Required Tools

Update Kali and install the reconnaissance toolkit.

```bash
sudo apt update

sudo apt install -y \
    nmap \
    netdiscover \
    arp-scan \
    netexec \
    nbtscan \
    smbclient
```

### Verify Installation

```bash
nmap --version
netdiscover -h
arp-scan --version
nxc --version
nbtscan -h
smbclient --version
```

---

# 🌐 3. Network Connectivity Verification

Before performing reconnaissance, verify connectivity between Kali, Windows, and the network gateway.

### Test Gateway

```bash
ping -c 4 192.168.100.1
```

### Test Windows Host

```bash
ping -c 4 192.168.100.183
```

### Inspect Routing

```bash
ip route get 192.168.100.1
```

### Test SMB Port Connectivity

```bash
nc -zv 192.168.100.1 445
```

### Observed Results

| Test | Result |
|---|---|
| Gateway ICMP | Successful |
| Windows host ICMP | Successful |
| Packet loss | 0% |
| Gateway TCP/445 | Connection refused |
| LAN connectivity | Verified |

**Conclusion:** Kali Linux running under WSL2 can communicate with the physical LAN through its NAT networking configuration.

No WSL networking modification was required for the IP-based scans completed so far.

---

# 🔍 4. Network Device Discovery

The first reconnaissance phase identifies active devices on the target subnet.

### Basic Host Discovery

```bash
sudo nmap -sn 192.168.100.0/24
```

### Save Discovery Results

```bash
sudo nmap -sn 192.168.100.0/24 -oA scans/network_discovery
```

### Discovery Using ICMP and TCP Probes

```bash
sudo nmap -sn -PE -PS445,3389 \
    192.168.100.0/24 \
    -oA scans/network_discovery
```

**Parameters:**

| Option | Description |
|---|---|
| `-sn` | Host discovery without port scanning |
| `-PE` | ICMP echo discovery |
| `-PS445,3389` | TCP SYN discovery probes |
| `-oA` | Save results in multiple formats |

### Observed Results

<details>
<summary><strong>Discovery Summary</strong></summary>

- Total discovered hosts: **23**
- Scan duration: **24.64 seconds**
- Target subnet: `192.168.100.0/24`

The individual IP addresses were not recorded in the initial notes and should be extracted from the original Nmap output.

</details>

---

# 🖧 5. MAC Address & Manufacturer Discovery

Identify network devices using their MAC addresses and vendor information.

### Identify Network Interface

```bash
ip -br addr
```

### ARP Scan

```bash
sudo arp-scan --interface=eth0 192.168.100.0/24
```

### Alternative: Netdiscover

```bash
sudo netdiscover -i eth0 -r 192.168.100.0/24
```

### Passive Discovery

```bash
sudo netdiscover -i eth0 -p
```

**Important WSL2 limitation:**

The current Kali environment uses NAT:

- Kali interface: `172.22.175.164`
- Physical LAN: `192.168.100.0/24`

ARP operates within the local Layer 2 network. Consequently, ARP discovery on the WSL virtual interface cannot generally reveal the MAC addresses of physical LAN devices across the NAT boundary.

For reliable physical LAN MAC discovery, perform the ARP scan from a machine directly connected to the LAN, or use another authorized Layer 2 discovery method.

---

# 🏷️ 6. Windows Hostname Discovery

NetBIOS can reveal computer names and workgroup information from devices that expose the relevant services.

### Scan the Target Subnet

```bash
sudo nbtscan -r 192.168.100.0/24
```

### Verbose Enumeration

```bash
sudo nbtscan -v 192.168.100.0/24
```

Potential information:

- Computer names
- Workgroup names
- NetBIOS name information
- Windows network identification

Not every Windows computer will respond to NetBIOS queries.

---

# 🪟 7. Windows Operating System Fingerprinting

Nmap provides operating system fingerprinting based on network stack responses.

```bash
sudo nmap -O --osscan-guess \
    -p 135,139,445 \
    192.168.100.0/24 \
    -oA scans/windows_os
```

### Common Windows Ports

| Port | Protocol / Service | Purpose |
|---|---|---|
| 135 | MSRPC | Microsoft RPC |
| 137 | NetBIOS Name | NetBIOS name service |
| 139 | NetBIOS Session | NetBIOS session service |
| 445 | SMB | Windows file sharing |
| 3389 | RDP | Remote Desktop |

**Important:** OS fingerprinting is an estimation, not definitive proof of an operating system. Additional evidence from SMB and other authorized inventory sources is necessary to confidently identify legacy Windows versions.

---

# 🔐 8. Windows Service Discovery

Identify exposed Windows services across the subnet.

### Service Version Detection

```bash
sudo nmap -sV \
    -p 135,139,445,3389 \
    192.168.100.0/24 \
    -oA scans/windows_services
```

### Scan Results

**20 hosts responded to the service scan.**

Two machines were identified as particularly interesting candidates:

| IP Address | 135 | 139 | 445 | 3389 |
|---|---|---|---|---|
| `192.168.100.183` | Open | Open | Open | Filtered |
| `192.168.100.247` | Open | Filtered | Open | Filtered |

### Technical Observations

**Host: `192.168.100.183`**

- Identified as the Windows host running the reconnaissance environment.
- RPC available.
- NetBIOS session service available.
- SMB available.
- RDP filtered.

**Host: `192.168.100.247`**

- Potential Windows machine.
- RPC available.
- SMB available.
- NetBIOS session service filtered.
- RDP filtered.

Other devices may also be Windows computers, even if the selected ports are closed or filtered.

---

# 📂 9. SMB Enumeration with NetExec

SMB enumeration helps identify Windows hosts and retrieve available server information.

### Enumerate the Subnet

```bash
nxc smb 192.168.100.0/24
```

### Investigate an Interesting Host

```bash
nxc smb 192.168.100.247
```

Potential information includes:

- Hostname
- Operating system information
- Domain or workgroup
- SMB signing configuration
- SMB protocol information

Use authenticated enumeration only with explicitly authorized credentials.

---

# 🔬 10. Full Subnet Windows Port Assessment

A normal discovery scan may miss devices that do not respond to ICMP or the selected discovery probes.

To assess every address in the subnet for the selected Windows ports:

```bash
sudo nmap -n -Pn \
    -p 135,139,445,3389 \
    --open \
    192.168.100.0/24 \
    -oA scans/windows_candidates_all
```

### Parameters

| Option | Description |
|---|---|
| `-n` | Disable DNS resolution |
| `-Pn` | Skip host discovery |
| `-p` | Specify TCP ports |
| `--open` | Display hosts with open ports |
| `-oA` | Save all output formats |

This helps identify potential Windows machines that may have been missed during the initial host discovery phase.

---

# 💾 11. Scan Results & Evidence Management

Nmap's `-oA` option generates three output formats.

| Extension | Format | Usage |
|---|---|---|
| `.nmap` | Human-readable | Manual analysis |
| `.gnmap` | Grepable | Command-line processing |
| `.xml` | XML | Automated processing and reporting |

### Generated Files

**Network Discovery**

```text
network_discovery.nmap
network_discovery.gnmap
network_discovery.xml
```

**Windows Services**

```text
windows_services.nmap
windows_services.gnmap
windows_services.xml
```

**Windows Candidates**

```text
windows_candidates_all.nmap
windows_candidates_all.gnmap
windows_candidates_all.xml
```

### List Scan Files

```bash
ls -lh scans/
```

### Read Discovery Results

```bash
less scans/network_discovery.nmap
```

### Read Service Results

```bash
less scans/windows_services.nmap
```

### Extract Hosts with Open SMB

```bash
grep -E '445/open' scans/windows_services.gnmap
```

Preserve the original XML files as evidence for subsequent automated processing and reporting.

---

# 📊 12. Project Progress

| Investigation Phase | Status |
|---|---|
| Kali / WSL2 environment setup | ✅ Completed |
| Reconnaissance tool installation | ✅ Completed |
| Windows network verification | ✅ Completed |
| Kali LAN connectivity | ✅ Completed |
| Initial network discovery | ✅ Completed |
| Windows service scanning | ✅ Completed |
| MAC / manufacturer discovery | ⏳ Pending |
| NetBIOS hostname discovery | ⏳ Pending |
| SMB enumeration | ⏳ Pending |
| Full selected-port assessment | ⏳ Pending |
| Windows OS identification | ⏳ Pending |
| Windows 7 identification | ⏳ Pending |
| Final asset inventory | ⏳ Pending |
| Final technical report | ⏳ Pending |

---

# 🚀 13. Next Investigation Steps

Execute the following commands individually in Kali Linux.

**Step 1 — Verify Network Configuration**

```bash
ip -br addr
ip route
```

**Step 2 — Discover Physical LAN MAC Addresses**

```bash
sudo arp-scan --interface=eth0 192.168.100.0/24
```

Remember the WSL2 NAT limitation described above.

**Step 3 — Discover Windows Hostnames**

```bash
sudo nbtscan -r 192.168.100.0/24
```

**Step 4 — Enumerate SMB Services**

```bash
nxc smb 192.168.100.0/24
```

**Step 5 — Investigate Candidate Host**

```bash
nxc smb 192.168.100.247
```

**Step 6 — Scan All Addresses for Selected Windows Ports**

```bash
sudo nmap -n -Pn \
    -p 135,139,445,3389 \
    --open \
    192.168.100.0/24 \
    -oA scans/windows_candidates_all
```

---

# 📝 14. Technical Notes & Lessons Learned

1. Host discovery and service scanning can produce different host counts because they use different probing techniques.
2. An open port indicates that a service is accepting connections.
3. A closed port indicates that the host responded but no service is listening on that port.
4. A filtered port means network filtering prevents Nmap from determining whether the port is open or closed.
5. Windows OS identification requires combining multiple sources of evidence.
6. WSL2 NAT networking has already been verified for IP-based LAN communication.
7. ARP-based discovery requires Layer 2 access to the target network.
8. Windows 7 identification should be supported by OS fingerprinting and SMB evidence.
9. XML output should be preserved for future automated inventory generation.
10. Avoid changing WSL network configuration without a demonstrated technical requirement.

---

# 🔮 15. Future Improvements

The next stage is to
