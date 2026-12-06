# wget - download files

**Purpose:** Download a file from the internet to your machine.

**Syntax:** `wget <url>`

**In my words:** It's like downloading a file in Chrome, but done from the terminal.

**SOC connection:** Attackers often use wget to pull malware onto a compromised machine, so seeing it in logs is something to investigate.


# scp(secure copy protocol) - transfer files between computers

**Purpose:** Securely transfer files between two computers using SSH.

**Synatx:** 

A. Local → Remotl

 scp important.txt sahil@192.168.1.30:/home/sahil/transferred.txt
 
 Meaning:
- important.txt = file on your computer.
- sahil = username on remote computer.
- 192.168.1.30 = remote computer's IP.
- /home/sahil/transferred.txt = destination path.

B. Remote → Local

 scp sahil@192.168.1.30:/home/sahil/document.txt notes.txt

 Meaning: Download documents.txt from the remote computer and save it locally as notes.txt.

 Command	Direction
scp file user@IP:/path	Local → Remote
scp user@IP:/path file	Remote → Local
