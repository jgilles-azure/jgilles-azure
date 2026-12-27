<h1 align="center">Hi, I'm Jeff Gilles 👋</h1>
<h3 align="center">Cloud-focused Systems Engineer · Azure · Identity · Networking · PowerShell</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/jeff-jean-gilles-965297183"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/AZ--104-In%20Progress-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="AZ-104 In Progress">
  <img src="https://img.shields.io/badge/Location-New%20York-555?style=for-the-badge" alt="New York">
</p>

---

### 🧭 About me

I'm a Systems Engineer at a managed service provider, supporting businesses and public-sector organizations across **Azure, Microsoft 365, Entra ID, Windows Server/AD, and enterprise networking**. Day to day I troubleshoot hybrid identity, manage Azure infrastructure, harden firewalls, and document networks end to end.

I'm working toward a **cloud engineering** role. This GitHub is where I publish the tools, labs, and automation I build along the way.

- 🔭 **Currently building:** more AZ-104/AZ-700 networking tools and labs
- 📚 **Currently studying:** Microsoft Certified: Azure Administrator Associate (AZ-104)
- 🌱 **Next up:** Infrastructure as Code with Bicep and Terraform, plus Azure networking labs
- 🧰 **How I work:** evidence first, verify before changing anything, and document it so the next engineer doesn't have to guess

---

### 🛠️ Tech stack

**Cloud & Identity**

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Entra ID](https://img.shields.io/badge/Entra%20ID-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-D83B01?style=flat-square&logo=microsoftoffice&logoColor=white)
![Exchange Online](https://img.shields.io/badge/Exchange%20Online-0078D4?style=flat-square&logo=microsoftexchange&logoColor=white)
![Intune](https://img.shields.io/badge/Intune-0078D4?style=flat-square&logo=microsoft&logoColor=white)

**Infrastructure & Networking**

![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D6?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-003366?style=flat-square&logo=windows&logoColor=white)
![SonicWall](https://img.shields.io/badge/SonicWall-FF6600?style=flat-square)
![UniFi](https://img.shields.io/badge/UniFi-0559C9?style=flat-square&logo=ubiquiti&logoColor=white)
![Veeam](https://img.shields.io/badge/Veeam-00B336?style=flat-square&logo=veeam&logoColor=white)

**Automation & Tooling**

![PowerShell](https://img.shields.io/badge/PowerShell%207-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Microsoft Graph](https://img.shields.io/badge/Microsoft%20Graph-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

### 📂 Featured projects

| Project | Description | Tech |
|---|---|---|
| ✅ [**ghostscout**](https://github.com/jgilles-azure/ghostscout) | Windows app for onsite network discovery. Listens before it scans, finds the switch port you are on, and builds a report grouped by VLAN and device type. 60+ self-test checks before every install. | PowerShell 7, WPF, LLDP/CDP, VLANs |
| ✅ [**azure-labs**](https://github.com/jgilles-azure/azure-labs) | Hands-on AZ-104 labs deployed as code with Bicep, each with a diagram, a deploy/verify/cleanup script and exam notes. Lab 01: hub-spoke VNet peering with NSG traffic control. | Azure, Bicep, PowerShell |
| ✅ [**powershell-toolkit**](https://github.com/jgilles-azure/powershell-toolkit) [![lint](https://github.com/jgilles-azure/powershell-toolkit/actions/workflows/lint.yml/badge.svg)](https://github.com/jgilles-azure/powershell-toolkit/actions/workflows/lint.yml) | Five read-only troubleshooting scripts: network path testing, Windows health reports, stale AD accounts, mailbox forwarding (BEC) audit, M365 license review. Linted in CI on every push. | PowerShell, Graph, EXO, GitHub Actions |
| ✅ [**nsg-rule-simulator**](https://github.com/jgilles-azure/nsg-rule-simulator) · [**▶ live demo**](https://jgilles-azure.github.io/nsg-rule-simulator/) | Browser tool that runs a test packet through Azure NSG rules, showing which rule allows or denies it and why. Offline IP flow verify, with import from `az` / Az PowerShell. | JavaScript, Azure networking, GitHub Pages |
| ✅ [**m365-tenant-switcher**](https://github.com/jgilles-azure/m365-tenant-switcher) [![CI](https://github.com/jgilles-azure/m365-tenant-switcher/actions/workflows/ci.yml/badge.svg)](https://github.com/jgilles-azure/m365-tenant-switcher/actions/workflows/ci.yml) | PowerShell 7 module for multi-tenant admins: MFA sign-in to Graph / Exchange / Azure / Teams / SharePoint, **verifies you're in the right tenant**, prompt tag and auto-expiring sessions. No stored credentials. Pester-tested. | PowerShell 7, Microsoft Graph, Pester, GitHub Actions |
| ✅ [**ghostnet-m365-baseline**](https://github.com/jgilles-azure/ghostnet-m365-baseline) | Microsoft 365 Business Premium security baseline as code: Conditional Access (MFA, legacy auth blocked, break-glass), Intune hardening (Defender, firewall, BitLocker, LAPS, ASR, update ring, compliance) and Defender for Endpoint onboarding. Settings validated live against Intune, `-WhatIf` everywhere, with documented lessons learned. | PowerShell 7, Microsoft Graph, Intune, Entra ID, Defender for Endpoint |
---

<p align="center"><i>Always learning, always documenting. ☁️</i></p>
<p align="center">© 2026 Jeff Jean Gilles · Each project carries its own license.</p>
