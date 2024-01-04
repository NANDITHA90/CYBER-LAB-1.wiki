# SECURITY TOOLS :
  
### Available in Kali Linux :
  - Information Gathering
    - amass
    - dmitry
    - ike-scan
    - legion(root)
    - maltego(installer)
    - netdiscover
    - nmap
    - recon-ng
    - spiderfoot
  - Vulnerability Analysis
    - legion(root)
    - nikto
    - nmap
    - unix-privesc-check
  - Web Application Analysis
    - burpsuit
    - commix
    - skipfish
    - sqlmap
    - webshells
    - wpscan
  - Database Assessment
    - SQLite database browser
    - sqlmap
  - Password Attacks
    - cewl
    - crunch
    - hashcat
    - hydra 
    - john
    - medusa
    - ncrack
    - ophcrack
    - wordlists
  - Wireless Attacks
    - aircrack-ng
    - fern wifi cracker (root)
    - kismet
    - pixiewps
    - reaver
    - wifite
  - Reverse Engineering
    - clang
    - clang++
    - NASM shell
    - radare2
  - Exploitation Tools
    - crackmapexec
    - metasploit framework
    - msf payload creator
    - searchsploit
    - social engineering toolkit(root)
    - sqlmap
  - Sniffing and Spoofing
    - ettercap-graphical
    - macchanger
    - minicom
    - mitmproxy
    - netsniff-ng
    - responder
    - scapy
    - tcpdump
    - wireshark
  - Post Exploitation
    - evil-winrm
    - exe2hex
    - impacket
    - mimikatz
    - netcat
    - powershell empire
    - powersploit
    - proxychains4
    - starkiller
    - weevely
  - Forensics
    - autopsy(root)
    - binwalk
    - bulk_extractor
    - hashdeep
  - Reporting Tools
    - cherrytree
    - cutycapt
    - faraday start
    - maltego (installer)
    - pipal
    - recordmydesktop
  - Social Engineering Tools
    - maltego (installer)
    - msf payload creator
    - social engineering toolkit (root)


# 1) SOCIAL ENGINEERING TOOLKIT (SET)

- The **Social Engineering Toolkit (SET)** is an open-source tool for social engineering attacks.
- It's part of the trusted set of tools used by **ethical hackers** and **penetration testers** to simulate real-world social engineering attacks and assess the security awareness of an organization.
- SET includes a variety of attack vectors and modules for conducting targeted attacks against individuals and organizations.

![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/2e3e2a60-fb15-4318-99cc-3e7fa8a0271d)

### **Selecting SOCIAL ENGINEERING ATTACKS :**
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/de59a6f6-21de-485d-ac92-0ef1261b6295)

  - Phishing Attacks:
      - **Credential Harvester Attack**: Captures usernames and passwords through a fake website.
      - **Web Attack Vector**: Generates fake websites to trick users into entering sensitive information.
  - Mass Mailer Attack:
      - Sends spear-phishing emails to a list of target email addresses.
  - Infectious Media Generator:
      - Creates malicious USB drives, QR codes, and other media for physical attacks.

### On Selecting CREATE A PAYLOAD AND LISTENER :
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/abbf3084-bc1c-4b01-b8d1-7df03829e86d)

- A **PAYLOAD** is a piece of code or software that performs a specific action on the target system when executed. 
- In the context of penetration testing, a payload is typically designed to exploit a vulnerability and establish a connection back to the attacker's system.
- A **LISTENER** is a process that waits for an incoming connection from a deployed payload.
- Once the payload is executed on the target system, it attempts to connect back to the specified listener. The listener captures the connection and allows the attacker to interact with the compromised system.

    - Selecting **1** :
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/7e6a1a0d-4109-4a42-94a6-1f68c40c037c)

# 2) MSF PAYLOAD CREATOR

- The **Metasploit Framework (MSF)** provides a powerful tool called '**msfvenom**' for generating various types of payloads. 
- **msfvenom** allows you to create payloads for different platforms, architectures, and formats. 
- Payloads generated using msfvenom can be used in various exploitation scenarios within the Metasploit Framework.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/21fb6044-4835-4a17-9f0e-f3dc2af487fd)

# 3) DMITRY
- Dmitry is a tool for gathering intelligence on a target by performing a comprehensive analysis of various types of information. 
- It is not inherently a tool for Linux, but it can be used on Linux systems. 
- Dmitry primarily focuses on subdomain enumeration, whois information, and other network-related data.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/c4039c0c-7c3b-4705-a507-640855748f79)

