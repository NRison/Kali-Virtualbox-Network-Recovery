# Kali Linux on VirtualBox: Network Recovery & System Maintenance

> **Portfolio project type:** Linux administration / troubleshooting / virtual lab maintenance  
> **Platform:** Kali Linux in Oracle VirtualBox (Windows host)  
> **Date documented:** December 13, 2026  
> **Outcome:** Network connectivity restored, Kali APT repository moved to HTTPS, package downloads recovered, system upgraded, and package-manager health checks passed.

## Project overview

This project documents a hands-on troubleshooting session in which a Kali Linux virtual machine initially could not reach the internet. The work progressed from diagnosing the virtual network path to restoring connectivity, investigating antivirus alerts during package downloads, correcting the APT repository URL to HTTPS, safely reviewing a Kali Rolling package transition, and verifying the system after a full upgrade.

This is a **system administration and troubleshooting project**, not a penetration test. No third-party systems were scanned or attacked.

## Results at a glance

| Area | Final result | Evidence |
|---|---|---|
| Kali virtual NIC | `eth0` connected | [Screenshot 19](assets/screenshots/19-networkmanager-connected-after-upgrade.webp) |
| VirtualBox NAT gateway | `10.0.2.2` reachable after recovery | [Screenshot 07](assets/screenshots/07-gateway-and-internet-ping-tests-pass.webp) |
| Internet and DNS | `8.8.8.8` and `google.com` responded | [Screenshots 07–08](assets/screenshots/) |
| APT repository | `https://http.kali.org/kali/` | [Screenshot 12](assets/screenshots/12-https-repository-and-apt-update.webp) |
| Package downloads | Download-only test completed | [Screenshot 13](assets/screenshots/13-apt-download-only-completed.webp) |
| Package manager | `dpkg --audit` and `sudo apt-get check` completed without reported errors | [Screenshot 18](assets/screenshots/18-post-upgrade-dpkg-apt-and-gvm-checks.webp) |
| Kali updates | APT reported all packages up to date | [Screenshot 20](assets/screenshots/20-final-no-upgradable-packages.webp) |
| Greenbone/OpenVAS packages | Core packages upgraded and verified as installed | [Screenshot 18](assets/screenshots/18-post-upgrade-dpkg-apt-and-gvm-checks.webp) |

## Environment

- Host: Windows
- Virtualization: Oracle VirtualBox
- Guest: Kali Linux Rolling
- Virtual network: NAT (inferred from the guest address/gateway pattern)
- Guest interface: `eth0`
- Guest IPv4 address observed: `10.0.2.15/24`
- Default gateway observed: `10.0.2.2`
- Development/security tools verified:
  - Python `3.14.10`
  - pip `26.3`
  - Git `2.53.0`
  - Nmap `7.991`

> **Evidence boundary:** The `10.0.2.15` guest address and `10.0.2.2` gateway are characteristic of VirtualBox's default NAT network. The screenshots document the guest-side network state. They do not independently prove every VirtualBox GUI adapter option.

## Problem statement

At the start of the session:

- Firefox displayed a “Server Not Found” page.
- Firefox Connection Settings used automatic proxy detection.
- `ping -c 4 8.8.8.8` returned 100% packet loss.
- `eth0` had an IP address, but the gateway did not respond.
- DNS lookups failed with `Temporary failure in name resolution`.
- A NetworkManager restart command was mistyped once.

The key diagnostic insight was that **having an IP address and an interface marked UP does not prove end-to-end connectivity**. The gateway and external destinations also needed to be tested.

## Troubleshooting timeline

### 1. Initial symptoms and command typo

The first terminal attempt used:

```bash
sudo systemct1 restart NetworkManager
```

The command failed with:

```text
sudo: systemct1: command not found
```

**Cause:** The command contained the numeral `1` where the lowercase letter `l` belongs.

**Correction:**

```bash
sudo systemctl restart NetworkManager
```

The service was then checked with:

```bash
sudo systemctl status NetworkManager
```

It reported `active (running)`.

**Lesson:** Linux command names are exact. Carefully distinguish `systemctl` (letter “l”) from `systemct1` (number “1”).

Evidence: [Initial command typo](assets/screenshots/02-initial-network-errors-and-command-typo.webp) · [NetworkManager status](assets/screenshots/05-networkmanager-status-before-recovery.webp)

### 2. Diagnose the network path

The guest interface and route were inspected:

```bash
ip -4 addr show eth0
ip route
nmcli device status
```

Observed values included:

```text
eth0: 10.0.2.15/24
default via 10.0.2.2 dev eth0
```

NetworkManager was active and `eth0` was UP/connected, but the original tests showed the gateway was unreachable.

