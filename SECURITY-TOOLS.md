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


