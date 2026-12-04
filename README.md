LAB 6: Scanning — Individual Report

Name: MUHAMMAD ARIL ILHAM BIN MOHD NIZAP

Student ID: 52215251644

Class:L01-B02 

Lab A: Nmap Scanning

1. Findings

Local HTTP Server Test (nmap -p 8000 localhost): Starting a Python HTTP server on port 8000 (python3 -m http.server 8000) and scanning localhost on port 8000 confirms that 8000/tcp is open running the http service.

Comparison of Nmap Flags (-sV, -v, -sT):

-sV (Service/Version Detection): Probes the open port and grabs service banners to identify the exact web server software and version (, SimpleHTTPServer / Python HTTP server) rather than guessing by port number.

-v (Verbose Mode): Displays real-time scanning progress, timing details, host status, and port discovery messages as they happen without changing the port state results.

-sT (TCP Connect Scan): Completes the full TCP three-way handshake (SYN, SYN-ACK, ACK) via the OS connect() system call instead of half-open SYN probes; port states match -sS, though -sT is more easily logged by the target.

Port Ranges & Additional Options (--top-ports 100, -p 1-1000): Scanning a broader range of ports (--top-ports 100 or -p 1-1000) probes additional services and takes longer than a single-port scan, while options from nmap --help (such as -T4 for aggressive timing or -O for OS fingerprinting) adjust scan speed and target enumeration.

2. Evidence & Interpretation / Analysis

Setting up a controlled local web page (index.html) on port 8000 demonstrates how Nmap distinguishes open endpoints from closed ports and how scan flags change the depth and stealth of reconnaissance. While a basic scan (-p 8000) only verifies port reachability, -sV provides actionable version intelligence needed to map services to known vulnerabilities, -v improves visibility during auditing, and -sT illustrates full-handshake behavior when raw-socket SYN scans are unavailable.

<img width="906" height="421" alt="image" src="https://github.com/user-attachments/assets/9a6115c7-b220-441c-b992-2dc461d265c5" />

<img width="940" height="953" alt="image" src="https://github.com/user-attachments/assets/8d6ba462-bb64-43e0-9c4d-d128e48ea052" />


<img width="831" height="1019" alt="image" src="https://github.com/user-attachments/assets/2438ed18-638f-45ef-a535-410ce7a412d5" />

<img width="838" height="846" alt="image" src="https://github.com/user-attachments/assets/30c99a57-0eec-4220-af51-7c423ba707ba" />


Lab B: Metasploit — Port Scanning

1. Findings

Module & Configuration: Using auxiliary/scanner/portscan/syn in msfconsole with RHOSTS set to 127.0.0.1 (matching the Nmap target), PORTS set to 8000, and THREADS set to 20 successfully executed a multi-threaded TCP SYN scan.

Comparison with Nmap: The scan result matches Nmap (8000/tcp reported as TCP OPEN), though Metasploit prints findings sequentially as [+] 127.0.0.1:8000 - TCP OPEN inside its auxiliary module output rather than Nmap's tabular summary.

2. Evidence & Interpretation / Analysis

Running Metasploit's SYN port scanner against the same target and port (8000) confirms that both Nmap and Metasploit rely on the same underlying TCP SYN probing mechanism (SYN → SYN-ACK indicates an open port). Integrating scanning directly inside Metasploit allows penetration testers to enumerate targets and immediately pivot to exploitation modules within a single framework.

<img width="940" height="493" alt="image" src="https://github.com/user-attachments/assets/097a7f06-e814-46f7-8ecc-73c98bd19c11" />
<img width="940" height="556" alt="image" src="https://github.com/user-attachments/assets/1344cdb4-570b-4e08-8eb4-60afa188301f" />
<img width="940" height="741" alt="image" src="https://github.com/user-attachments/assets/b9b61b98-be28-4f62-b679-f48d9dbb2687" />


Lab C: File Analysis — Scanning Result

Question 1: Packet Analysis (packet1.pcap)

1. Findings

Capture Overview: packet1.pcap contains 41 packets consisting entirely of ICMP Echo (ping) requests and replies between 172.24.20.31 and 171.64.20.62.

Anomalous Packet Identified: Frame 37 (ICMP Echo reply, Length: 70 bytes) stood out from all other standard 98-byte ICMP packets in the capture.

Extracted Payload: U1VDVEYyMDIze2FpX2lzX2Nvb2x9

Decoded Flag: SUCTF2023{ai_is_cool}

2. Evidence & Interpretation / Analysis

Standard ICMP ping packets in packet1.pcap had a uniform frame length of 98 bytes with default ASCII padding. Applying the Wireshark display filter icmp && frame.len != 98 isolated Frame 37 (70 bytes), whose ICMP data payload contained the Base64-encoded string U1VDVEYyMDIze2FpX2lzX2Nvb2x9 in the ASCII dump pane. Decoding this Base64 string into plain text revealed the flag SUCTF2023{ai_is_cool}.

<img width="929" height="338" alt="image" src="https://github.com/user-attachments/assets/3dbac5a3-70c9-44c6-971f-4d33cb39c630" />


Question 2: Packet Analysis (packet2.pcap)

1. Findings

Capture Overview: packet2.pcap contains over 700 packets combining ICMP traffic with multiple TCP conversations.

FTP File Transfer Identified: Filtering for TCP payload packets (tcp.len > 0) revealed an anonymous FTP control session (tcp.stream eq 1) retrieving global_thermonuclear_war.gamerules.txt.

Extracted URL (tcp.stream eq 2): https://tinyurl.com/yr5zprz4

Destination & Cipher: The shortened URL opens a Google Document titled "Club Tux" displaying 11 symbols encoded in a Tic-Tac-Toe (Pigpen-style) cipher (NOWARGAMES).

