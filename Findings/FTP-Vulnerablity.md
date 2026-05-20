# FTP Vulnerability

## Service Information
- Port: 21
- Service: FTP
- Version: vsftpd 2.3.4

## Description
The FTP service was found running on the target machine with anonymous login enabled. FTP transmits data in plain text without encryption, making credentials vulnerable to interception.

## Risk Level
High

## Impact
Attackers may gain unauthorized access to files and sensitive information. Credentials can also be captured through network sniffing.

## Evidence
Nmap scan identified FTP service running on port 21 with anonymous access enabled.

## Mitigation
- Disable anonymous FTP login
- Use secure protocols such as SFTP
- Restrict FTP access using firewall rules
- Update outdated FTP services