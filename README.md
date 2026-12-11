# KIOPTRIX LAB 

### 1.Project Overview

| Category | Details |
|---|---|
| **Target** | Kioptrix Level 1 |
| **Attacking machine** | Kali Linux (VirtualBox) |
| **Assessment Type** | Vulnerability Assessment and Penetration Testing (VAPT) practical lab |
| **Target IP** | |
| **Approach** | Reconnaissance, enumeration, vulnerability assessment, exploitation and evidence collection |
| **Prepared by** |Nofiu Olamide |

This report documents the reconnaissance and initial vulnerabilty scanning performed against Kioptrix vulnerable virtual machine.

The assessment was conducted using Kali Linux within a VirtualBox lab environment.

The objective was to discover the target, identify active network services examine exposed ports and investigate potential web server vulnerabilities.

### 2.Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Kioptrix |
| Target IP Address | 10.0.2.6 |
| Target MAC Address | 08:00:27:6D:BF:4A |
| Network Discovery Tool | Netdiscover |
| Port Scanning Tool | Nmap |


### 3.HOST DISCOVERY USING NETDISCOVER

Objective;

To identify active devices within the network and locate the kioptrix target

| IP Address | MAC Address |
|---|---|
| 10.0.2.6 | 08:00:27:6D:BF:4A |

### 4.NMAP PORT SCANNING

Objective :

Identify open TCP ports and determine which network services were accessible on the target.

| Port | State | Service |
|---|---|---|
| 22/tcp | Open | SSH |
| 80/tcp | Open | HTTP |
| 111/tcp | Open | RPCBind |
| 139/tcp | Open | NetBIOS-SSN |
| 443/tcp | Open | HTTPS |
| 32768/tcp | Open | FileNet-TMS |

The scan identified six open TCP Ports.

The exposed services indicated that the target was running remote access, web RPC and SMB-related services.

These services were selected for further investigation.
