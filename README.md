# Welcome to My Cybersecurity Portfolio

## Building CYBERTRX | Cybersecurity Professional

Welcome! I'm a CompTIA Security+ certified cybersecurity professional building CYBERTRX, a cybersecurity services business focused on helping small businesses strengthen their security awareness and foundational security practices.

### Certifications
- CompTIA Security+
- Google Cybersecurity Professional Certificate V2 — Coursera

### Hands-On Experience
I'm developing practical cybersecurity skills through hands-on labs and documented projects, including:

- Linux security and file permissions
- User accounts and access control
- Network security fundamentals
- Nmap network scanning
- HTTP security headers
- Security documentation and awareness resources

### About CYBERTRX

CYBERTRX is being developed with a mission to help small organizations become more informed, prepared, and proactive about cybersecurity.

**Mission:** Securing Tomorrow's Digital World.

I'm continuously expanding my technical knowledge, building practical experience, and developing resources to support my long-term goal of growing CYBERTRX into a cybersecurity services company.

Project 1: Android Cybersecurity Lab

Status: Completed

- Set up Ubuntu using UserLAnd on Android.
- Practiced Linux terminal commands.
- Created a dedicated lab directory.
- Hosted a local webpage using Python.
- Accessed the server through localhost.
- Learned the basics of HTTP, IP addresses, and ports.

Tools: Android, UserLAnd, Ubuntu, Bash, Python 3, Chrome

Project 2: Network Scanning with Nmap

Status: In Progress

- Learning how to identify open ports.
- Practicing scans against my own device and authorized lab targets.
- Understanding scan results and network services.

Tools: Nmap, Linux

Learning Goals

- Improve Linux proficiency.
- Understand networking fundamentals.
- Learn network reconnaissance.
- Practice identifying security weaknesses in authorized environments.
- Build practical experience and document my findings.

Disclaimer

All security testing is conducted on my own devices, personal labs, or systems for which I have explicit permission.
## Project Screenshots

### Linux Lab Environment
![Linux Lab Files](./01-linux-lab-files.png.jpg)

### Python Web Server
![Python Web Server](./02-python-web-server.jpg)

### Local Website
![My Cybersecurity Lab](./03-local-website.jpg)

Lab 2: Nmap Basics and HTTP Inspection

Objective

Learn basic network scanning, port identification, service detection, and HTTP inspection in a controlled Linux environment using Android and Ubuntu through UserLAnd.

Tools Used

- Nmap
- curl
- Python HTTP Server
- Ubuntu Linux (UserLAnd)

Lab Activities

1. Verified Nmap installation.
2. Scanned localhost on port 8080.
3. Observed the port in a closed state.
4. Started a local Python HTTP server on port 8080.
5. Re-scanned and confirmed the port was open.
6. Used Nmap service detection to identify the HTTP service.
7. Used curl to inspect HTTP response headers.
8. Retrieved the webpage content.

Findings

- TCP port 8080 was closed when no server was running.
- TCP port 8080 became open after starting the Python HTTP server.
- Nmap identified the service as Python SimpleHTTPServer.
- The HTTP response returned status code 200 OK.
- The Server header disclosed Python and server version information.
- The webpage returned the text "My first cybersecurity lab."

What I Learned

- Open ports indicate services listening for network connections.
- Nmap can identify ports and attempt to identify services.
- HTTP response headers contain useful information about web servers.
- curl can retrieve HTTP headers and webpage content.
- Services should only be scanned when authorized.

Scope and Safety

All testing was performed against my own localhost environment (127.0.0.1). No unauthorized systems were scanned.

Conclusion

Successfully completed basic network reconnaissance and HTTP inspection in a controlled local lab environment.
### Screenshots