# 4) NMAP

- **NMAP** : **NETWORK MAPPERS**
- Open-source tool used for **network discovery** and **security auditing**.
- It's a fundamental tool in the arsenal of **security professionals** and **network administrators**.
- KEY FEATURES & USE CASES
  - Network Discovery:
    - Nmap is widely used for discovering devices on a network. It can identify live hosts, open ports, and services running on those ports.
  - Port Scanning:
    - Nmap excels at port scanning, allowing users to determine which ports are open on a target system. This is crucial for understanding the attack surface of a network.
  - Version Detection:
    - Nmap can often determine the version and type of services running on open ports. This information is valuable for assessing potential vulnerabilities associated with specific software versions.
  - Integration with Other Tools:
    - Nmap can be integrated into larger security assessment workflows and frameworks. It can be used in conjunction with tools like Metasploit and Wireshark for more comprehensive assessments.

- It performs a **comprehensive scan (-A)**, with **version detection (-sV)**, on the IP range **192.168.1.1** to **192.168.1.6** and saves the output to a file named **vn.txt** in the current directory.

- For : 192.168.1.1
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/5e1a753e-be80-4408-9ffc-8d54ee32e4ca)
- For : 192.168.1.2
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/219ac346-e3f7-4a87-a9ef-266e80496c7a)
- For : 192.168.1.3
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/ded01fa0-b17c-4db1-ac7c-bd0a27912a8e)
- For : 192.168.1.4
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/33ba1f74-2acf-4b7e-bb50-12f1c5c64edc)
- For : 192.168.1.5
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/b184645a-d801-4976-ab85-b512c8864221)
- For : 192.168.1.6
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/3353fbaf-d01d-4603-8903-102608f10a72)


# 5) AMASS
- **Amass** is an open-source tool for network mapping, information gathering, and external asset discovery. 
- It is designed to help **security** professionals and **penetration** testers identify and enumerate subdomains of a target domain. 
- Amass is written in Go and is known for its speed and efficiency in subdomain enumeration.
- Amass supports active and passive subdomain enumeration techniques, including DNS brute-forcing and intelligence gathering from public sources.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/8eb97e46-2331-4853-9da6-548d2bd3e158)

# 6) NIKTO
- Nikto is an open-source web server scanner that performs comprehensive tests against web servers for multiple items, including over 6700 potentially dangerous files or programs. 
- It also checks for outdated versions of over 1250 servers, and version-specific problems on over 270 servers.
- Nikto provides a wide range of tests, and depending on the specific use case, you may need to customize the options accordingly.
- Nikto is a powerful tool for identifying potential vulnerabilities in web servers, and it's widely used in security assessments and penetration testing.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/9171cb46-6132-47da-82b3-2c88e45d9cdb)
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/b807df43-175f-41be-ad7f-9a899cf2fe81)
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/35dec922-a5ca-43a8-b674-de39691dea89)
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/a27185ef-f2b7-4347-b667-2a831eee2916)
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/2b359144-59e6-4083-9edc-f5f1ae2d8b79)

# 7) FUZZING TOOLS - GENERIC TOOLS
- **Fuzzing** is a testing technique that involves providing invalid, unexpected, or random data as inputs to a software application to discover vulnerabilities. 
- There are various fuzzing tools available for Linux that cater to different types of applications and protocols.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/94a8b801-0442-47bb-ad22-380852f4285e)

# 8) VOIP TOOLS - VOIPHOPPER
- VoIP Hopper is a GPLv3 licensed security tool, written in C that rapidly runs a VLAN Hop security test. 
- VoIP Hopper is a VoIP infrastructure security testing tool but also a tool that can be used to test the (in)security of VLANs.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/b6d76e42-6273-4f9e-bf53-5a42fd49022e)

# 9) WPSCAN
- **WPScan** is a popular open-source WordPress vulnerability scanner. 
- It is designed to identify vulnerabilities in WordPress installations, themes, and plugins. 
- **WPScan** is widely used by security professionals, penetration testers, and website administrators to assess the security of WordPress sites.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/3c1d1127-46a2-4b3f-8e09-0a582f5d77f5)

# 10) WEBSHELLS
- **Webshells** are scripts or programs that are often uploaded to a compromised web server to provide remote access and control to an attacker. 
- They can be used to execute arbitrary commands, upload/download files, manipulate data, and perform other malicious activities on a web server.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/5651a664-675b-43ef-8d88-ebdb184c75a1)

