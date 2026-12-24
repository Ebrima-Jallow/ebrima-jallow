# Hi, I'm Ebrima 

**Security Operations & Incident Response · moving from AWS data center operations into SOC**

GIAC GCIH and GSEC certified, with 3+ years in IT infrastructure. I currently support 24/7 production operations as a Data Center Operations Technician III at AWS. I learn by building labs, breaking them, and writing them up the way I'd document a real case: evidence, pivots, IOCs, ATT&CK mapping and the detections I'd write next time.

Northern Virginia  
GIAC GCIH · GSEC · GFACT  
B.Tech Computer Engineering (Minor in Cybersecurity), Delhi Technological University  
IEEE paper: *An Improved Intrusion Detection System*

## Security labs

### [Malware Analysis Lab](https://github.com/ebrima-jallow/malware-analysis-lab)

Building an isolated lab for taking malware apart, and showing what a SOC would see.

| Write-up | What it covers | Blog |
| --- | --- | --- |
| [How to install FLARE-VM on Windows 10](https://github.com/ebrima-jallow/malware-analysis-lab/blob/main/00-lab-setup/part-1-flare-vm.md) | Windows 10 analysis VM, FLARE-VM, Sysmon | [Medium](https://ebrima-jallow.medium.com/how-to-install-flare-vm-on-windows-10-malware-lab-part-1-8e2a90c103aa) |
| [How to set up INetSim on REMnux](https://github.com/ebrima-jallow/malware-analysis-lab/blob/main/00-lab-setup/part-2-fake-internet.md) | Host-only network, REMnux, a fake internet | [Medium](https://ebrima-jallow.medium.com/how-to-set-up-inetsim-on-remnux-malware-lab-part-2-4b37c3e3cda9) |

### [Incident Response Labs](https://github.com/ebrima-jallow/incident-response-labs)

Investigations written up as cases, each with a kit so you can rebuild it yourself.

| Write-up | What it covers | Blog |
| --- | --- | --- |
| [Hunting Backdoors on a Live Windows Host with PowerShell](https://github.com/ebrima-jallow/incident-response-labs/tree/main/01-powershell-live-investigation) | Live Windows triage, persistence hunting, baseline diffing, decoding `-enc` PowerShell | [Medium](https://ebrima-jallow.medium.com/hunting-three-backdoors-on-a-live-windows-host-with-powershell-2495661b1a06) |

## Infrastructure and automation

| Project | What it covers |
| --- | --- |
| [Active Directory Home Lab](https://github.com/ebrima-jallow/Active-directory-home-lab) | Two-DC Windows Server 2022 domain, OU design, GPO hardening, replication troubleshooting |
| [PowerShell Sysadmin Toolkit](https://github.com/ebrima-jallow/Powershell-sysadmin-toolkit) | AD lifecycle, patch compliance, service and disk monitoring scripts |

## Skills

**Shown in my repos** (each links to the work):

- **Live Windows triage and persistence hunting:** Run keys, services, scheduled tasks, local accounts, baseline diffing, process ancestry, decoding `-enc` PowerShell ([lab 01](https://github.com/ebrima-jallow/incident-response-labs/tree/main/01-powershell-live-investigation))
- **IOC documentation and MITRE ATT&CK mapping** ([lab 01](https://github.com/ebrima-jallow/incident-response-labs/tree/main/01-powershell-live-investigation))
- **Active Directory, Group Policy, DNS and replication troubleshooting** ([AD home lab](https://github.com/ebrima-jallow/Active-directory-home-lab))
- **PowerShell automation** ([AD lab scripts](https://github.com/ebrima-jallow/Active-directory-home-lab/tree/main/scripts), [toolkit](https://github.com/ebrima-jallow/Powershell-sysadmin-toolkit))

**Used in SANS coursework (SEC504, SEC401) or at work, not yet written up here:**

- **Log sources:** Sysmon, Windows event logs, web access and proxy logs, PCAP
- **Tools:** Wireshark, Zeek, RITA, Hayabusa, Sysinternals (Autoruns, Procmon), Nmap, Metasploit, Burp Suite
- **Scripting and systems:** Python, Bash, Linux
- **Networking:** TCP/IP, DNS, DHCP, layer 1/2 troubleshooting, Cisco, Ubiquiti UniFi

## In progress

- Home SIEM lab with tested Sigma, SPL and KQL detections
- Attack-and-detect lab on the AD domain (Kerberoasting, password spraying, privileged group changes)
- AWS cloud incident response lab (CloudTrail, GuardDuty)

## Contact

[LinkedIn](https://www.linkedin.com/in/ebrima-jallow1/) · [Medium](https://ebrima-jallow.medium.com/)
