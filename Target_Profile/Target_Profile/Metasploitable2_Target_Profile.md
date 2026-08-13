# Metasploitable2 Target Profile

## 1. Target Information

- Target: Metasploitable2
- IP Address: 192.168.195.133
- Network: 192.168.195.0/24
- MAC Address: 00:0C:29:A5:52:9D
- Vendor: VMware
- Host Status: Up

## 2. Assessment Environment

- Assessment Platform: Kali Linux
- Tool: Nmap 7.99
- Target Environment: Authorized Metasploitable2 Laboratory
- Assessment Type: Network Reconnaissance and Enumeration

## 3. Host Discovery

The target 192.168.195.133 was identified as active and reachable
from the Kali Linux assessment machine.

Command:

nmap -sn 192.168.195.133

## 4. Network Connectivity

Connectivity to the target was verified using ICMP ping.

Target:

192.168.195.133

The supplied evidence showed successful communication with the
target with 0% packet loss.

## 5. Port Enumeration

Command:

nmap 192.168.195.133

The basic Nmap scan identified 23 open TCP ports on the target.

The complete result is available in:

Nmap/basic_scan.txt

## 6. Service and Version Enumeration

Command:

nmap -sV 192.168.195.133

The scan identified multiple network services, including:

- FTP
- SSH
- Telnet
- SMTP
- DNS
- HTTP
- RPC
- SMB
- NFS
- MySQL
- PostgreSQL
- VNC
- X11
- IRC
- AJP13
- Apache Tomcat

The complete service and version information is available in:

Nmap/service_scan.txt

## 7. Operating System Detection

Command:

sudo nmap -O 192.168.195.133

Nmap identified the target as a general-purpose Linux system.

Observed OS fingerprint:

- Running: Linux 2.6.x
- OS Details: Linux 2.6.9 - 2.6.33

The complete OS detection result is available in:

Nmap/os_detection.txt

## 8. Combined Enumeration

Command:

sudo nmap -sV -O 192.168.195.133

The combined scan was used to obtain service/version information
and operating-system fingerprinting in a single assessment.

Complete output:

Nmap/full_enumeration.txt

## 9. Security Observations

The target exposes multiple network-facing services, resulting in
a broad network attack surface.

The enumeration identified legacy remote-access services,
web services, database services, file-sharing services and
other network-facing applications.

These observations represent reconnaissance findings and do not
by themselves establish successful exploitation.

## 10. Assessment Scope

All reconnaissance and enumeration activities were performed
against the authorized Metasploitable2 laboratory machine.

Target:

192.168.195.133

No unauthorized systems were targeted.

## 11. Conclusion

The reconnaissance activity successfully established a technical
profile of the Metasploitable2 target. Host discovery, port
enumeration, service/version detection and operating-system
fingerprinting were completed using Nmap.

The resulting Nmap outputs and evidence screenshots provide a
baseline for subsequent authorized security assessment activities.

