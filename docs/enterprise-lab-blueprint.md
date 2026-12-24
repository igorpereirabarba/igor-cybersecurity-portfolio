# Enterprise Lab Blueprint

This portfolio project models a small enterprise IT environment where infrastructure, endpoint management, networking, blue-team security, and red-team testing work together.

## Core Principle

Every feature must be understood, not just deployed. For each implementation, document:

1. What it is
2. Why it is used
3. What happens behind the scenes
4. How to verify it works
5. What happens when it fails

No real employer data, patient data, internal hostnames, credentials, or proprietary configuration is permitted in this lab. All users, systems, telemetry, and scenarios must be synthetic or personally owned.

## Departments

### BlueOps — Security Operations

Responsibilities:
- Windows and Linux telemetry
- Sysmon
- Splunk / SIEM ingestion and detections
- Failed-login and brute-force detection
- Suspicious PowerShell detection
- MITRE ATT&CK mapping
- Incident triage and response
- Vulnerability monitoring
- Detection tuning and validation

Example workflow:

Endpoint event -> Sysmon / native log -> collector -> Splunk -> detection -> BlueOps investigation -> remediation request -> verification

### EndpointOps — Endpoint & Identity Operations

Responsibilities:
- Windows endpoint deployment
- Intune / MDM concepts and lab workflows
- Active Directory / Entra ID concepts
- Users, groups, OUs, RBAC, and GPOs
- PowerShell automation
- Device compliance
- Certificates
- Patch and application management
- Troubleshooting and remediation

### NetworkOps — Network Engineering

Responsibilities:
- IPv4 addressing
- Subnetting
- VLANs
- Trunks
- Inter-VLAN routing
- ACLs
- Routing and switching
- DNS and DHCP
- Packet captures
- Firewall and segmentation concepts
- Network troubleshooting

Goal: build enough hands-on networking experience that CCNA study becomes reinforcement rather than first exposure.

### RedOps — Offensive Security Lab

Responsibilities:
- Kali Linux lab environment
- Reconnaissance against owned lab systems
- Service enumeration
- Vulnerability validation
- Web and host testing in isolated lab environments
- Password-auditing exercises on test accounts
- Attack simulation for BlueOps detections
- Evidence collection and post-exercise documentation

RedOps exists to create safe, authorized telemetry for BlueOps and to teach how attacker behavior appears from both sides.

Example exercise:

RedOps performs a controlled password-spraying simulation against lab accounts -> Windows logs failed authentication events -> telemetry reaches Splunk -> BlueOps detection fires -> analyst investigates source, user, timing, and pattern -> EndpointOps applies approved remediation -> BlueOps verifies recovery.

## Shared Engineering

- Backend: Python / FastAPI
- Frontend: React / Next.js
- Database: PostgreSQL
- Containers: Docker / Docker Compose
- Infrastructure as Code: Terraform later
- CI/CD: GitHub Actions
- Automation: Python, PowerShell, Bash
- Documentation: runbooks, diagrams, troubleshooting notes, lessons learned

## Leadership / Oversight

CEO / Product Owner
  -> CIO / Chief Architect
  -> CFO / Scope & Resource Control
  -> Project Manager
  -> Supervisor / QA
  -> BlueOps, EndpointOps, NetworkOps, RedOps, Engineering

Nobody approves their own work. Builders implement, QA validates, architecture reviews technical impact, and product ownership accepts completed work.

## Documentation Standard

Each lab or feature should capture:

- Objective
- Architecture
- Prerequisites
- Implementation
- Commands / code used
- Explanation of important lines
- Validation
- Failure / troubleshooting notes
- Security implications
- Lessons learned
- Screenshots using only synthetic or personal-lab data

## Long-Term Goal

Build, operate, attack, defend, troubleshoot, automate, and document a realistic enterprise lab over weeks and months while steadily expanding hands-on experience across cybersecurity, systems administration, endpoint management, networking, Linux, cloud, and automation.
