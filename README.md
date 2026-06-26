# Homelab — Ubuntu Server Baseline

**Goal:** Set up a headless Ubuntu Server in VirtualBox, accessible via SSH with key-based authentication and fully hardened.  
**Level:** SysAdmin fundamentals  
**Platform:** VirtualBox (local homelab)

---

## Overview

| Component | Value |
|---|---|
| OS | Ubuntu Server 26.04 LTS |
| Platform | VirtualBox |
| IP address | `192.168.178.150` (static) |
| Interface | `enp0s3` |
| Management | SSH via key-based authentication |

---

## Network Diagram

```
+---------------------+          +--------------------------+
|   Windows Host PC   |          |   Ubuntu Server VM       |
|                     |   SSH    |                          |
|  PowerShell         |--------->|  IP: 192.168.178.150     |
|  (ssh sawas@...)    |          |  User: sawas             |
|                     |          |  SSH Port: 22            |
+---------------------+          +--------------------------+
         |                                    |
         +------------ VirtualBox ------------+
                    Bridged Adapter
```

---

## Step 1 — Install Ubuntu Server

**What:** Install Ubuntu Server 26.04 LTS in VirtualBox without a GUI (headless).

**Settings during installation:**

| Setting | Choice |
|---|---|
| Storage | VDI, 25 GB, dynamically allocated |
| Network adapter | Bridged Adapter |
| OpenSSH server | Selected |
| Extra snaps | None |

**Why headless?**  
Production servers never have a graphical interface. All management happens via the terminal, locally or remotely over SSH. This is industry standard.

---

## Step 2 — Configure Static IP via Netplan

**What:** Replace the dynamic DHCP address with a fixed static IP address.

**Why?**  
Without a static IP, the server gets a new address after every reboot, breaking your SSH connection. Every server in a professional environment has a fixed IP address.

**Config file:** `/etc/netplan/00-installer-config.yaml`

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.178.150/24
      routes:
        - to: default
          via: 192.168.178.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

**Commands:**

```bash
# Edit the config file
sudo nano /etc/netplan/00-installer-config.yaml

# Apply the configuration
sudo netplan apply

# Verify
ip a
```

**Verification:**  
`enp0s3` shows `inet 192.168.178.150/24` → success

---

## Step 3 — Set Up SSH Key Authentication

**What:** Log in using a cryptographic key instead of a password.

**Why?**  
Passwords are vulnerable to brute-force attacks. An ED25519 key is cryptographically strong and cannot be guessed. This is the standard in all production environments.

**On the Windows host:**

```powershell
# Generate key pair
ssh-keygen -t ed25519 -C "homelab-key"

# Show public key
type C:\Users\<username>\.ssh\id_ed25519.pub
```

**On the server:**

```bash
# Create SSH directory and add the key
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
# paste your public key here

# Set correct permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**Verification:**

```bash
ssh sawas@192.168.178.150
```

No password prompt → success

---

## Step 4 — SSH Hardening

**What:** Disable root login and password authentication.

**Why?**  
- `PermitRootLogin no` — Root has unlimited system privileges. Attackers always try to gain root access. Blocking root login directly reduces the attack surface.  
- `PasswordAuthentication no` — Completely blocks brute-force password attacks. Only key-based login is allowed.

**Config file:** `/etc/ssh/sshd_config`

```bash
sudo nano /etc/ssh/sshd_config
```

**Changes:**

```
PermitRootLogin no
PasswordAuthentication no
```

**Restart SSH:**

```bash
sudo systemctl restart ssh
```

**Verification:**  
New SSH window opened, logged in immediately without password prompt → success

---

## Checklist

| Check | Status |
|---|---|
| Server has static IP `192.168.178.150` | done |
| SSH accessible from Windows host | done |
| Key-based login works without password | done |
| `PermitRootLogin no` active | done |
| `PasswordAuthentication no` active | done |
| Non-root sudo user active | done |

---

## What I Learned

| Concept | Explanation |
|---|---|
| Headless server | Server without GUI, managed entirely via terminal |
| Netplan | Ubuntu's network configuration tool (YAML-based) |
| SSH | Secure Shell — encrypted remote management protocol |
| ED25519 | Modern cryptographic algorithm for SSH keys |
| authorized_keys | File on the server containing allowed public keys |
| sshd_config | Configuration file of the SSH server daemon |
| chmod 700/600 | File permissions — only the owner can read/write |