2. Evidence & Interpretation / Analysis

Applying tcp.len > 0 filtered out ICMP noise and empty TCP handshakes to isolate active TCP data streams. While several streams contained decoy chat messages referencing tic-tac-toe and the 1983 film WarGames, tcp.stream eq 1 showed an FTP RETR global_thermonuclear_war.gamerules.txt command, and tcp.stream eq 2 exposed the file's content (https://tinyurl.com/yr5zprz4). Visiting this link led to the "Club Tux" document containing Tic-Tac-Toe cipher symbols matching the capture's theme.

<img width="929" height="490" alt="image" src="https://github.com/user-attachments/assets/73401bfd-1697-444e-9f94-cbe66d9158a5" />


<img width="929" height="523" alt="image" src="https://github.com/user-attachments/assets/817785a4-92c2-4941-969c-a0cbe03aec86" />


<img width="929" height="496" alt="image" src="https://github.com/user-attachments/assets/5a17a196-e4eb-448b-b12c-3492a86f8219" />


Question 3: Nmap Output Interpretation

1. Findings & Analysis

Attacker Capabilities per Port:

21/tcp (ftp — vsftpd 2.3.4): Access/upload files if anonymous login or weak credentials exist, or trigger a built-in command execution backdoor to obtain a remote shell.

22/tcp (ssh — OpenSSH 5.3p1): Perform brute-force or dictionary attacks, enumerate valid usernames, or authenticate using compromised credentials/SSH keys.

80/tcp (http — Apache httpd 2.2.8): Enumerate web directories/files, exploit web application flaws (SQLi, XSS, file upload), or exploit outdated Apache server vulnerabilities.

139/tcp (netbios-ssn) & 445/tcp (microsoft-ds — Windows 7 SP1): Enumerate shares, users, and policies via SMB/NetBIOS, capture/relay NTLM hashes, or exploit SMB remote code execution flaws.

Likely Vulnerabilities by Version/OS:

vsftpd 2.3.4: CVE-2011-2523 (malicious backdoor triggered via :) in username, opening a shell on port 6200).

OpenSSH 5.3p1: Username enumeration flaws (CVE-2016-6210 / CVE-2018-15473) and legacy cryptographic algorithms.

Apache httpd 2.2.8: End-of-life release affected by CVE-2011-3192 (Apache Killer range-header DoS) and older HTTP/module vulnerabilities.

Windows 7 SP1 SMB (445/tcp): MS17-010 / CVE-2017-0144 (EternalBlue) remote code execution in SMBv1, plus end-of-life OS exposure.

Highest Risk Port & Justification:

445/tcp (microsoft-ds / SMB) (and 21/tcp vsftpd 2.3.4 if backdoored) carries the highest risk because EternalBlue (MS17-010) enables unauthenticated Remote Code Execution (RCE) with SYSTEM privileges and wormable propagation across internal networks.

Potential Attack Path:

Initial Access: Exploit 445/tcp (SMBv1 / MS17-010) or trigger the 21/tcp (vsftpd 2.3.4) backdoor to gain remote command execution.

Credential Harvesting: Dump local password hashes/memory from the compromised host and inspect web configuration files on 80/tcp for hardcoded credentials.

Lateral Movement: Reuse harvested credentials or SSH keys on 22/tcp or pivot to adjacent hosts via 139/445/tcp.

Recommended Remediation:

139/tcp & 445/tcp: Disable SMBv1, apply patch MS17-010, block SMB ports at network boundaries, and upgrade from End-of-Life Windows 7 to a supported OS.

21/tcp: Remove vsftpd 2.3.4, upgrade to a patched release, and migrate to SFTP.

80/tcp: Upgrade Apache from 2.2.8 to a supported 2.4.x release and enforce HTTPS.

22/tcp: Upgrade OpenSSH to a modern release, enforce key-based authentication, and disable root login.

Question 4: OS Fingerprinting — TTL

1. Findings

Image 1 (ttl=64): Linux / Unix

Image 2 (Time to live: 255): Cisco IOS / Network Device (Router or Switch)

Image 3 (ttl=128): Windows

2. Evidence & Interpretation / Analysis

Operating systems initialize IP packet headers with distinct default Time to Live (TTL) values (64 for Linux/Unix, 128 for Windows, and 255 for Cisco IOS network devices). Because TTL decrements by 1 at each router hop, inspecting observed TTL values in ICMP or captured IP headers provides a reliable passive fingerprint of the underlying operating system.

Question 5: Nessus Vulnerability Analysis (Network_Scan.nessus)

1. Findings

Affected Port Number: 8009 (TCP)

Affected Protocol: AJP13 (Apache JServ Protocol v1.3)

CVSS Score: CVSS v3.0: 9.8 (Critical) | CVSS v2.0: 7.5 (High)

Related Exploits: Yes — public exploits and PoCs are available on Exploit-DB (EDB-ID 48143), Metasploit (auxiliary/admin/http/tomcat_ghostcat), and GitHub.

CVE Identifier: CVE-2020-1938 (also tracked as CNVD-2020-10487)

2. Evidence & Interpretation / Analysis

Importing Network_Scan.nessus into Nessus reveals the Apache Tomcat AJP Connector Request Injection (Ghostcat) vulnerability (CVE-2020-1938) on port 8009/tcp (AJP13). Because an unauthenticated AJP connector allows attackers to read arbitrary web application files (such as WEB-INF/web.xml) or achieve remote code execution when combined with file upload functionality, it is rated 9.8 (Critical) and must be remediated by upgrading Tomcat, disabling the AJP connector if unused, or configuring secretRequired and network access controls.

[DRAG & DROP SCREENSHOT 9 HERE: Nessus Imported Scan Showing Ghostcat (CVE-2020-1938)]
