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
---

# Lab 6 – Network Security Monitoring and Incident Response

## Project Overview

This lab demonstrates a simulated cybersecurity incident investigation using Kali Linux in a VirtualBox environment.

The investigation involved establishing a system baseline, detecting a network service, investigating running processes, analyzing HTTP traffic, performing incident containment, and verifying digital evidence integrity using SHA-256 hashing.

## Lab Environment

- Operating System: Kali Linux
- Virtualization Platform: VirtualBox
- Shell: Zsh
- HTTP Server: Python 3.13.9
- Target Address: 127.0.0.1
- Target Port: 8086
- Investigation Date: December 26, 2026
- Environment: Authorized and controlled local simulation

## Lab Objectives

- Establish a network security baseline.
- Detect active network services.
- Investigate process ownership and execution paths.
- Analyze HTTP responses and server logs.
- Identify potential security risks.
- Perform incident containment.
- Collect and preserve digital evidence.
- Verify evidence integrity using SHA-256.

## Tools and Commands Used

| Command | Purpose |
|---|---|
| pwd | Display current working directory |
| mkdir | Create directories |
| ls | List files and directories |
| ss | Inspect network sockets |
| ps | Investigate running processes |
| python3 | Launch a controlled HTTP service |
| curl | Generate HTTP requests |
| cat | Display file contents |
| grep | Filter security logs |
| tr | Translate characters |
| tee | Display and save command output |
| kill | Send a process termination signal |
| date | Record investigation timestamps |
| sha256sum | Generate and verify evidence hashes |

## Step 1 – System Baseline

Established a baseline of the Kali Linux virtual machine before introducing the simulated network service.

### Findings

- Loopback address: 127.0.0.1
- Virtual machine network address: 10.0.2.15
- Disk utilization: 82%
- Available disk space: approximately 5.2 GB
- No listening TCP sockets detected.

Baseline results were preserved in:

`evidence/baseline.txt`

### Screenshot

![System Baseline](lab-6-01-baseline.png)

## Step 2 – Network Service Detection

Launched a controlled Python HTTP server bound exclusively to the loopback interface.

Command:

```bash
python3 -u -m http.server 8086 --bind 127.0.0.1 --directory www
```

Detected the listening service using:

```bash
ss -lntp | grep ':8086'
```

### Findings

- Application: Python3
- Protocol: TCP
- Port: 8086
- Bind address: 127.0.0.1
- Original PID: 15447
- PID after system restart: 2400
- Service status: LISTEN

The service was restarted following a system reboot. The updated process ID and listener information were recorded.

### Screenshot

![Network Service Detection](lab-6-02-service-detection.png)

## Step 3 – Process Investigation

Investigated the detected process to determine its ownership, executable location, working directory, and command-line arguments.

Commands:

```bash
ps -fp "$LAB_PID"

ls -l "/proc/$LAB_PID/exe" "/proc/$LAB_PID/cwd"

tr '\0' ' ' < "/proc/$LAB_PID/cmdline"
```

### Findings

| Attribute | Result |
|---|---|
| Process ID | 2400 |
| Parent Process ID | 1477 |
| Process Owner | haxxedup |
| Executable | /usr/bin/python3.13 |
| Working Directory | /home/haxxedup/cybersecurity-labs/lab-6 |
| Process Start Time | 19:23 |
| Terminal | pts/0 |
| CPU Utilization | 0% |

The executable location and command-line arguments were consistent with the authorized HTTP server simulation.

### Screenshot

![Process Investigation](lab-6-03-process-investigation.png)

## Step 4 – HTTP Traffic and Log Analysis

Generated successful and unsuccessful HTTP requests to evaluate server behavior and analyze recorded network activity.

Commands:

```bash
curl -i http://127.0.0.1:8086/

curl -i http://127.0.0.1:8086/missing.txt

cat evidence/http.log

grep -E 'GET|404' evidence/http.log
```

### HTTP Response Findings

| Attribute | Successful Request | Failed Request |
|---|---|---|
| Resource | / | /missing.txt |
| Status Code | 200 | 404 |
| Response Size | 30 bytes | 335 bytes |
| Source IP | 127.0.0.1 | 127.0.0.1 |
| Local Time | 19:44:11 | 19:50:09 |
| Outcome | Successful | File Not Found |

### Actual Server Logs

```text
127.0.0.1 - - [26/Dec/2026 19:44:11] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [26/Dec/2026 19:50:09] code 404, message File not found
127.0.0.1 - - [26/Dec/2026 19:50:09] "GET /missing.txt HTTP/1.1" 404 -
```

Log filtering successfully identified three relevant entries.

The 404 response was intentionally generated and did not independently indicate malicious activity.

### Screenshots

![HTTP Response Analysis](lab-6-04-http-analysis.png)

![HTTP Log Analysis](lab-6-04-http-log-analysis.png)

## Step 5 – Incident Containment

Simulated the containment of an unauthorized network service by verifying its identity, terminating the process, and independently validating the results.

Commands:

```bash
ps -fp "$LAB_PID"

kill "$LAB_PID"

ps -p "$LAB_PID"

ss -lntp | grep ':8086'

curl --max-time 3 -i http://127.0.0.1:8086/

ss -lntp | tee evidence/post-containment.txt
```

### Containment Results

| Verification Method | Result |
|---|---|
| Process termination | Successful |
| PID 2400 verification | No longer running |
| Port 8086 verification | No listener detected |
| HTTP accessibility | Connection failed |
| TCP listening baseline restoration | Verified |

### Actual Connection Test

