### Perform an extensive scan of the target network and identify FQDN of the Domain Controller
nmap --script smb-os-discovery 192.168.10.10
Then check:
makefile
Copy code- FQDN
🧠 IMPORTANT CONCEPT: MERCURY SERVICES</h1>
Mercury/32 is a Windows mail server.
It runs multiple services, such as:

Service | Port
-- | --
Mercury SMTP | 25
Mercury POP3 | 110
Mercury IMAP | 143
Mercury HTTP | 80
Mercury Finger | 79

## ## Share file from Linux → Windows using SMB

Quick One-Line SMB Server (FAST LAB METHOD)
## If Samba is already installed:
sudo smbserver.py pmlshare ~/pmlshare -smb2support

## # If need to Install Samba (if not installed)

### On Linux:
sudo apt update
sudo apt install samba -y

✅ STEP 2: Move the PML file into a folder

Example:
mkdir ~/pmlshare
mv Logfile.PML ~/pmlshare/

✅ STEP 3: Edit Samba Configuration
sudo nano /etc/samba/smb.conf

## Add at the bottom:
[pmlshare]
path = /home/<linux-username>/pmlshare
browseable = yes
read only = no
guest ok = yes


⚠️ Replace <linux-username> with your actual username.

✅ STEP 4: Restart Samba Service
sudo systemctl restart smbd

## ### Then on Windows:
\\<Linux-IP>\pmlshare