**Tests used:**

```bash
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

Initial results:
- Gateway: 100% packet loss.
- External IP: 100% packet loss.
- DNS: `Temporary failure in name resolution`.

This narrowed the problem to the virtual network path rather than DNS alone.

Evidence: [Interface](assets/screenshots/04-initial-network-interface.webp) · [Route](assets/screenshots/03-initial-routing-table.webp)

### 3. Restart NetworkManager and retest

NetworkManager was restarted using the corrected command:

```bash
sudo systemctl restart NetworkManager
nmcli device status
```

The connection showed `eth0` as connected.

The gateway and external connectivity were retested:

```bash
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

The later tests showed 0% packet loss and successful DNS resolution.

**Outcome:** Guest-to-gateway communication, external IP connectivity, and DNS resolution were restored.

Evidence: [NetworkManager restart](assets/screenshots/06-networkmanager-restarted.webp) · [Gateway and external ping](assets/screenshots/07-gateway-and-internet-ping-tests-pass.webp) · [DNS and route](assets/screenshots/08-dns-and-default-route-tests-pass.webp)

### 4. Firefox proxy setting

Firefox Connection Settings initially showed **Auto-detect proxy settings for this network**.

The troubleshooting guidance was to select **No proxy** for this direct VirtualBox NAT setup and retest the browser.

**Important documentation note:** The screenshots establish the initial proxy setting, but do not establish a final successful Firefox page load. Treat Firefox browser verification as a follow-up test rather than claiming it was conclusively completed.

Evidence: [Initial Firefox Connection Settings](assets/screenshots/01-initial-firefox-proxy-settings.webp)

### 5. Avast Web Guard alerts during APT downloads

While Kali was downloading packages, Avast on the Windows host displayed Web Guard alerts for requests associated with `kali.download`. The detection labels shown included:

- `MacOS:Agent-ATX [Susp]`
- `ELF:Winexe-B [PUP]`

The displayed process was `VirtualBoxVM.exe`, and the detected paths were inside Kali package archive contents.

**Interpretation:** These alerts may have been false positives caused by inspecting Linux security-tool package contents or nested archive data. The screenshots alone do not prove that the files were harmless, nor do they prove Avast was the only cause of the earlier fetch failures.

**Safe response taken:**
- No broad Avast exception was created.
- Avast was not permanently disabled.
- The Kali repository was changed to HTTPS.
- A later APT download-only test completed without new Avast notifications.

Evidence: [Avast alerts](assets/screenshots/09-avast-webguard-alerts.webp) · [Detection details](assets/screenshots/10-avast-detection-details.webp) · [Initial APT fetch failures](assets/screenshots/11-initial-apt-download-failures.webp)

### 6. Correct the APT repository URL to HTTPS

The legacy `/etc/apt/sources.list` file did not exist. The active deb822 source file was:

```text
/etc/apt/sources.list.d/kali.sources
```

Its original URI was:

```text
URIs: http://http.kali.org/kali/
```

A backup was created:

```bash
sudo cp /etc/apt/sources.list.d/kali.sources \
  /etc/apt/sources.list.d/kali.sources.backup
```

The source file was edited:

```bash
sudo nano /etc/apt/sources.list.d/kali.sources
```

The URI was changed to:

```text
URIs: https://http.kali.org/kali/
```

The backup was moved out of the APT source directory because APT warned that `.backup` was an unsupported source-list filename extension:

```bash
sudo mv /etc/apt/sources.list.d/kali.sources.backup \
  ~/kali.sources.backup
```

Then the configuration was checked and package lists refreshed:

```bash
grep '^URIs:' /etc/apt/sources.list.d/kali.sources
sudo apt update
```

APT successfully reached the Kali Rolling InRelease metadata over HTTPS.

**Lesson:** Keep backup files outside `/etc/apt/sources.list.d/` or use a filename extension APT recognizes. APT ignores unsupported extensions but may print a notice.

Evidence: [HTTPS repository update](assets/screenshots/12-https-repository-and-apt-update.webp)

### 7. Verify downloads before installing upgrades

A download-only upgrade test was used:

```bash
sudo apt upgrade --download-only
```

The session showed package downloads completing, including:

```text
Fetched 7,842 kB in 1s
Download complete and in download only mode
```

No new Avast alert was reported during this test.

**Lesson:** A download-only operation is useful for checking repository reachability and package retrieval before committing to package installation. It does not install the downloaded updates.

Evidence: [Download-only result](assets/screenshots/13-apt-download-only-completed.webp)

### 8. Investigate package-manager warnings and held-back packages

During the upgrade, `dpkg` displayed warnings that it could not remove non-empty directories under:

```text
/etc/skel/.config/xfce4/panel
/etc/skel/.config/autostart
```

These warnings indicate that old directories were not empty. They do not, by themselves, prove that the XFCE desktop was damaged. The directories were not manually deleted.

A first attempt to run `apt-get check` without root privileges failed because APT could not acquire its package-manager lock. The corrected command was:

```bash
sudo apt-get check
```

It completed without reported dependency errors.

The following checks were also used:

```bash
sudo dpkg --audit
apt-mark showhold
apt list --upgradable
```

`dpkg --audit` returned no output, and `apt-mark showhold` returned no held packages.

**Command correction:** `apt check` was not accepted by the installed APT command. The valid check used here was `sudo apt-get check`.

Evidence: [Package warnings and upgrade list](assets/screenshots/14-network-and-package-manager-checks.webp)

### 9. Review the Kali Rolling full-upgrade plan

A simulation was run before the full upgrade:

```bash
sudo apt-get -s full-upgrade
```

The simulated plan showed a package transition involving the Greenbone/OpenVAS stack. The older `libgvm22t64` library was to be removed while `libgvm23` was to be installed, with dependent Greenbone packages upgraded.

The simulation also proposed removing the transitional `network-manager-gnome` package. The actual `network-manager` service and `network-manager-applet` were separate installed packages and were not listed for removal.

Relevant package checks included:

```bash
apt-cache search '^libgvm'
apt-cache depends openvas-scanner
apt-cache rdepends --installed libgvm22t64
dpkg -l | grep -Ei 'gvm|greenbone|openvas'
apt-cache policy openvas-scanner
```

The simulation showed the OpenVAS/GVM components being upgraded alongside the new library. This was a coherent package transition in the proposed plan.

Evidence: [Upgrade simulation](assets/screenshots/15-full-upgrade-simulation-and-removals.webp) · [GVM library transition](assets/screenshots/16-gvm-library-transition-simulation.webp)

### 10. Complete the upgrade and verify the system

The full upgrade was then executed:

```bash
sudo apt update
sudo apt full-upgrade
```

The final transaction shown in the confirmation screen reported:
- 85 packages upgraded
- 7 packages installed
- 7 packages removed
- 1 package initially not upgraded

The remaining upgradeable package was identified as:

```text
openssh-client-gssapi
```

The session then completed the remaining package update. Final verification showed:

```bash
sudo dpkg --audit
sudo apt-get check
sudo apt update
apt list --upgradable
```

Results:
- `dpkg --audit` returned no output.
- `sudo apt-get check` completed without dependency errors.
- `sudo apt update` reported `All packages are up to date.`
- `apt list --upgradable` listed no remaining packages.

NetworkManager was also checked:

```bash
nmcli device status
```

It showed `eth0` connected.

Evidence: [Full-upgrade summary](assets/screenshots/17-final-upgrade-package-summary.webp) · [Post-upgrade package checks](assets/screenshots/18-post-upgrade-dpkg-apt-and-gvm-checks.webp) · [NetworkManager after upgrade](assets/screenshots/19-networkmanager-connected-after-upgrade.webp) · [APT fully up to date](assets/screenshots/20-final-no-upgradable-packages.webp)

## Final verified tool versions

The following versions were observed during the session:

| Tool | Version |
|---|---:|
| Python | 3.14.10 |
| pip | 26.3 |
| Git | 2.53.0 |
| Nmap | 7.991 |
| `gvmd` | 26.41.0-1 |
| `openvas-scanner` | 23.51.0+ds-2+b1 |
| `python3-gvm` | 27.7.0-1 |
| `greenbone-feed-sync` | 25.5.0-1 |

The Greenbone package list was checked after the upgrade. The `gvm-check-setup` health check was suggested but no result was captured; do not claim that the scanner services or vulnerability feeds were fully operational based solely on package installation.

## Mistakes and troubleshooting lessons

| Mistake / symptom | Why it mattered | Correction / lesson |
|---|---|---|
| `systemct1` typed instead of `systemctl` | Command not found | Use lowercase letter `l` in `systemctl`. |
| Assumed `eth0` UP meant internet worked | Interface state does not prove gateway or internet reachability | Test gateway, external IP, and DNS separately. |
| Firefox was set to automatic proxy detection | Could interfere with direct browsing in this setup | No proxy was recommended; final browser verification remains outstanding. |
| APT downloads failed while Avast alerts appeared | Host Web Guard inspected files downloaded by the VM process | Avoid broad antivirus exceptions; switch repository to HTTPS and retest. |
| Backup file left in APT source directory | APT warned about unsupported `.backup` extension | Move backup to the home directory. |
| `apt check` used | Invalid operation on this installation | Use `sudo apt-get check`. |
| `apt-get check` run without `sudo` | Could not acquire the dpkg lock | Run package-manager checks with `sudo`. |
| Upgrade proposed removing old GVM library | Could appear to threaten OpenVAS | Simulate the upgrade and inspect dependencies; verify replacement `libgvm23` and upgraded GVM packages. |
| Non-empty XFCE skeleton directory warnings | `dpkg` could not remove old non-empty directories | Do not manually delete them; verify package health and desktop operation separately. |
| Some packages initially remained upgradeable | Full upgrade and package transitions were not yet complete | Inspect `apt list --upgradable`, update the remaining package, then verify APT reports all packages current. |

