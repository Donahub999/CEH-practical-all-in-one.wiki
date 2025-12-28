# # Domain controler Enumeration
nmap --script smb-os-discovery <DC-IP>

**Method 2:** 
Enum4linux (CEH FAVORITE) __> enum4linux -a <DC-IP>

**LDAP Enumeration (If Allowed)**
ldapsearch -x -H ldap://<DC-IP> -s base namingcontexts
output: DC=SKILL,DC=CEH
✔ Domain structure identified

**STEP 6: Enumerate Domain Users (For AS-REP)**
If anonymous SMB is allowed:
enum4linux -U <DC-IP>
OR
rpcclient -U "" <DC-IP>
enumdomusers
📌 Save users to users.txt
________________________________________
✅ STEP 7: Verify Kerberos (Before AS-REP)
nmap -p 88 <DC-IP>
If open → AS-REP possible
________________________________________
🧠 CEH PRACTICAL MEMORY FLOW
Live hosts
 → AD ports
 → Domain Controller
 → Domain name
 → Users
 → AS-REP attack
