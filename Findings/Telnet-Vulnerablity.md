# Telnet Vulnerability

## Service Information
- Port: 23
- Service: Telnet

## Description
Telnet service was discovered running on the target system. Telnet is an insecure remote access protocol that sends credentials in plain text.

## Risk Level
High

## Impact
Attackers can intercept usernames and passwords through packet sniffing and gain unauthorized remote access.

## Evidence
Nmap scan detected Telnet service open on port 23.

## Mitigation
- Disable Telnet service
- Use SSH instead of Telnet
- Restrict remote access
- Apply firewall filtering