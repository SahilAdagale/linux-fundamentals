# General Utilities


---

## wget - download files

**Purpose:** Download a file from the internet to your machine.

**Syntax:**

```
wget <url>
```

**In my words:** It's like downloading a file in Chrome, but done from the terminal.

**SOC connection:** Attackers often use `wget` to pull malware onto a compromised machine, so seeing it in logs is something to investigate.

---

## scp (Secure Copy Protocol) - transfer files between computers

**Purpose:** Securely transfer files between two computers using SSH.

### A. Local → Remote

```
scp important.txt sahil@192.168.1.30:/home/sahil/transferred.txt
```

**Meaning:**
- `important.txt` = file on my computer
- `sahil` = username on the remote computer
- `192.168.1.30` = remote computer's IP
- `/home/sahil/transferred.txt` = destination path

### B. Remote → Local

```
scp sahil@192.168.1.30:/home/sahil/document.txt notes.txt
```

**Meaning:** Download `document.txt` from the remote computer and save it locally as `notes.txt`.

### Quick reference

| Command | Direction |
|---|---|
| `scp file user@IP:/path` | Local → Remote |
| `scp user@IP:/path file` | Remote → Local |

**SOC connection:** Admins use `scp` legitimately, but attackers also use it to steal data from a machine (exfiltration). Unusual `scp` traffic to an unknown IP is worth investigating.

---

## Python HTTP Server - share files

**Purpose:** Turn my Linux machine into a temporary web server so another computer can download my files.

**Example:** I have a screenshot on Kali Linux and want to transfer it to another machine.

**Step 1:** Go to the folder containing the screenshot.

```
cd ~/Desktop
```

**Step 2:** Start the server. My machine is now serving files on port 8000.

```
python3 -m http.server 8000
```

**Step 3:** On the receiving computer, download the file. Replace `KALI_IP` with the actual IP address of the Kali machine.

```
wget http://KALI_IP:8000/screenshot.png
```

**Note:** `wget` works on Linux. On Windows, I can open `http://KALI_IP:8000/screenshot.png` in a browser, or use `curl.exe` in PowerShell.

**SOC connection:** Attackers use `python3 -m http.server` to host tools and download them onto a victim machine. Seeing `http.server` in process logs is suspicious.