# 11) SKIPFISH
- **Skipfish** is a web application security scanner that is designed to identify vulnerabilities in web applications. 
- It is an open-source tool written in C, and it is capable of quickly crawling and scanning web applications for common security issues.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/6d4b5aba-ce6d-4eee-a7e9-3ddc6ec1af72)

# 12) SQLMAP
- **SQLMap** is an open-source penetration testing tool that automates the process of detecting and exploiting SQL injection vulnerabilities in database-driven web applications. 
- It is written in Python and supports a wide range of database management systems, including MySQL, Oracle, PostgreSQL, and Microsoft SQL Server.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/bbf6955d-48a9-4e82-8563-343a8eadfaab)

# 13) SQLITE DATABASE BROWSER
- **SQLite** Database Browser is a graphical tool to create, design, and edit SQLite database files. 
- It provides a user-friendly interface for managing SQLite databases and is often used for tasks such as viewing tables, executing SQL queries, and managing database schema.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/4607dd20-712d-4b6a-a382-88e1d1a5cdd3)

# 14) WORDLISTS
- **Wordlists** are collections of words that are often used for various purposes, such as password cracking, dictionary attacks, and testing the security of systems.
- **Crunch** is a wordlist generator that allows you to create custom wordlists based on specified criteria like length, character sets, and patterns.
- **CeWL** (Custom Word List generator) is a tool that spider websites to generate wordlists based on the content of the site.
- **John** is a password cracking tool that uses wordlists to perform dictionary attacks.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/8865e12d-1051-4ece-93bb-affcc1fda756)
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/8616b109-98d9-4655-ba75-dfbd0809d36c)

# 15) NCRACK
- **Ncrack** is a high-speed network authentication cracking tool. 
- It is designed to be used in security assessments and penetration testing to identify weak authentication mechanisms. 
- Ncrack supports various protocols, including SSH, RDP, FTP, HTTP, POP3, SMB, and more.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/2f04aff3-6085-4193-92f1-9772a98dd929)

# 16) HYDRA
- **Hydra** is a popular and versatile password-cracking tool that supports various network protocols and applications. 
- It is designed to perform brute-force and dictionary attacks to crack login credentials. 
- Hydra supports protocols such as HTTP, HTTPS, FTP, SMTP, POP3, IMAP, SMB, SNMP, SSH, Telnet, and many others.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/05e12f09-f05d-48ad-87e0-6f118735689f)

# 17) REAVER
- **Reaver** is a Linux-based tool designed for brute-force attacks against Wi-Fi Protected Setup (WPS) registrar PINs. 
- It exploits a vulnerability in the WPS implementation of certain Wi-Fi routers, allowing attackers to gain unauthorized access to the wireless network. 
- It is important to note that the use of Reaver for unauthorized access is illegal and unethical.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/87f7f839-f7e7-43ca-aba9-092f8d18ee5a)

# 18) PIXIEWPS
- **PixieWPS** is a tool used to exploit the offline WPS PIN generation vulnerability in certain routers. 
- It is designed to quickly retrieve the WPS PIN by exploiting a weakness in how some routers implement WPS key exchange. 
- It's important to note that PixieWPS should only be used in ethical and legal security testing scenarios, and its use against networks without explicit authorization is illegal and unethical.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/1fe11bb3-547b-4dff-82f8-603a6e3c6643)

# 19) KISMET
- Kismet is a wireless network detector, sniffer, and intrusion detection system that runs on Linux. 
- It can work with a variety of wireless network interfaces and supports a wide range of wireless protocols. 
- Kismet is commonly used for network discovery, packet sniffing, and monitoring of wireless networks.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/faa80396-99cb-48d7-9634-d4954a3ace2d)

# 20) CLANG
- Clang is not a tool itself but rather a compiler front end for the C, C++, and Objective-C programming languages. 
- It is a part of the LLVM (Low-Level Virtual Machine) project. 
- Clang is designed to provide fast compilation, expressive diagnostics, and support for modern language features.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/b54fc1d3-f277-4b7c-8608-c5b5f82a041c)

# 21) CLANG++
- **clang++** is the C++ frontend for the Clang compiler. 
- Clang is a compiler front end for the C, C++, and Objective-C programming languages, and clang++ specifically handles C++ source code. 
- It is part of the LLVM (Low-Level Virtual Machine) project.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/c7dc66ac-a225-4d7c-92b7-c6ad99054989)

