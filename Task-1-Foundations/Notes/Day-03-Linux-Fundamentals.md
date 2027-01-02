
Linux arranges everything in one tree that starts at /, called the root.

Folder	What it holds
/home	Users' personal files
/etc	Configuration files
/var	Logs and changing data
/tmp	Temporary files
/bin	Commands
/root	The administrator's home
Absolute path: starts from /, such as /home/kali/Documents
Relative path: starts from where you are, such as Documents

# Linux Cheat-Sheet

# Linux Fundamentals Cheat-Sheet

## 1. Move around folders (Navigation)
- **pwd** — shows which folder you are inside right now.
- **ls** — shows all files inside the folder (`ls -la` shows hidden files and details).
- **cd foldername** — goes into a folder (`cd ..` goes back one step).

## 2. Control who can open files (Permissions)
- **chmod** — changes who can read, write, or run a file (example: `chmod +x script.sh` lets you run it).
- **chown** — changes the owner of a file (example: `sudo chown kali file.txt`).

## 3. Install and update software (Packages)
- **apt** — downloads and installs apps from the internet (example: `sudo apt update` then `sudo apt install nmap`).
- **dpkg** — installs an app file you already downloaded (example: `sudo dpkg -i app.deb`).

## 4. Check your network (Networking)
- **ifconfig** — shows your IP address.
- **ping `<IP>`** — checks if another computer is reachable (example: `ping -c 4 192.168.107.133`).
- **netstat** — shows open ports and active connections (example: `netstat -tulnp`).
- **traceroute `<IP>`** — shows the path data takes to reach a target.
