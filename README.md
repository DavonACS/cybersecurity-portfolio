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
---

---

## Lab 5 – Linux System Monitoring, Vulnerability Assessment & Incident Response

### Objective

Conduct a Linux system security assessment by examining operating system information, storage utilization, CPU and memory resources, hardware vulnerability status, and running processes.

Perform a simulated incident response investigation involving process detection, analysis, termination, and verification.

### Lab Environment

- Platform: Oracle VirtualBox
- Operating System: Kali GNU/Linux Rolling
- OS Version: 2025.4
- Kernel: 6.16.8+kali-amd64
- Architecture: x86_64
- Processor: AMD Ryzen 5 3600 6-Core Processor
- Virtual CPUs: 4
- RAM: 7.0 GiB
- Virtual Disk: 30.8 GiB
- Swap Space: 1.6 GiB
- Lab Type: Controlled Cybersecurity Simulation
- Completion Date: December 24, 2026

### 1. Operating System Identification

Created a dedicated lab directory and collected operating system and kernel information to establish a system security baseline.

**Commands Used:**

- `mkdir -p ~/cybersecurity-labs/lab-5`
- `cd ~/cybersecurity-labs/lab-5`
- `pwd`
- `uname -a`
- `cat /etc/os-release`

**Results:**

- Successfully created and verified the lab directory.
- Identified the Linux distribution and kernel version.
- Confirmed 64-bit system architecture.
- Established baseline operating system information.

**Security Relevance:**

Operating system enumeration assists with vulnerability identification, asset inventory, and patch management.

![Operating System Identification](./lab-5-system-information.png)

### 2. Disk Space and Storage Analysis

Examined filesystem utilization and identified available storage devices and partitions.

**Commands Used:**

- `df -h`
- `lsblk`

**Results:**

| Storage Attribute | Result |
|---|---|
| Virtual Disk Capacity | 30.8 GiB |
| Root Filesystem Size | 29 GiB |
| Used Storage | 22 GiB |
| Available Storage | 5.2 GiB |
| Filesystem Utilization | 82% |
| Swap Partition | 1.6 GiB |

**Security Assessment:**

The primary filesystem was operating at 82% utilization. Continued monitoring is recommended to prevent storage exhaustion, service interruptions, and insufficient capacity for security logging.

High disk utilization alone does not establish malicious activity.

![Disk Space Analysis](./lab-5-disk-space-analysis.png)

### 3. CPU and System Load Analysis

Collected processor specifications, virtualization information, hardware vulnerability status, and system load averages.

**Commands Used:**

- `lscpu`
- `uptime`

**Results:**

| CPU Attribute | Result |
|---|---|
| Processor | AMD Ryzen 5 3600 |
| Virtual CPUs | 4 |
| Architecture | x86_64 |
| System Uptime | 1 hour, 59 minutes |
| 1-Minute Load Average | 0.01 |
| 5-Minute Load Average | 0.07 |
| 15-Minute Load Average | 0.08 |

**Security Assessment:**

System load averages were low relative to the number of available virtual CPUs. No significant CPU resource pressure was observed during this measurement.

![CPU Analysis Part 1](./lab-5-cpu-memory-analysis-01.png)

![CPU Analysis Part 2](./lab-5-cpu-memory-analysis-02.png)

### 4. CPU Vulnerability Assessment

During CPU enumeration, the operating system reported several hardware vulnerability and mitigation statuses.

| Vulnerability | Reported Status |
|---|---|
| Meltdown | Not affected |
| Spectre V1 | Mitigation reported |
| Spectre V2 | Mitigation reported |
| Retbleed | Mitigation reported |
| Speculative Return Stack Overflow | Vulnerable |

#### Security Finding: Speculative Return Stack Overflow (SRSO)

- **CVE Identifier:** CVE-2023-20569
- **Detection Method:** Linux CPU vulnerability enumeration
- **Detection Command:** `lscpu`
- **Observed Status:** `Vulnerable: Safe RET, no microcode`
- **Assessment Status:** Further investigation required
- **Remediation Status:** Not performed

#### Vulnerability Description

Speculative Return Stack Overflow is a CPU speculative execution vulnerability affecting certain AMD processors. Under specific conditions, it may allow unauthorized disclosure of sensitive information through a side-channel attack.

#### Potential Security Impact

- Unauthorized information disclosure
- Potential exposure of privileged memory
- Compromise of system confidentiality

#### Recommended Remediation

- Review AMD processor security advisories.
- Verify available processor microcode updates.
- Review host BIOS/UEFI firmware updates.
- Apply applicable operating system and kernel security updates.
- Review hypervisor security updates and configuration.
- Reassess vulnerability status following remediation.

#### Assessment Conclusion

The guest operating system reported a potential CPU vulnerability. Host-level exposure and mitigation effectiveness require additional verification.

No vulnerability exploitation was performed, and no evidence of compromise was established.

**Reference:**