# 22) RADARE2
- **Radare2** is a powerful, open-source framework for reverse engineering and binary analysis. 
- It provides a set of command-line tools and a graphical user interface (r2ghidra) for analyzing and understanding binary programs, including executables, libraries, and firmware.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/40850f3f-87c7-4221-820a-045438c91f2d)

# 23) CRACKMAPEXEC
- **CrackMapExec** (CME) is a post-exploitation framework that enables security professionals and penetration testers to automate various tasks during the post-exploitation phase of an engagement. 
- It's particularly useful in scenarios where an attacker has gained initial access to a network and wants to perform lateral movement, privilege escalation, and other activities.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/15d7d56c-6fc7-452c-a9d1-e53fd822ad24)

# 24) SEARCHSPLOIT
-  **searchsploit** is a command-line search tool that is part of the Exploit Database (Exploit-DB) project. 
- Exploit-DB is a large collection of exploits and related tools maintained by Offensive Security. 
- The "searchsploit" tool allows users to search for exploits and related information from the Exploit Database directly from the command line.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/370d8af3-6e6c-456c-9647-07fbdbd94427)

# 25) METASPLOIT FRAMEWORK
- **Metasploit** Framework is a powerful open-source penetration testing framework that provides tools for developing, testing, and executing exploits against remote targets. 
- It is widely used by security professionals, ethical hackers, and penetration testers to identify and address vulnerabilities in systems. 
- Metasploit offers a modular architecture and a vast collection of pre-built exploits, payloads, post-exploitation modules, and auxiliary modules.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/b5f7f7cf-7be7-4a6d-b252-238c5bcb4930)

# 26) MACCHANGER
- The **macchanger** tool in Linux is used to manipulate the Media Access Control (MAC) address of a network interface. 
- The MAC address is a unique identifier assigned to the network interface of a device, and it is used for communication on a network. 
- Changing the MAC address can be useful for privacy, security, or bypassing certain restrictions on a network.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/bbed6693-36a1-48f5-9949-0e866724e080)

# 27) MINICOM
- Minicom is a terminal emulator program for Linux and other Unix-like operating systems. 
- It is commonly used to connect to and communicate with devices like modems, routers, and other serial devices. 
- Minicom provides a simple text-based interface that allows users to send and receive data through the serial port.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/abd54cb2-dcfe-4062-8057-d859671dcfce)

# 28) MITMPROXY
- **mitmproxy** is an open-source and versatile tool for performing man-in-the-middle (MitM) attacks on network traffic. 
- It allows you to intercept, modify, and inspect HTTP and HTTPS traffic between a client and a server. 
- **mitmproxy** is often used for security testing, debugging, and analyzing network communication.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/df9f6741-a936-4703-8c2e-6f920e7d4c9e)

# 29) WEEVELY
- **Weevely** is a well-known penetration testing tool used for creating and managing PHP web shells.
- **Weevely** allows penetration testers and ethical hackers to create a stealthy PHP backdoor that can be deployed on a web server. 
- The backdoor provides a command-line interface for interacting with the compromised server. 
- It's important to note that using such tools without proper authorization is illegal and unethical.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/6ecc0edf-19f9-4a96-bc90-c1df95c2ee83)

# 30) POWERSPLOIT
- **PowerSploit** is a collection of PowerShell scripts that are designed to aid penetration testers, red teamers, and security professionals in various post-exploitation tasks on Windows systems. 
- It includes a set of modules for privilege escalation, lateral movement, credential theft, and more. 
- PowerSploit is written in PowerShell, making it suitable for use in environments where PowerShell scripting is allowed.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/69b4c97a-7069-4081-b720-0548935818f8)

# 31) NETCAT 
- **Netcat**, abbreviated as nc, is a versatile networking utility tool available on Linux and other Unix-like operating systems. 
- It is commonly used for reading from and writing to network connections using TCP or UDP protocols.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/6dcc8f1d-7777-4109-8251-498816d1d527)

# 32) BINWALK
- **Binwalk** is a tool designed for analyzing, reverse engineering, and extracting firmware images. 
- It is particularly useful for identifying embedded files and executable code within binary files, such as firmware images, executables, and disk images. 
- Binwalk helps in the extraction and analysis of data structures within these binary files.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/9d63912e-df76-4d90-98f2-293ec94790de)

