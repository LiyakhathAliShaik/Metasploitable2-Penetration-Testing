# Metasploitable 2 Penetration Testing

## Project Overview

A penetration testing and vulnerability assessment project
conducted against Metasploitable 2 using Kali Linux in an
isolated VMware Workstation lab.

The project covers network reconnaissance, service enumeration,
configuration analysis, vulnerability identification, risk
assessment and remediation recommendations.

## Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Target | Metasploitable 2 |
| Virtualization | VMware Workstation |
| Network | Host-only |
| Kali IP | 192.168.73.129 |
| Target IP | 192.168.73.128 |

## Tools Used

- Nmap
- Nikto
- Kali Linux
- FTP, SMB and RPC enumeration utilities
- HTTP and WebDAV testing tools
- Linux command-line utilities

## Assessment Activities

1. Lab setup and connectivity verification.
2. Network discovery and port scanning.
3. Service and version detection.
4. HTTP and web application assessment.
5. FTP and SMB security assessment.
6. Database and remote-service configuration review.
7. Vulnerability and risk identification.
8. Evidence collection and reporting.

## Key Findings

- Root-level bindshell configuration.
- Insecure NFS export permissions.
- Wildcard R-services trust configuration.
- Insecure database configuration.
- Legacy SSH algorithms and Telnet exposure.
- Anonymous FTP access on port 21.
- Anonymous SMB login and share enumeration.
- Apache and PHP information disclosure.
- HTTP TRACE and directory listing.
- Public phpinfo and phpMyAdmin interfaces.
- WebDAV metadata exposure.
- Legacy network service versions.

## Repository Structure

- `02-Reconnaissance/` - Network discovery, port scanning, and service enumeration evidence.
- `03-Vulnerability-Assessment/` - Individual service assessments, technical evidence, identified risks, and remediation recommendations.
- `04-Screenshots/` - Screenshots documenting reconnaissance, service enumeration, Nikto scan results, and final assessment findings.
- `final-consolidated-assessment-report.txt` - Consolidated report containing assessment findings, risk summaries, supporting evidence, and recommendations.

## Project Outcome

- Completed reconnaissance and security assessment of an intentionally vulnerable Linux environment.
- Identified and documented security weaknesses across multiple network services.
- Evaluated security risks based on observed configurations and service exposure.
- Prepared technical evidence and remediation recommendations.
- Published the assessment report and supporting screenshots in a structured GitHub repository.
## Skills Demonstrated

- Network reconnaissance and port scanning using Nmap.
- Service and version enumeration.
- Vulnerability identification and security assessment.
- Linux command-line operations using Kali Linux.
- FTP, SMB, HTTP, WebDAV, and database security assessment.
- Security evidence collection and technical documentation.
- Risk analysis and remediation recommendations.

## Testing Limitations

- Testing was performed in an isolated lab.
- No destructive testing was performed.
- No password brute-force attacks were performed.
- No target files or database records were modified.
- No authentication bypass was confirmed.
- No exploit or backdoor trigger was executed.
- Potential vulnerabilities were not automatically treated
  as successfully exploited vulnerabilities.

## Disclaimer

For educational purposes and authorized security testing
in a controlled environment only.

## References

- [Nmap Official Documentation](https://nmap.org/book/man.html)
- [Nikto Official GitHub Repository](https://github.com/sullo/nikto)
- [Metasploitable 2 Documentation - Rapid7](https://docs.rapid7.com/metasploit/metasploitable-2/)
