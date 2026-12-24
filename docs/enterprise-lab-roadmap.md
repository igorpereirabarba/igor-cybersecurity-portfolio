# Enterprise lab | From a clean RHEL host to a verified incident

[Blueprint](enterprise-lab-blueprint.md) · [First ticket · LAB-001](https://github.com/igorpereirabarba/igor-cybersecurity-portfolio/issues/1) · [Host inventory guide](#host-inventory-guide)

**Starting point, December 23, 2026.** The previous Ubuntu environment was wiped during the move to Red Hat Enterprise Linux (RHEL). The earlier Splunk and Sysmon work remains a portfolio case study. This build starts from scratch. It assumes no working collector, saved configuration, indexed events or endpoint agent.

**First decision.** Can the current host run one small, isolated Linux virtual machine while leaving the host usable? Host validation is pending. The pilot uses existing hardware with a $0 spending target. Monitoring comes later.

## Proposed architecture

The pilot needs just the host, a private virtual network and one disposable guest. The dashed lines show additions after the pilot passes review. Boxes represent planned roles. No guest or service is claimed to be running.

```mermaid
flowchart TD
    H["RHEL host"] --> V["KVM and libvirt"]
    V --> N["Isolated virtual network"]
    N --> P["Linux pilot VM"]
    N -.-> W["Windows endpoint"]
    N -.-> L["Linux log server"]
    N -.-> D["Identity and DNS"]
    W -->|"Security and Sysmon logs"| L
    R["Offline synthetic events"] -.-> L
```

- **Host.** KVM provides hardware-assisted virtualization. Libvirt manages guests and virtual networks. Start with one pilot guest, provisionally 2 virtual CPUs, 2 GiB RAM and a 16 GiB virtual disk. Revisit these estimates after the inventory and guest OS selection. Allow space for installation media, growth, a recovery copy and normal host usage.
- **Boundary.** Use a dedicated libvirt network with no forwarding, no physical bridge and no second network adapter. Guests on this network can still reach each other and potentially the host. Review host services and firewall policy separately. Keep employer networks, devices, credentials and data outside the lab.
- **Monitoring rebuild.** Reassess supported versions and licensing before choosing a Splunk deployment. Build a fresh receiver on a suitable Linux guest and configure a forwarder on a separate Windows guest. Collect Windows Security and Sysmon Operational as distinct channels. Windows Security auditing produces event 4625. Use Sysmon for additional process context.
- **Capacity fallback.** If only the pilot fits, keep the lab small. Analyze synthetic event files offline while planning storage or memory changes. A successful file import proves parsing only. Live collection needs its own end-to-end test.

## Milestones and evidence

| Stage | Responsible team | Evidence needed to finish |
| --- | --- | --- |
| 0 · Inventory | EndpointOps | Record host capabilities privately and explain a pilot or hold recommendation. A reviewer checks the reasoning. |
| 1 · Isolated pilot | NetworkOps and EndpointOps | Validate KVM, boot one Linux guest and demonstrate recovery from a reversible test change. Check adapter count, guest routes, network forwarding and host exposure. |
| 2 · Identity | EndpointOps and NetworkOps | With suitable licenses and capacity, join a Windows test guest to a lab directory. Verify DNS resolution and policy application with a synthetic user. |
| 3 · Monitoring | BlueOps | Install the new logging stack. Match one fresh Windows Security record and one Sysmon record to their indexed copies by source, channel, time and record ID. |
| 4 · Incident review | RedOps and BlueOps | Replay a labeled synthetic dataset offline. Compare a normal baseline with an anomalous sequence and record any false positives. |
| 5 · Remediation | EndpointOps and NetworkOps | Correct a deliberately misconfigured lab setting, verify expected connectivity and collect before-and-after evidence. BlueOps confirms telemetry still arrives. |
| 6 · Automation | Engineering | Automate a tested manual check. Validate it against good and bad synthetic inputs in GitHub Actions and document how to revert it. |

Later work can add routing, VLANs, PowerShell, a local Python API and a dashboard as real needs emerge. Evaluate cloud and device-management services only after reviewing access, cost and cleanup. Kali Linux can be used offline for Linux fundamentals and analysis of synthetic captures.

## Host inventory guide

[LAB-001](https://github.com/igorpereirabarba/igor-cybersecurity-portfolio/issues/1) is a read-only capacity assessment. In enterprise operations this check helps prevent a new workload from exhausting a shared host or filling its system disk. Use a regular Bash terminal on the personal RHEL host. This step requires no installations, elevated privileges or configuration changes.

```bash
cat /etc/redhat-release
LC_ALL=C lscpu | grep -E '^(CPU\(s\)|Virtualization):'
if test -c /dev/kvm; then echo "KVM device present"; else echo "KVM device missing"; fi
free -h
df -h --output=size,avail /var/lib
rpm -q qemu-kvm libvirt virt-install
```

| Check | How to interpret it | If the result is unexpected |
| --- | --- | --- |
| `cat` | Reads the OS release label from disk. Choose instructions for the installed release. | Check `/etc/os-release` and verify which OS booted. |
| `lscpu` and `grep -E` | The locale setting standardizes labels. The filter keeps logical CPU count and the reported virtualization extension. | If the extension line is absent, inspect the unfiltered output locally. Leave firmware unchanged. |
| `test -c` | Checks for a character device that exposes KVM to programs. This is one part of VM readiness. | Record a missing device. Review the running kernel and KVM modules before considering firmware or permission changes. |
| `free -h` | The **available** column estimates how much memory can support new work without swapping. Compare it with the planned guest size and leave room for the host. | Repeat during typical use if the reading looks unusually low. |
| `df` | Reports capacity and available space on the filesystem containing `/var/lib`. | If the VM image pool uses another mount, measure that path separately before creating any disk. |
| `rpm -q` | Queries the local package database for QEMU, libvirt and the guest installer. The result describes packages only. | Record any missing components for the next ticket. Do not install them during inventory. |

**Checkpoint.** The CPU reports VT-x but the KVM device is missing. Which layer have you verified, and which layer would you investigate next?

### Evidence and review

Keep raw host output in private notes. A public issue update can be as short as the following template.

- **Decision** — Pilot proposed or on hold.
- **Reason** — General constraint and how it affects the pilot.
- **Next check** — One action that would confirm or change the decision.
- **Lesson** — One distinction you can explain without a command reference.
- **QA** — Pending until a separate reviewer compares the evidence with the decision.

The product owner sets priorities and accepts reviewed work. The CIO reviews design impact. The CFO checks cost and capacity. The project manager tracks dependencies and issues. The implementer performs the hands-on work. A separate QA reviewer verifies the expected result and records any gaps. A committed plan by itself does not close a ticket.

For each later change, record the objective, prerequisites, diagram, commands and rationale, expected versus observed results, failure symptoms, troubleshooting, rollback, security implications and lessons learned. Publish only synthetic examples or sanitized summaries. Never post raw host logs, sensitive identifiers or credentials.

## Technical references

- [Red Hat · Preparing RHEL 10 to host virtual machines](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/configuring_and_managing_linux_virtual_machines/preparing-rhel-to-host-virtual-machines)
- [libvirt · Isolated network configuration](https://libvirt.org/formatnetwork.html#isolated-network-config)
- [Microsoft · Windows Security event 4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
- [Microsoft Sysinternals · Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
