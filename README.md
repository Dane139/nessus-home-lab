# Nessus Vulnerability Scanning & Remediation

** Part 1 of 2: Manual On-Premises Deployment**

*This project covers the foundational mechanics of vulnerability management. To see how I took these concepts and fully automated the deployment of a Nessus scanner in the cloud using Infrastructure as Code, check out* [Automating Nessus in Azure via Terraform](https://github.com/Dane139/Azure-nessus-lab)

### Objective

Before automating security infrastructure in Azure, I wanted to get my hands dirty with the core mechanics of vulnerability scanning at the OS level. The goal of this lab was to deploy a Nessus scanner, run both unauthenticated and credentialed scans against a Windows Server 2025 instance, and systematically remediate the discovered security flaws via PowerShell and registry edits. 

### Environment & Tools

- **Vulnerability Scanner:** Nessus Essentials (Upgraded to Nessus Essentials Plus via Tenable Academic Program)
- **Target System:** Windows Server 2025 Datacenter (DC01)
- **Network Setup:** Local Virtual Machine Environment
- **Scripting/Automation:** PowerShell

---

## Step 1: Unauthenticated Discovery Scan

To establish a baseline, I ran a basic network scan against the target Windows Server without providing any credentials. This simulates an external attacker's perspective, mapping out exposed ports and services before any authentication takes place.

![Unauthenticated Scan Results](assets/image.png)

---

## Step 2: Authenticated (Credentialed) Scan Setup

Credentialed scans are where the real visibility happens. By authenticating to the target system, Nessus can inspect it from the inside out to find missing OS patches, software vulnerabilities, and registry misconfigurations.

To allow Nessus to successfully authenticate and scan the Windows Server, I had to enable the `RemoteRegistry` service and configure the Windows Firewall to allow incoming SMB traffic (Port 445). I achieved this by executing the following PowerShell commands:

<details>
<summary>View Firewall & Registry Setup Script</summary>

```powershell
# Run in PowerShell on the Windows Server:
Set-Service -Name RemoteRegistry -StartupType Automatic
Start-Service RemoteRegistry

# Ensure the Windows firewall allows Nessus access:
netsh advfirewall firewall add rule name='Nessus' dir=in action=allow protocol=tcp localport=445
```

</details>

![Authenticated Scan Results](assets/image%201.png)

---

## Step 3: System Remediation

After reviewing the credentialed scan results, the primary issues identified were missing OS-level security updates and a specific high-severity registry misconfiguration.

### 1. Patching OS Vulnerabilities Programmatically
Instead of clicking through the Windows GUI, I used the `PSWindowsUpdate` module to force the system to fetch, accept, and install all pending Windows security updates via the CLI.

<details>
<summary>View PSWindowsUpdate Script</summary>

```powershell
# Install the module to manage updates via CLI
Install-Module PSWindowsUpdate -Force

# Fetch, accept, and install all pending updates
Get-WindowsUpdate -Install -AcceptAll
```

</details>

![PSWindowsUpdate Execution](assets/image%202.png)

### 2. Remediating CVE-2013-3900 (CVSS 8.8)
The scan also flagged a High-severity vulnerability related to WinVerifyTrust Signature Validation. To clear this finding, I followed Microsoft's official MSRC update guide and applied the recommended registry changes to enable stricter Authenticode signature verification.

I created and executed a `.reg` file with the following configuration:

<details>
<summary>View Registry Fix</summary>

```text
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\Software\Microsoft\Cryptography\Wintrust\Config]
"EnableCertPaddingCheck"=dword:1

[HKEY_LOCAL_MACHINE\Software\Wow6432Node\Microsoft\Cryptography\Wintrust\Config]
"EnableCertPaddingCheck"=dword:1
```

</details>

![Registry Fix Execution](assets/image%203.png)

![Remediated Scan Results](assets/image%204.png)

---

## Step 4: Verification (The Re-Scan)

The most critical step in the vulnerability management lifecycle is verification. After applying the OS-level patches and rebooting the server, I ran a verification scan.

While the initial OS patching successfully cleared the bulk of the critical and high vulnerabilities, subsequent re-scans revealed that some application-level vulnerabilities remained—specifically related to the Microsoft Edge browser (CVE-2026-6919). 

After pushing the application updates for Edge, I ran one final credentialed scan. The system returned a clean results summary showing **Info-level** findings only, confirming a massive reduction in overall system risk.

![Final Clean Scan](assets/image%205.png)

---

## Troubleshooting & What I Learned

- **OS vs. Application Patching:** This lab reinforced that running Windows Update isn't a silver bullet. You have to actively manage third-party and application-level patching (like Chromium-based browsers) to actually secure a host.
- **The "Compiling Plugins" Trap:** After applying a new license, the Nessus web interface froze on a "compiling plugins" screen. I learned the hard way that Nessus downloads and indexes a massive database of plugins during an update, which can easily take 10 to 30 minutes. You just have to let it run.
- **CLI vs. Web UI Sync Issues:** Assuming my license upgrade failed during the plugin freeze, I dropped into the CLI to force the registration (`.\nessuscli.exe fetch --register [CODE]`). It threw an `HTTP/1.1 400 Bad Request` error. I realized this happened because the license had actually processed successfully in the web UI moments earlier, marking the code as "already used" before the web server could catch up. 
- **Licensing Hurdles for Reporting:** Tenable locks advanced reporting features behind higher tiers. I leveraged the Tenable Academic program to upgrade my free tier to Nessus Essentials Plus, which allowed me to generate a highly detailed HTML "Vulnerabilities By Host" report rather than just looking at a basic dashboard overview.