# 33) BULK EXTRACTOR
- **Bulk Extractor** is a powerful and open-source digital forensics tool designed for analyzing large volumes of data to extract useful information. 
- It is commonly used in digital forensics investigations to identify and collect artifacts such as email addresses, credit card numbers, and other potentially sensitive information. Bulk Extractor operates on disk images, files, or raw device files.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/79f1d00c-3f20-4aba-9466-64f0426c13da)

# 34) HASHDEEP
- **hashdeep** is a command-line hashing tool used to compute and compare hash values for files and directories. 
- It supports multiple hash algorithms, making it a versatile tool for generating hash lists and verifying data integrity.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/d3bed4d5-1379-430e-9d6d-358f26fda123)

# 35) PIPAL
- **Pipal** gives us the stats and the information to help us analyse the passwords. 
- The real work is done by you in interpreting the results.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/37489f46-014a-47d0-82df-fe5ff54200e1)
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/d9bea42c-6a15-4bf4-b0f6-c40683d01068)

# 36) CHERRYTREE
- **CherryTree** is a hierarchical note-taking application that is available for Linux, Windows, and macOS. 
- It is designed to organize information in a tree-like structure, allowing users to create and manage notes in a hierarchical manner. 
- **CherryTree** supports rich text formatting, images, hyperlinks, and code snippets, making it a versatile tool for various types of note-taking and documentation.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/414f2e01-70df-4abc-abf4-fbd582baa633)

# 37) CUTYCAPT
- CutyCapt is a command-line utility that allows capturing screenshots of web pages. 
- It uses the WebKit rendering engine to render web pages and then takes a screenshot of the rendered content. 
- This tool is commonly used for automating website screenshot captures in various scripting scenarios.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/9e236c30-673f-4cb5-8e28-ba4fedb259ef)

# 38) WIRESHARK
- Wireshark is a widely used network protocol analyzer that lets you capture and interactively browse the traffic running on a computer network. 
- It is available for Linux, Windows, and macOS. Wireshark is a powerful tool for network troubleshooting, analysis, software and protocol development, and education.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/e0356e9b-ea1d-4582-beff-8bbece498a82)

# 40) TCPDUMP
- **tcpdump** is a powerful command-line packet analyzer for capturing and analyzing network traffic. 
- It is available on various Unix-like operating systems, including Linux. 
- **tcpdump** allows you to capture packets in real-time, display them on the terminal, and save them to a file for later analysis.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/da3a77e1-0c2e-4aa1-a9e0-cdcc917e2efd)

# 41) IKE SCAN 
- IKE Scan (Internet Key Exchange Scan) is a tool specifically designed to discover and fingerprint IKE (Internet Key Exchange) hosts (commonly used for VPN connections) and help identify potential security risks in IPsec VPN implementations. 
- It is used to test the security of VPN servers by probing for information and potential 
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/0a70eb4a-ced7-4ebd-b6de-95e959bec80c)

# 42) JOHN
- John the Ripper, often referred to as just "John," is a widely used open-source password cracking tool. 
- It is designed to identify weak passwords by performing various attacks, including dictionary attacks, brute-force attacks, and hybrid attacks. 
- John supports a variety of password hash algorithms and is used for password security testing and penetration testing.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/58a80c12-646a-4abf-a39f-a6b920a5fcf1)

# 43) HASHCAT
- **Hashcat** is a powerful and popular open-source password cracking tool that supports various algorithms and attack modes. 
- It is designed to crack password hashes by leveraging the parallel processing capabilities of modern GPUs (Graphics Processing Units). 
- Hashcat is widely used for penetration testing, password security auditing, and recovering lost passwords.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/12e66aaf-6e89-4f5e-bf3d-e465e0656b9b)

# 44) WIFITE
- WiFite is a wireless network auditing tool designed to automate various attacks against Wi-Fi networks. 
- It is specifically focused on WEP, WPA, and WPS networks. WiFite simplifies the process of capturing and cracking WEP and WPA keys by automating several steps in the process.
![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/b94039e5-f19c-44a8-a568-12086ef7ce01)

# 45) POWERSHELL EMPIRE
- PowerShell Empire is a post-exploitation framework that allows penetration testers to conduct powerful and flexible post-exploitation activities on Windows systems. 
- It provides a wide range of modules and functionality to maintain control over compromised systems. 
- PowerShell Empire is designed to be used in ethical hacking and penetration testing scenarios to assess and strengthen the security of systems.
- ![image](https://github.com/NANDITHA90/CYBER-LAB-1/assets/85455463/4b6df74b-0850-4b29-92e0-77a6adceece3)
