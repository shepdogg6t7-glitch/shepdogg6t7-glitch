# Kelvin Shepherd

**Aspiring SOC Analyst / Data Governance & DLP** | Home lab builder | Networking, Security Operations, and GRC

I'm building hands-on experience in security operations, Linux security, networking, GRC, and data governance. I'm targeting SOC Analyst, data governance/DLP, junior security engineering, and IT security roles.

> **Cost note:** The SOC and networking labs featured here can be explored on local hardware with free software; they do not require paid cloud hosting. Optional Azure/AKS projects can incur charges if provisioned, so review pricing before deploying them.

## Featured projects

### Security Operations — Wazuh Home Lab

[Wazuh Home Lab](https://github.com/shepdogg6t7-glitch/wazuh-home-lab) — A local Wazuh 4.9.0 single-node SIEM (Indexer/Manager/Dashboard) on Docker/WSL2 with an enrolled Ubuntu 22.04 endpoint.

- Built and validated custom SSH brute-force detection (`100100`, 5+ invalid users/60s, T1110.001) and follow-on successful-login detection (`100101`, T1078).
- Hardened default credentials, scripted backups of 14 volumes (~30 s/~1.2 MB, 30-day retention), and documented 10 milestones plus WSL/credential-rotation gotchas.
- Includes raw alert samples, dashboard screenshots, and step-by-step lab notes.

### GRC & Data Governance — Lone Star Logistics

[Lone Star Logistics — GRC & Data Governance Portfolio](https://github.com/shepdogg6t7-glitch/lone-star-logistics-grc-portfolio) — A populated simulated 3PL GRC program with a closed loop between policy, risk, and technical assurance.

- ISO/IEC 27001:2022 gap assessment across 15 Annex A controls; TX-RAMP Level 2 mapping across 17 control families; supplier due diligence; enterprise risk register with Closed/Accepted/Open findings.
- Authored access control, incident response, and vendor risk policies; wrote 4 Python validators and 30 automated GitHub Actions tests.
- Includes a hardening audit, incident response register, and a real Cisco Packet Tracer network/troubleshooting lab. The underlying Packet Tracer build is in [Lone-Star-Logistics-Network-Upgrade-Cisco-Packet-Tracer](https://github.com/shepdogg6t7-glitch/Lone-Star-Logistics-Network-Upgrade-Cisco-Packet-Tracer). Scope boundaries and simulated findings are documented.

### HIPAA/GRC — Lone Star Occupational Health Clinic

[Lone Star Occupational Health Clinic — HIPAA/GRC Portfolio](https://github.com/shepdogg6t7-glitch/lone-star-clinic-hipaa-grc) — A fictional 10-staff occupational health clinic portfolio with a risk register, an R-005 EHR downtime SOP, a tabletop, an R-003 access review, and an R-004 fax incident.

- 10-risk register with HIPAA references, inherent likelihood/impact scoring, assumed controls, planned treatment, and owners.
- Draft R-005 SOP: 10-minute downtime trigger, 0730 walk-in surge, paper forms, 2-hour acute / 12-hour routine reconciliation, second-person verification, form accountability, and six-month drills.
- R-005 tabletop, R-003 access review, and R-004 fax incident artifacts; all documents are fictional portfolio examples.

### Linux, Networking, and GRC Labs

[Linux Networking + GRC Hands-On Labs](https://github.com/shepdogg6t7-glitch/shep_linux-netsec-grc-labs) — Eight completed labs on a real Ubuntu/Debian WSL2 box, mapped to CompTIA Network+ objectives and CIS/NIST CSF 2.0/ISO 27001:2022.

- Network+ diagnostics, subnetting, packet capture, and firewall labs with real command output; GRC audit/hardening, a populated risk register, and control crosswalks.
- Diagnosed real findings: ufw loopback ACCEPT precedence and the WSL2 auditd kernel limitation, with compensating controls documented.
- Includes security posture, threat model, and focused NIST SP 800-53 documentation.

### Homelab — Docker/Portainer and Self-Hosted Services

A consolidated homelab across [docker-portainer](https://github.com/shepdogg6t7-glitch/docker-portainer-homelab), [uptime-kuma](https://github.com/shepdogg6t7-glitch/uptime-kuma-homelab), [vaultwarden](https://github.com/shepdogg6t7-glitch/vaultwarden-homelab), and [nginx-proxy-manager](https://github.com/shepdogg6t7-glitch/nginx-proxy-manager-homelab).

- Deployed Portainer stacks on WSL2/Ubuntu 22.04; Uptime Kuma healthy and HTTP 500 down/alert tests; Vaultwarden persistent-volume password manager with backups; Nginx Proxy Manager reverse proxy/TLS.
- Documented named volumes, port 80/docker.backend conflicts, local-only exposure, and $0 recurring cost. Also documented a Docker Desktop Kubernetes (kind v1.36.1) setup, including an ErrImagePull/registry.k8s.io fix.

### Cloud and Software Projects

- [Azure Cost Watchdog](https://github.com/shepdogg6t7-glitch/azure-cost-watchdog) — Offline Azure cost audit, guardrails, and 110 tests.
- [AKS Platform](https://github.com/shepdogg6t7-glitch/aks-platform) — Terraform and Azure Kubernetes Service platform work; deploying cloud resources may incur charges.
- [AtlasOps](https://github.com/shepdogg6t7-glitch/atlasops) — Production-deployed (Dec 2026) FastAPI/Next.js/pgvector document intelligence platform with 34 tests, CI/CD, security, and observability.

## Skills and tools

- **Security operations:** Wazuh 4.9 SIEM, custom detection rules, SIEM alert validation, log analysis, endpoint monitoring, incident triage fundamentals
- **Networking:** TCP/IP, static and dynamic routing, OSPF, DHCP, VLANs, Cisco IOS, packet capture, firewall/ufw/iptables
- **Systems:** Ubuntu/Debian Linux, Windows 11, Docker, Portainer, WSL 2, Bash, Kubernetes/kind basics
- **Homelab/self-hosted:** Uptime Kuma, Vaultwarden, Nginx Proxy Manager, reverse proxy/TLS, persistent volumes/backups
- **Governance and risk:** risk registers, CIS Benchmarks, NIST CSF 2.0, NIST SP 800-53, ISO 27001:2022, TX-RAMP, supplier due diligence

## Professional background

I bring 28+ years of combined experience as a Navy Corpsman and Certified Peer Specialist, including Veteran-centered work in a Department of Veterans Affairs clinical setting. My work included active listening, mentorship and advocacy, helping Veterans navigate services, supporting wellness goals, facilitating groups, and using trained communication and de-escalation during difficult situations. I also worked as part of an interdisciplinary care team and followed professional ethics, confidentiality, and boundaries.

I'm making a career switch into IT and building cybersecurity/GRC experience through home labs. My previous work informs how I approach that learning: listen carefully, assess what's happening, communicate clearly, follow appropriate processes, and involve the right people when something needs escalation. Healthcare and peer-support crisis work is not cybersecurity incident response; those are distinct kinds of experience.

## Learning and certifications

- Cisco Networking Academy — Getting Started with Cisco Packet Tracer
- CompTIA Network+ (N10-009) — Currently studying
- CompTIA Security+ — Planned

## Other repositories

- [N10-009-Domain2-Study](https://github.com/shepdogg6t7-glitch/N10-009-Domain2-Study) — CompTIA Network+ study guide
- [docker-desktop-k8s-setup-log](https://github.com/shepdogg6t7-glitch/docker-desktop-k8s-setup-log) — Docker Desktop + Kubernetes setup notes (kind v1.36.1), including a failed image pull and registry fix

Archived/duplicate repositories (not active project links): `costwatchdog`, `costwatchdog-core`, `costwatchdog-python`, `AzureCloudCostWatchdog`, `enterprise-cybersecurity-grc-assessment`, `k_r_shepherd_linux-networking-fundamentals`, and the `gitmanual` fork.

## Contact

- GitHub: [@shepdogg6t7-glitch](https://github.com/shepdogg6t7-glitch)
- LinkedIn: [Kelvin Shepherd](https://www.linkedin.com/in/kelvin-shepherd-423a7a15/)
- Email: [KelvinShepherd@gmail.com](mailto:KelvinShepherd@gmail.com)
- Based in Texas; open to SOC Analyst, data governance/DLP, junior security engineering, and IT security roles.

*Building a home SOC, one project at a time.*