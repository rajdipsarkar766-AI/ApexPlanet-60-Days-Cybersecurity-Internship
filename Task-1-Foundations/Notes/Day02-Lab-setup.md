
LAB-SETUP-NOTES :-

# Lab Environment Setup

## 1. Objective
Build an isolated, safe cybersecurity lab using VMware Workstation 17 Pro so all scanning, packet capture, and penetration testing exercises stay completely separate from the host PC and the public internet.

## 2. Virtual Machines & Hardware Allocation
| Machine | Role | RAM | CPU | Disk | Network Mode | IP Address (`eth0`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Kali Linux (`kali-linux-2026.2-vmware-amd64`)** | Attacker | 2 GB (2048 MB) | 4 | 80.1 GB | Host-Only | `192.168.107.132/24` |
| **Metasploitable2 (`Metasploitable2-Linux`)** | Target | 512 MB | 1 | 8 GB | Host-Only | `192.168.107.133/24` |

## 3. Setup Steps Performed
1. Opened **VMware Workstation 17 Pro** on Windows.
2. Imported **Kali Linux 2026.2** and **Metasploitable2** virtual machines.
3. Configured the Network Adapter on both VMs to **Host-Only** so the intentionally vulnerable target stays isolated on the private `192.168.107.0/24` subnet.
4. Booted both VMs and verified IP configuration using `ip a` (Kali) and `ifconfig eth0` (Metasploitable2).
5. Verified two-way connectivity using `ping -c 4`:
   - **Kali → Metasploitable2 (`192.168.107.133`):** 4 transmitted, 4 received, **0% packet loss** (avg RTT: `1.748 ms`).
   - **Metasploitable2 → Kali (`192.168.107.132`):** 4 transmitted, 4 received, **0% packet loss** (avg RTT: `1.703 ms`).

## 4. Verification Screenshots
![Kali VM](../Screenshots/01-KlaiLinux-VM-VMware.png.png)
![Metasploitable2 VM](../Screenshots/02-Metasploitable2-VM-VMware.png.png)
![Kali network](../Screenshots/03-Network-settings-KaliLinux-Hostonly.png.png)
![Metasploitable2 network](../Screenshots/04-Network-settings-Metasploitable2-Hostonly.png.png)
![Ping from Kali](../Screenshots/05-ping-test-KaliiLinux.png.png)
![Ping from Metasploitable2](../Screenshots/06-ping-test-Metasploitable2.png.png)
![Metasploitable2 web page](../Screenshots/07-metasploitable-web.png.png)

This screenshots are also keep in the screenshot Folder 