#### 1. Nmap Installation
![Nmap Version](https://github.com/DavonACS/cybersecurity-portfolio/blob/main/lab-2-nmap-version.png.jpg)

#### 2. Open Port Detection
![Open Port 8080](https://github.com/DavonACS/cybersecurity-portfolio/blob/main/lab-2-nmap-open-port.png.jpg)

#### 3. Service Detection
![Nmap Service Detection](https://github.com/DavonACS/cybersecurity-portfolio/blob/main/lab-2-service-detection.png.jpg)

#### 4. HTTP Header Inspection
![HTTP Headers](https://github.com/DavonACS/cybersecurity-portfolio/blob/main/lab-2-http-headers.png.jpg)

Lab 3: Linux File Permissions

Objective

Learn how Linux file permissions work and how to protect sensitive files from unauthorized modification.

Tools Used

- UserLAnd
- Linux Bash Terminal

Commands Used

- "mkdir" – Created a directory for the lab.
- "cd" – Navigated into the lab directory.
- "pwd" – Verified the working directory.
- "echo" – Created a file and added text.
- "ls -l" – Checked file permissions.
- "chmod 600 secret.txt" – Restricted file access to the owner.
- "chmod 400 secret.txt" – Changed permissions to read-only.
- "cat" – Viewed file contents.
- "id" – Identified the current Linux user.

What I Learned

- How Linux file permissions work.
- The difference between read and write permissions.
- How to use chmod to secure sensitive files.
- How to prevent unauthorized file modification.
- How to verify file permissions using ls -l.

Security Findings

Successfully changed the file permissions from 600 to 400.

Verified that the file remained readable while attempts to modify it were denied with a Permission denied error.

This demonstrated how Linux permissions help protect sensitive information against unauthorized changes.

Screenshots
![Lab 3 Linux File Permissions](https://raw.githubusercontent.com/DavonACS/cybersecurity-portfolio/main/lab-3-linux-file-permissions.png.jpg)


---

## CYBERTRX Sample Deliverables

These sample documents demonstrate CYBERTRX's approach to cybersecurity awareness and foundational security practices for small businesses.

### 1. Cybersecurity Awareness Guide
An educational guide covering phishing, password security, multi-factor authentication (MFA), and safe online practices.

[View Cybersecurity Awareness Guide](sample-deliverables/CYBERTRX_Cybersecurity_Awareness_Guide.pdf)

### 2. Small Business Security Checklist
A practical checklist covering account security, device protection, backups, and incident response preparedness.

[View Small Business Security Checklist](sample-deliverables/CYBERTRX_Small_Business_Security_Checklist.pdf)


---

## CYBERTRX Services

CYBERTRX is focused on helping small businesses strengthen their cybersecurity awareness and foundational security practices.

### Current Service Areas

- **Cybersecurity Awareness:** Educational resources and employee guidance on phishing, password security, MFA, and safe online practices.
- **Security Documentation:** Assistance organizing basic security policies, procedures, and documentation.
- **Account Security Guidance:** Practical recommendations for stronger passwords, MFA adoption, and account protection.
- **Security Checklists:** Foundational security checklists to help small businesses identify areas that need attention.
- **Linux Security Fundamentals:** Basic Linux permissions, user access, and security configuration support within appropriate project scopes.

### Our Mission

To help small organizations become more informed, prepared, and proactive about cybersecurity.

**CYBERTRX — Securing Tomorrow's Digital World.**

*CYBERTRX is continuing to develop its capabilities through professional certifications, hands-on labs, and practical cybersecurity projects.*

---

## Lab 4 – Linux File Ownership and Access Control

**Status:** Completed  
**Date:** December 24, 2026  
**Environment:** Kali Linux 2025.4 | Oracle VirtualBox

### Objective

Implement and validate Linux file permissions, user and group management, group-based access control, and access revocation in a simulated corporate cybersecurity environment.

### Tools and Technologies

- Kali Linux
- Oracle VirtualBox
- Linux Terminal
- Bash and Zsh
- Linux Discretionary Access Control (DAC)
- Identity and Access Management (IAM)

### Tasks Completed

- Verified the Kali Linux virtual machine environment.
- Created a dedicated cybersecurity lab directory.
- Created a simulated confidential CYBERTRX document.
- Identified overly permissive file permissions.
- Restricted file permissions from 664 to 600.
- Created a security group named cybersec.
- Created a test user named analyst1.
- Assigned the analyst to the cybersecurity group.
- Verified that unauthorized read access was denied.
- Changed file group ownership to cybersec.
- Configured permissions to 640 for authorized read-only access.
- Verified that unauthorized file modification was prevented.
- Removed the analyst from the security group.
- Confirmed access revocation and continued owner access.

### Linux Commands Practiced

| Command | Purpose |
|---|---|
| mkdir | Create directories |
| cd | Navigate directories |
| pwd | Verify working directory |
| echo | Output text |
| cat | Read file contents |
| ls -l | Inspect permissions and ownership |
| chmod | Modify file permissions |
| sudo | Execute commands with elevated privileges |
| groupadd | Create security groups |
| useradd | Create user accounts |
| usermod | Modify user accounts and group membership |
| id | Verify user identity and group membership |
| getent | Retrieve system database entries |
| chgrp | Modify group ownership |
| sudo -u | Execute commands as another user |
| bash -c | Execute a Bash command string |
| gpasswd -d | Remove a user from a group |

### Security Findings

The confidential file initially had permissions of 664, allowing read access to other users who could reach the file.

Permissions were restricted to 600 to limit ordinary access to the file owner.

Group ownership was subsequently assigned to cybersec, and permissions were changed to 640 to provide authorized read-only access.

Testing confirmed that the analyst could read the file when authorized but could not modify its contents. After group membership was revoked, a new access attempt was successfully denied.

### Security Control Validation

| Security Test | Result |
|---|---|
| File permission hardening | PASS |
| User and group creation | PASS |
| Unauthorized read prevention | PASS |
| Authorized group read access | PASS |
| Unauthorized modification prevention | PASS |
| Data integrity verification | PASS |
| Access revocation | PASS |
| Continued owner access | PASS |

### Cybersecurity Concepts Demonstrated

- Principle of Least Privilege (PoLP)
- Identity and Access Management (IAM)
- Discretionary Access Control (DAC)
- Group-Based Access Control
- Data Confidentiality
- Data Integrity
- Security Hardening
- Employee Offboarding
- Security Control Validation

### Screenshots

#### Kali Linux Environment Verification

![Kali Linux Environment](lab-07-vm-environment-verification.png)

#### File Permission Hardening

![Permission Hardening](lab-file-access-control-01-permission-hardening.png)

#### User and Group Management

![User and Group Management](lab-file-access-control-02-user-group-management.png)

#### Unauthorized Access Denied

![Unauthorized Access Denied](lab-file-access-control-03-unauthorized-access-denied.png)

#### Authorized Group Access

![Authorized Group Access](lab-file-access-control-04-authorized-group-access.png)

#### Unauthorized Modification Denied

![Unauthorized Modification Denied](lab-file-access-control-05-unauthorized-modification-denied.png)

#### Access Revocation

![Access Revocation](lab-file-access-control-06-access-revocation.png)

### Conclusion

Successfully implemented and validated Linux access controls in a simulated corporate environment. This lab demonstrated the ability to manage user identities, configure secure file permissions, enforce least privilege, prevent unauthorized modifications, and revoke access when permissions are no longer required.

All planned security control tests passed.

---