```text
curl: (7) Failed to connect to 127.0.0.1 port 8086 after 0 ms: Could not connect to server
```

The simulated service was successfully contained.

### Screenshot

![Incident Containment](lab-6-05-containment.png)

## Step 6 – Digital Evidence Preservation and Integrity Verification

Recorded the investigation timestamp and generated SHA-256 hashes for all collected evidence files.

Commands:

```bash
date -Is | tee evidence/completed-at.txt

sha256sum evidence/*.txt evidence/http.log > evidence/SHA256SUMS

cat evidence/SHA256SUMS

sha256sum -c evidence/SHA256SUMS
```

### Recorded Completion Timestamp

```text
2026-12-26T20:46:35-05:00
```

### Evidence Integrity Results

| Evidence File | Verification |
|---|---|
| baseline.txt | PASS |
| command-line.txt | PASS |
| completed-at.txt | PASS |
| http-missing.txt | PASS |
| http-sucess.txt | PASS |
| listener.txt | PASS |
| post-containment.txt | PASS |
| process-paths.txt | PASS |
| process.txt | PASS |
| service-pid.txt | PASS |
| http.log | PASS |

Total evidence files verified: 11

Integrity verification success rate: 100%

### Baseline Comparison

The baseline and post-containment evidence files produced identical SHA-256 hashes:

```text
14f4ea5bdea2bd6f8d856ec28619243555e53de100d4bca155a751876e97a843
```

This provides strong evidence that both files contained identical data and that the recorded TCP listening state returned to its original baseline.

### Screenshot

![Evidence Integrity Verification](lab-6-06-evidence-integrity.png)

## Security and Vulnerability Assessment

### Finding 1 – Server Version Information Disclosure

- Severity: Informational
- Observed Header: SimpleHTTP/0.6 Python/3.13.9
- Risk: Software version disclosure could assist vulnerability research and reconnaissance.
- Recommendation: Minimize unnecessary software version disclosure in production environments.

### Finding 2 – Unencrypted HTTP Communication

- Severity: Informational in this lab
- Potential Production Risk: Exposure of sensitive information transmitted without encryption.
- Recommendation: Use HTTPS and appropriate TLS configurations for production services.

### Finding 3 – Potential Unauthorized Network Service

- Severity: Simulated security finding
- Observed Service: Python HTTP server on TCP port 8086.
- Potential Risk: Unauthorized services may increase a system's attack surface.
- Recommendation: Maintain an approved service inventory and investigate unexpected listening ports.

No actual exploitation or unauthorized external access was observed. The service was intentionally launched and restricted to localhost.

## Incident Response Report

| Incident Attribute | Details |
|---|---|
| Incident ID | LAB-006 |
| Classification | Simulated Unauthorized Network Service |
| Environment | Kali Linux Virtual Machine |
| Investigation Date | December 26, 2026 |
| Affected Port | TCP 8086 |
| Investigated Process | Python3 HTTP Server |
| Process ID | 2400 |
| Source Address | 127.0.0.1 |
| Actual Malicious Activity | None observed |
| Containment Status | Successful |
| Evidence Integrity | 11/11 verified |
| Incident Status | Closed – Simulation Complete |

### Executive Summary

A controlled network service was introduced into a Kali Linux virtual machine to simulate the detection and investigation of an unauthorized service.

The investigation identified the listening port, associated process, process ownership, executable location, and HTTP activity.

The service was successfully terminated, and containment was independently verified through process inspection, socket inspection, and HTTP connection testing.

All 11 collected evidence files passed SHA-256 integrity verification. The original recorded TCP listening state was restored.

### Incident Response Timeline

| Local Time | Activity |
|---|---|
| 18:45 | System baseline recorded |
| 19:23 | HTTP service restarted |
| 19:32 | Executable and working directory investigated |
| 19:44:11 | Successful HTTP request recorded |
| 19:50:09 | Failed HTTP request recorded |
| By 20:39 | Containment verified |
| 20:46:35 | Completion timestamp recorded |
| By 21:09 | Evidence integrity verification confirmed |

All times are Eastern Standard Time.

### Remediation Recommendations

- Regularly monitor listening network ports.
- Maintain an inventory of authorized services.
- Investigate unexpected processes and executable paths.
- Restrict unnecessary network exposure.
- Apply least privilege principles.
- Use encrypted communication where appropriate.
- Centralize and monitor security logs.
- Preserve incident evidence and trusted reference hashes.
- Verify containment using multiple independent methods.

## Skills Demonstrated

- Linux System Administration
- Network Security Monitoring
- Network Service Enumeration
- Process Investigation
- HTTP Traffic Analysis
- Security Log Analysis
- Threat Assessment
- Incident Response
- Incident Containment
- Digital Forensics Fundamentals
- Cryptographic Hashing
- Evidence Integrity Verification
- Technical Troubleshooting
- Security Documentation

## Lessons Learned

- Process IDs can change following service restarts.
- Process identity should be verified before termination.
- HTTP 404 responses do not automatically indicate malicious activity.
- Source IP addresses identify where network requests originate.
- Successful containment requires independent verification.
- SHA-256 hashes are determined by file contents rather than filenames or timestamps.
- Hash verification detects changes relative to a trusted reference.
- Manually executing Linux commands improves command familiarity and troubleshooting skills.

## Conclusion

Successfully completed an end-to-end simulated cybersecurity incident investigation, demonstrating practical skills applicable to SOC operations, incident response, Linux security monitoring, and digital forensics.

All six investigation stages were completed, the simulated network service was successfully contained, and all 11 evidence files passed integrity verification.

**Lab Status: COMPLETE**

---
