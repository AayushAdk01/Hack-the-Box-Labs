**HTB Sherlock** : SSHole.

Suspicious traffic was observed from a misconfigured jumpbox to a suspicious domain. You have been provided with evidence pulled from the jumpbox server. Determine how the attackers gained access to the server and what activity they performed afterwards

**Summary**
The adminsvc account on dev-jumpbox (Alpine Linux 3.24.3) was accessed over SSH using an authentication bypass, **CVE-20260123158**. Its shell history then shows network scanning, a remote script execution, an attempted data exfiltration and file removal.

**Skill Practiced**
Identifying CVE Exploitation Pattern.
Unix Forensics
Log analysis
SSH analysis

**Key Findings**
Compromised account: adminsvc
Source IP: 192.168.72
Exploitation time: 2026-11-06 11:27:08
Vulnerability: CVE-2026-123158
Scanning tool: Netcat
Exfiltration URL: hxxps://dev.coding.eu/process

I begin by downloading and extracting SSHole.zip. It contained four folders: etc, home, root and var. I started looking through the files and was lost for a while.
Used, cat etc/os-release to know the system and it was Alpine Linux 3.24.3.

I looked for auth.log and was confused. I asked ChatGPT for help and learned that Alpine commonly logs these entries in var/log/messages. The logs were noisy, so I filtered for login events using grep,
grep -aiE 'accepted|failed|invalid user|success' var/log/messages and it i say a key finding: 
Nov  6 11:27:05 dev-jumpbox auth.info sshd-session[4852]: Failed password for adminsvc from 192.168.72.1 port 61351 ssh2
Nov  6 11:27:08 dev-jumpbox auth.info sshd-session[4852]: Accepted password for adminsvc from 192.168.72.1 port 61351 ssh2

A password login to adminsvc succeeded. I also saw root logins from 192.168.72.131.
The time between a failed and a Success password attempt was 3 seconds, I was confused if it was a normal user login but i couldnot find any other attempts that looks suspicious and was stuck.
I opened SSH Server Configuration file to see how the authentication is configured in sshd_config and found PermitRootLogin, Password and PublicKey authentication were enabled. 
I began invigestigating the user account and looked for adminsvc inside etc/passwd , It looked a normal user account with a interactive shell login.
Than i looked for password aging information for the adminsvc acocunt using:
grep adminsvc etc/shadow etc/group
adminsvc:*:20763:0:99999:7:::
I Noticed there was not a valid unix password hash used for authentication process as there was astreak '*' .It was also in the wheel group, and SSH allowed password logins.

This was the turning point: how did a password login succeed on an account with no password?

With help from an AI assistant, I searched for this behaviour on Alpine's OpenSSH and found CVE-2026-123158. A password longer than 256 bytes makes the musl hashing function return *. On an affected system without PAM, this matches the stored * and the login is accepted.

The Alpine version, SSH settings and account entries fit the conditions. The log does not record password length, so use of a long password is inferred.

I Than looked further to know what threat actor did to the system in .ash_history and scanreport.
cat home/adminsvc/.ash_history
cat home/adminsvc/scanreport.txt

The history showed these actions in order:

Scanned 192.168.18.x using nc (Netcat).
Saved and read the results in scanreport.txt.
Downloaded and ran a remote script, setup.sh.
Checked a hidden file, /tmp/.devenv.
Tried to upload that file with wget --post-file.
Removed it with shred -u.

The scan report listed:

text
192.168.18.5 443 445 3389
192.168.18.23 88 139 445 3389 6801 54321

I also read root's history, which looked like routine administration.

**Timeline**
Time	Event
11:27:05	Failed password for adminsvc
11:27:08	Successful login
Not recorded	Scan, script, upload attempt, file removal

**What I couldn't confirm**
The installed OpenSSH package version
What the script did or what .devenv contained
Whether the upload suceeded
Whether the root logins were legitimate

**What I learned**
I don't need to read every file. It helps to ask one question at a time. The biggest clue was a contradiction between two files.