[NIST National Vulnerability Database – CVE-2023-20569](https://nvd.nist.gov/vuln/detail/CVE-2023-20569)

### 5. Memory Utilization Analysis

Examined available system memory and swap utilization.

**Command Used:**

`free -h`

**Results:**

| Memory Attribute | Result |
|---|---|
| Total RAM | 7.0 GiB |
| Used RAM | 1.1 GiB |
| Free RAM | 5.1 GiB |
| Available RAM | 6.0 GiB |
| Buffer/Cache | 1.1 GiB |
| Total Swap | 1.6 GiB |
| Swap Used | 0 bytes |

**Security Assessment:**

The system demonstrated sufficient available memory with no swap usage. No significant memory pressure was observed at the time of assessment.

![Memory Utilization](./lab-5-memory-usage.png)

### 6. Process Baseline Assessment

Examined a sample of running Linux processes to identify expected system activity.

**Command Used:**

`ps aux | head -n 15`

**Identified Processes:**

- `/sbin/init`
- `kthreadd`
- `kworker`
- `ksoftirqd`
- `rcu_preempt`

**Security Assessment:**

The displayed processes were consistent with normal Linux system and kernel operations. No obvious suspicious activity was identified within the limited process sample.

![Process Baseline](./lab-5-process-baseline.png)

### 7. Simulated Threat Detection

Created a harmless background process to simulate an unfamiliar process requiring investigation.

**Commands Used:**

- `sleep 3600 &`
- `ps aux | grep sleep`

**Detection Results:**

| Attribute | Result |
|---|---|
| Process ID | 67449 |
| Process Owner | haxxedup |
| Command | sleep 3600 |
| CPU Usage | 0.0% |
| Memory Usage | 0.0% |
| Start Time | 21:04 |
| Background Job | 1 |

Successfully identified the simulated process and distinguished it from the grep search process.

![Simulated Threat Detection](./lab-5-process-detection.png)

### 8. Process Investigation

Investigated the identified process to determine its ownership, parent process, executable location, and working directory.

**Commands Used:**

- `ps -fp 67449`
- `ls -l /proc/67449/exe`
- `ls -l /proc/67449/cwd`

**Investigation Results:**

| Attribute | Result |
|---|---|
| Process ID | 67449 |
| Parent Process ID | 48088 |
| Process Owner | haxxedup |
| Executable | /usr/bin/sleep |
| Working Directory | /home/haxxedup/cybersecurity-labs/lab-5 |
| Root Privileges | No |

**Security Assessment:**

The process was running under a standard user account and originated from a standard Linux executable directory. Its behavior was consistent with the controlled simulation.

![Process Investigation](./lab-5-process-investigation.png)

### 9. Process Termination and Verification

Performed controlled remediation by terminating the identified test process and verifying that it was no longer running.

**Commands Used:**

- `ps -fp 67449`
- `kill 67449`
- `ps -p 67449`
- `ps aux | grep '[s]leep'`

**Results:**

- Verified the identity of the target process before termination.
- Successfully sent the SIGTERM signal.
- Confirmed process termination.
- Verified that PID 67449 was no longer active.
- Confirmed no remaining matching sleep processes.

![Process Termination and Verification](./lab-5-process-termination.png)

### 10. Simulated Incident Response Report

| Incident Attribute | Details |
|---|---|
| Incident ID | LAB5-IR-001 |
| Incident Type | Simulated Suspicious Process |
| Classification | Controlled Security Exercise |
| Actual Threat Level | Benign |
| Affected System | Kali Linux Virtual Machine |
| Target Process | sleep 3600 |
| Process ID | 67449 |
| Detection Method | Linux Process Enumeration |
| Response Action | Controlled Process Termination |
| Verification | Successful |
| Incident Status | Closed |

#### Executive Summary

A controlled cybersecurity exercise was conducted to demonstrate the detection, investigation, and remediation of an unfamiliar Linux background process.

The process was identified through command-line enumeration. Evidence was collected to establish its ownership, parent process ID, executable location, and working directory before termination.

The process was successfully terminated, and subsequent verification confirmed that it was no longer running.

#### Incident Response Workflow

1. Preparation: Established a system and process baseline.
2. Detection: Identified the simulated background process.
3. Analysis: Examined process ownership and execution details.
4. Response: Terminated the verified test process.
5. Verification: Confirmed successful termination.
6. Documentation: Recorded evidence, findings, and response actions.

#### Lessons Learned

- Establish system baselines before investigating abnormal activity.
- Verify process identity before taking remediation action.
- Examine process ownership and executable locations.
- Collect relevant evidence before terminating processes.
- Verify that remediation actions were successful.
- Document security findings and recommended corrective actions.

### Tools and Commands Used

| Command | Purpose |
|---|---|
| mkdir | Create directories |
| cd | Navigate directories |
| pwd | Verify current directory |
| uname | Identify kernel and system information |
| cat | Display file contents |
| df | Examine filesystem utilization |
| lsblk | Identify storage devices and partitions |
| lscpu | Examine CPU and vulnerability information |
| uptime | Examine system uptime and load averages |
| free | Examine memory utilization |
| ps | Enumerate running processes |
| head | Limit displayed output |
| grep | Filter command output |
| sleep | Create a harmless test process |
| ls -l | Examine file and symbolic link information |
| kill | Send a signal to a process |
| clear | Clear terminal output |

### Skills Demonstrated

- Linux System Administration
- System Enumeration
- Security Baseline Assessment
- Disk and Memory Monitoring
- CPU Vulnerability Identification
- Vulnerability Assessment and Remediation Planning
- Process Enumeration and Analysis
- Threat Detection Simulation
- Incident Response
- Evidence Collection
- Remediation Verification
- Technical Security Documentation

### Conclusion

Successfully completed a Linux system monitoring and security assessment within a controlled virtual environment.

Demonstrated the ability to collect and interpret system information, identify potential security risks, investigate running processes, execute controlled remediation, and verify incident resolution.

This lab strengthened practical skills applicable to SOC operations, endpoint security monitoring, vulnerability management, and incident response.

### Ethical Disclaimer

All activities were performed within a personally controlled virtual laboratory environment for educational purposes. No real malware was deployed, no vulnerability was exploited, and no unauthorized systems were accessed.

**Lab Status: Completed**

---
