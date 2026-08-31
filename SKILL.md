---
name: vps-setup
description: Use when setting up a new VPS or hardening an existing Linux server. Covers SSH security, firewall (UFW), fail2ban, BBR, swap, kernel hardening, unattended-upgrades, timezone, and basic tools. Trigger on keywords like "vps setup", "server hardening", "new vps", "configure server", "ssh hardening".
---

# VPS Setup & Hardening

Automated setup and security hardening for new Debian/Ubuntu VPS servers.

## Prerequisites

- Fresh Debian 12+ or Ubuntu 22+ installation
- Root access (direct or via initial SSH)
- User's SSH public key ready

## Configuration Variables

Before starting, collect these from the user:

| Variable | Description | Example |
|----------|-------------|---------|
| `SSH_PORT` | Non-standard SSH port | `2222` |
| `SSH_USER` | New sudo username (no root login) | `admin` |
| `SSH_PUBKEY` | User's SSH public key content | `ssh-rsa AAAA...` |
| `TIMEZONE` | IANA timezone matching user IP | `America/Los_Angeles` |
| `SWAP_SIZE` | Swap file size in GB | `2` |
| `ALLOW_PORTS` | Additional ports beyond SSH/HTTP/HTTPS | `8080,3000` |

## Execution Plan

Execute in this exact order. Each step has safety checks.

### Step 1: Create Sudo User

```bash
useradd -m -s /bin/bash $SSH_USER
usermod -aG sudo $SSH_USER
mkdir -p /home/$SSH_USER/.ssh
echo "$SSH_PUBKEY" > /home/$SSH_USER/.ssh/authorized_keys
chmod 700 /home/$SSH_USER/.ssh
chmod 600 /home/$SSH_USER/.ssh/authorized_keys
chown -R $SSH_USER:$SSH_USER /home/$SSH_USER/.ssh
echo "$SSH_USER ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$SSH_USER
chmod 440 /etc/sudoers.d/$SSH_USER
```

**Verify:** `groups $SSH_USER` shows `sudo`, `visudo -cf /etc/sudoers.d/$SSH_USER` returns OK.

### Step 2: SSH Hardening

Edit `/etc/ssh/sshd_config`:

| Setting | Value | Reason |
|---------|-------|--------|
| `Port` | `$SSH_PORT` | Avoid bot scans on 22 |
| `PermitRootLogin` | `no` | Never allow root SSH |
| `PubkeyAuthentication` | `yes` | Key-based only |
| `PasswordAuthentication` | `no` | Disable password login |
| `AllowUsers` | `$SSH_USER` | Restrict to known users |
| `AuthenticationMethods` | `publickey` | Enforce key auth |
| `X11Forwarding` | `no` | Not needed on servers |
| `MaxAuthTries` | `3` | Reduce brute force window |
| `LoginGraceTime` | `30s` | Fast disconnect on fail |
| `AllowAgentForwarding` | `no` | Security hardening |
| `AllowTcpForwarding` | `no` | Security hardening |

**Verify:** `sshd -t` returns OK before restarting sshd.

**CRITICAL:** After restarting sshd, keep current terminal open. Test with new terminal:
```bash
ssh -p $SSH_PORT $SSH_USER@VPS_IP
```
Only proceed after confirming login works.

### Step 3: Create Swap (xfs compatible)

```bash
dd if=/dev/zero of=/swapfile bs=1M count=$((SWAP_SIZE * 1024)) status=progress
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo "/swapfile none swap sw 0 0" >> /etc/fstab
```

**Verify:** `swapon --show` shows the swap file.

### Step 4: Install & Configure UFW

```bash
apt update
apt install ufw -y
ufw default deny incoming
ufw default allow outgoing
ufw allow $SSH_PORT/tcp
ufw allow 80/tcp
ufw allow 443/tcp
# Additional ports if provided
# ufw allow $port/tcp for each in ALLOW_PORTS
echo "y" | ufw enable
```

**Verify:** `ufw status verbose` shows correct rules.

### Step 5: Install & Configure fail2ban

```bash
apt install fail2ban -y
```

Create `/etc/fail2ban/jail.local`:
```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5
backend = systemd

[sshd]
enabled = true
port = $SSH_PORT
```

```bash
systemctl enable --now fail2ban
```

**Verify:** `fail2ban-client status sshd` shows the jail is active.

### Step 6: Enable BBR

Create `/etc/sysctl.d/99-bbr.conf`:
```ini
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
```

```bash
sysctl --system
```

**Verify:** `sysctl net.ipv4.tcp_congestion_control` returns `bbr`.

### Step 7: Kernel Security Parameters

Create `/etc/sysctl.d/99-security.conf`:
```ini
# Anti-spoofing
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# Disable ICMP redirects
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0

# SYN flood protection
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 2048
net.ipv4.tcp_synack_retries = 2

# Disable source routing
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0

# Ignore ICMP broadcasts
net.ipv4.icmp_echo_ignore_broadcasts = 1

# Ignore bogus ICMP errors
net.ipv4.icmp_ignore_bogus_error_responses = 1

# Log martians
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1
```

```bash
sysctl --system
```

### Step 8: Set Timezone

```bash
timedatectl set-timezone $TIMEZONE
```

**Verify:** `timedatectl` shows correct timezone.

### Step 9: Install Unattended Upgrades

```bash
apt install unattended-upgrades -y
```

Create `/etc/apt/apt.conf.d/20auto-upgrades`:
```conf
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
```

### Step 10: Install Basic Tools

```bash
apt install htop git unzip curl wget nano tmux -y
```

## Final Verification

Run this checklist after all steps:

```bash
echo "=== User ===" && groups $SSH_USER
echo "=== SSH ===" && grep -E "^(Port|PermitRootLogin|PubkeyAuthentication|PasswordAuthentication|AllowUsers)" /etc/ssh/sshd_config
echo "=== Swap ===" && swapon --show
echo "=== UFW ===" && ufw status verbose
echo "=== Fail2ban ===" && fail2ban-client status sshd
echo "=== BBR ===" && sysctl net.ipv4.tcp_congestion_control
echo "=== Timezone ===" && timedatectl | grep "Time zone"
echo "=== Ports ===" && ss -tlnp | grep -E ":($SSH_PORT|80|443)\b"
```

## Safety Notes

- **SSH order is critical:** Create user -> configure SSH -> test new port -> THEN enable firewall
- **Never lock yourself out:** Keep original terminal open until new SSH connection confirmed
- **XFS + swap:** Use `dd` instead of `fallocate` for swap on XFS filesystems
- **Cloud-init:** On cloud VPS, be aware cloud-init may reset some settings on reboot
- **Backup sshd_config:** Before editing, copy original: `cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak`

## Customization Points

Users may request:
- Different swap sizes (adjust `SWAP_SIZE`)
- Additional ports (add to `ALLOW_PORTS`)
- Longer/shorter fail2ban bans (adjust `bantime`)
- Different SSH port (change `SSH_PORT`)
- Nginx/Apache setup (separate skill)
- Docker installation (separate skill)
- SSL/TLS with Let's Encrypt (separate skill)
