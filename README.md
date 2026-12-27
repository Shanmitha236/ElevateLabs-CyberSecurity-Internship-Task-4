# Task 4 – Firewall Setup and Configuration

## Objective
To configure and test basic firewall rules on Windows and Linux to control incoming network traffic.

## Tools Used
- Windows Defender Firewall
- Ubuntu (VirtualBox)
- UFW (Uncomplicated Firewall)
- Command Prompt
- Linux Terminal

## 1. Windows Firewall Configuration

- Opened Windows Defender Firewall with Advanced Security.
- Viewed existing inbound firewall rules.
- Created an inbound rule to block TCP port 23 (Telnet).
- Applied the rule to Domain, Private, and Public profiles.
- Verified the rule using Command Prompt.
- Removed the temporary blocking rule.

### Commands Used

**Verify firewall rule:**
```cmd
netsh advfirewall firewall show rule name="Block_Telnet_Port_23" verbose
```

**Delete firewall rule:**
```cmd
netsh advfirewall firewall delete rule name="Block_Telnet_Port_23"
```

**Verify removal:**
```cmd
netsh advfirewall firewall show rule name="Block_Telnet_Port_23"
```

## 2. Linux Firewall Configuration (Ubuntu)

- Checked the UFW firewall status.
- Configured the default incoming policy as DENY.
- Configured the default outgoing policy as ALLOW.
- Allowed incoming SSH traffic on TCP port 22.
- Enabled the UFW firewall.
- Added a rule to block incoming TCP traffic on port 23.
- Verified the firewall rules.
- Removed the temporary port 23 blocking rule.

### Commands Used

**Check firewall status:**
```bash
sudo ufw status verbose
```

**Allow SSH:**
```bash
sudo ufw allow 22/tcp
```

**Set default policies:**
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

**Enable firewall:**
```bash
sudo ufw enable
```

**Block Telnet port:**
```bash
sudo ufw deny 23/tcp
```

**Verify rules:**
```bash
sudo ufw status numbered
```

**Remove blocking rule:**
```bash
sudo ufw delete deny 23/tcp
```

## 3. Result

Successfully configured and verified firewall rules on Windows and Ubuntu Linux. Tested the rule configuration by checking the applied firewall settings and removed the temporary blocking rules after verification.

No independent live connection test was performed.

## 4. Learning Outcome

- Understood basic firewall operations.
- Learned to allow and block network traffic using firewall rules.
- Gained practical experience with Windows Defender Firewall and Linux UFW.
- Understood inbound and outbound traffic filtering.
- Learned to verify and remove firewall rules.