## What is not yet verified

For accurate portfolio reporting, these are follow-up checks rather than completed results:

1. Open Firefox and confirm that normal HTTPS websites load.
2. Run `sudo gvm-check-setup` and confirm Greenbone services, scanner configuration, and feeds.
3. Confirm that the XSS-Class-Lab starts and works after the system upgrade.
4. Confirm that a new VirtualBox snapshot was created. A snapshot was recommended, but its creation was not shown in the evidence.
5. Confirm that the Windows host's Avast alerts do not recur during future package downloads.

## How to reproduce the final health checks

```bash
# Network interface and route
nmcli device status
ip -4 addr show eth0
ip route

# Connectivity and DNS
ping -c 4 10.0.2.2
ping -c 4 8.8.8.8
ping -c 4 google.com

# APT repository and package health
grep '^URIs:' /etc/apt/sources.list.d/kali.sources
sudo apt update
sudo dpkg --audit
sudo apt-get check
apt list --upgradable

# Development and security tools
python3 --version
python3 -m pip --version
git --version
nmap --version

# Greenbone/OpenVAS package inventory
dpkg -l | grep -Ei 'gvm|greenbone|openvas'
```

## Suggested GitHub repository structure

```text
kali-virtualbox-network-recovery/
├── README.md
├── docs/
│   ├── TROUBLESHOOTING.md
│   └── SCREENSHOT_INDEX.md
├── assets/
│   └── screenshots/
│       ├── 01-initial-firefox-proxy-settings.webp
│       ├── 02-initial-network-errors-and-command-typo.webp
│       ├── 03-initial-routing-table.webp
│       ├── 04-initial-network-interface.webp
│       ├── 05-networkmanager-status-before-recovery.webp
│       ├── 06-networkmanager-restarted.webp
│       ├── 07-gateway-and-internet-ping-tests-pass.webp
│       ├── 08-dns-and-default-route-tests-pass.webp
│       ├── 09-avast-webguard-alerts.webp
│       ├── 10-avast-detection-details.webp
│       ├── 11-initial-apt-download-failures.webp
│       ├── 12-https-repository-and-apt-update.webp
│       ├── 13-apt-download-only-completed.webp
│       ├── 14-network-and-package-manager-checks.webp
│       ├── 15-full-upgrade-simulation-and-removals.webp
│       ├── 16-gvm-library-transition-simulation.webp
│       ├── 17-final-upgrade-package-summary.webp
│       ├── 18-post-upgrade-dpkg-apt-and-gvm-checks.webp
│       ├── 19-networkmanager-connected-after-upgrade.webp
│       └── 20-final-no-upgradable-packages.webp
└── .gitignore
```

## Publishing this project to GitHub

1. Download and extract the project ZIP.
2. Sign in to GitHub and select **New repository**.
3. Repository name: `kali-virtualbox-network-recovery`.
4. Description: `Documented troubleshooting and recovery of Kali Linux networking, APT repositories, package dependencies, and system upgrades in VirtualBox.`
5. Choose Public if you want it visible in your portfolio.
6. Create the repository without initializing another README.
7. Upload the extracted project files and folders, preserving the structure above.
8. Commit with a message such as:

```text
Initial commit: document Kali VirtualBox network recovery
```

Before publishing, review screenshots for any personal information you do not want public. The project does not require passwords, API keys, private IP information from your Windows host, or other secrets.

## Suggested portfolio description

> Diagnosed and restored internet connectivity in a Kali Linux VirtualBox environment. Used Linux networking tools to isolate gateway, routing, and DNS failures; corrected a command typo; reviewed Firefox proxy configuration; investigated Windows antivirus alerts during Kali package downloads; migrated the APT source to HTTPS; simulated and reviewed package dependency transitions; completed a Kali Rolling system upgrade; and validated package-manager health and Greenbone/OpenVAS package installation. Documented the troubleshooting process with terminal evidence, root-cause analysis, and lessons learned.
