
# Networking Basics

> **ApexPlanet Cybersecurity & Ethical Hacking Internship — Task 1 (Day 4)**

## 1. OSI Model Layers & Functions
| Layer | Name | Data Unit | Main Function | Examples |
| :---: | :--- | :--- | :--- | :--- |
| **7** | Application | Data | User interface for network apps. | HTTP, HTTPS, DNS, FTP, SSH |
| **6** | Presentation | Data | Formatting, compression, and encryption. | SSL/TLS, ASCII, JPEG |
| **5** | Session | Data | Opens, manages, and closes sessions. | NetBIOS, RPC |
| **4** | Transport | Segment / Datagram | Port-based end-to-end delivery & error control. | TCP, UDP |
| **3** | Network | Packet | Logical IP addressing & routing. | IP, ICMP, Routers |
| **2** | Data Link | Frame | Local MAC addressing & framing. | Ethernet, Wi-Fi, Switches |
| **1** | Physical | Bits | Sends raw bits (`0`/`1`) over cables or radio. | Cables, Fiber, NICs |

*Memory trick (7 → 1): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.*

---

## 2. TCP/IP Protocol Suite
| TCP/IP Layer | OSI Layers | Key Protocols | Purpose |
| :--- | :---: | :--- | :--- |
| **Application** | 5–7 | HTTP, HTTPS, DNS, SSH, FTP | User-facing services |
| **Transport** | 4 | TCP, UDP | Port-to-port delivery |
| **Internet** | 3 | IPv4, IPv6, ICMP, ARP | Addressing & routing |
| **Network Access** | 1–2 | Ethernet, Wi-Fi | Local physical transfer |

- **TCP:** Reliable, connection-oriented (**3-way handshake:** `SYN` → `SYN-ACK` → `ACK`). Used by HTTP/HTTPS, SSH, FTP.
- **UDP:** Faster, connectionless (no delivery guarantee). Used by DNS, DHCP, streaming.
- **Key Ports:** `21` FTP, `22` SSH, `53` DNS, `80` HTTP, `443` HTTPS.

---

## 3. DNS & HTTP/HTTPS Deep Dive
- **DNS (Domain Name System):** Translates domain names (e.g., `apexplanet.in`) into IP addresses via Cache → Resolver → Root → TLD → Authoritative nameserver.
- **HTTP (Port 80):** Sends web data in **plaintext** (readable in Wireshark).
- **HTTPS (Port 443):** Wraps HTTP inside **SSL/TLS encryption** with a trusted digital certificate.
- **Common Methods:** `GET`, `POST`, `PUT`, `DELETE`.
- **Common Status Codes:** `200 OK`, `301 Redirect`, `403 Forbidden`, `404 Not Found`, `500 Server Error`.

---

## 4. IP Addressing, Subnetting & NAT
- **IPv4:** 32-bit address written as 4 octets (`0–255`), e.g., `192.168.107.132`.
- **Private Ranges:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` (Loopback: `127.0.0.1`).
- **Subnetting (Our Lab Example — `192.168.107.0/24`):**
  - Subnet Mask: `255.255.255.0`
  - Network ID: `192.168.107.0`
  - Usable Hosts: `192.168.107.1` – `192.168.107.254` (**254 hosts**)
  - Broadcast: `192.168.107.255`
  - Kali Linux: `192.168.107.132` | Metasploitable2: `192.168.107.133`
- **NAT (Network Address Translation):** Maps multiple private internal IPs to a single public IP for internet access—saving IPv4 addresses and hiding internal device IPs.
