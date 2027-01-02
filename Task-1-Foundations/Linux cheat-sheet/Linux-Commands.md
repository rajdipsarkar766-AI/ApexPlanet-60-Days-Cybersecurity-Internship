# Linux Fundamentals Cheat-Sheet

## 1. File System Navigation
| Command | What it does | Example |
| :--- | :--- | :--- |
| `pwd` | Shows your current folder path. | `pwd` |
| `ls` | Lists files and folders (`-la` shows hidden files). | `ls -la` |
| `cd` | Changes directory (`..` goes back, `~` goes home). | `cd Desktop` |

## 2. File & Directory Permissions
| Command | What it does | Example |
| :--- | :--- | :--- |
| `chmod` | Changes read, write, or execute permissions. | `chmod +x script.sh` |
| `chown` | Changes the owner and group of a file. | `sudo chown kali:kali file.txt` |

## 3. Package Management
| Command | What it does | Example |
| :--- | :--- | :--- |
| `apt` | Updates, installs, or removes software online. | `sudo apt install nmap` |
| `dpkg` | Installs local `.deb` files or lists installed apps. | `dpkg -l` |

## 4. Networking Commands
| Command | What it does | Example |
| :--- | :--- | :--- |
| `ifconfig` | Shows your network interfaces and IP address. | `ifconfig eth0` |
| `ping` | Checks if another machine is reachable. | `ping -c 4 192.168.107.133` |
| `netstat` | Shows open ports and active connections. | `netstat -tulnp` |
| `traceroute` | Shows the network hops data takes to a target. | `traceroute 192.168.107.133` |
