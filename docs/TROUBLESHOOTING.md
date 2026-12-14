# Troubleshooting Log

This file is a focused incident-style record. The full narrative and screenshot embeds are in the repository root `README.md`.

## Incident summary

**Issue:** Kali Linux guest in Oracle VirtualBox could not reach the internet; Firefox showed Server Not Found; APT downloads later failed while Avast Web Guard alerts appeared on the Windows host.

**Impact:** Browser access and package retrieval were initially unavailable or unreliable.

**Resolution:** Restarted NetworkManager, validated the NAT gateway and DNS path, changed the Kali deb822 APT source URI to HTTPS, tested downloads in download-only mode, reviewed the Kali Rolling full-upgrade simulation, completed the upgrade, and ran package-manager health checks.

## Diagnostic sequence

| Step | Command / action | Observation | Interpretation |
|---|---|---|---|
| Inspect interface | `ip a` | `eth0` UP, `10.0.2.15/24` | Guest had an address; connectivity not yet proven |
| Inspect route | `ip route` | Default via `10.0.2.2` | Default route was configured |
| Inspect service | `sudo systemctl status NetworkManager` | Active (running) | NetworkManager service was running |
| Test gateway | `ping -c 4 10.0.2.2` | Initially 100% loss; later 0% | Initial failure was inside or at the virtual network path; later recovered |
| Test public IP | `ping -c 4 8.8.8.8` | Initially 100% loss; later 0% | External connectivity later restored |
| Test DNS | `ping -c 4 google.com` | Initially temporary name-resolution failure; later resolved and replied | DNS worked after connectivity recovery |
| Check NetworkManager | `nmcli device status` | `eth0` connected | Guest interface connected according to NetworkManager |

## Corrections made

### Command typo

Incorrect:

```bash
sudo systemct1 restart NetworkManager
```

Correct:

```bash
sudo systemctl restart NetworkManager
```

### APT source

File:

```text
/etc/apt/sources.list.d/kali.sources
```

Changed:

```text
URIs: http://http.kali.org/kali/
```

to:

```text
URIs: https://http.kali.org/kali/
```

Backup:

```bash
sudo cp /etc/apt/sources.list.d/kali.sources \
  /etc/apt/sources.list.d/kali.sources.backup
```

Moved out of source directory:

```bash
sudo mv /etc/apt/sources.list.d/kali.sources.backup \
  ~/kali.sources.backup
```

### Package verification commands

Use:

```bash
sudo dpkg --audit
sudo apt-get check
sudo apt update
apt list --upgradable
```

`apt check` was attempted but returned `Invalid operation check`; `apt-get check` was the successful command. An unprivileged `apt-get check` could not acquire the package database lock; rerunning with `sudo` succeeded.

## Antivirus alert handling

Avast Web Guard displayed two alert categories during downloads from `kali.download`:
- `MacOS:Agent-ATX [Susp]`
- `ELF:Winexe-B [PUP]`

The process shown was `VirtualBoxVM.exe`. The detections may have been false positives involving package contents, but that was not independently established. No broad exception was created and Avast was not permanently disabled. HTTPS repository access and a subsequent download-only test succeeded without a new alert.

## Upgrade transition reviewed

The full-upgrade simulation proposed replacing `libgvm22t64` with `libgvm23` while upgrading `openvas-scanner`, `gvmd`, and PostgreSQL's GVM extension package. The final upgrade was completed and the installed GVM package inventory was checked.

The simulation also proposed removing `network-manager-gnome`, a transitional package; `network-manager` and `network-manager-applet` remained installed. The post-upgrade `nmcli device status` output showed `eth0` connected.

## Final validation

Observed:
- `sudo dpkg --audit`: no output.
- `sudo apt-get check`: completed without dependency errors.
- `sudo apt update`: `All packages are up to date.`
- `apt list --upgradable`: no package entries.
- `nmcli device status`: `eth0` connected.
- GVM/OpenVAS package inventory showed upgraded packages.

Not captured:
- Successful Firefox page load after recovery.
- Successful `gvm-check-setup`.
- XSS lab runtime test after the system upgrade.
- Creation of a post-upgrade VirtualBox snapshot.
