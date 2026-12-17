# Task 4 – Firewall Setup and Configuration

## Objective
To configure and manage Windows Defender Firewall rules to control incoming network traffic.

## Tools Used
- Windows Defender Firewall with Advanced Security
- Command Prompt (Administrator)
- Netsh Command-Line Utility

## Activities Performed

1. Opened Windows Defender Firewall with Advanced Security.
2. Viewed the existing inbound firewall rules.
3. Created a new inbound rule to block TCP port 23 (Telnet).
4. Applied the rule to Domain, Private, and Public profiles.
5. Verified the rule using the Netsh command.
6. Successfully deleted the temporary firewall rule.
7. Verified that the rule was removed.

## Commands Used

**View firewall rule:**
```cmd
netsh advfirewall firewall show rule name="Block_Telnet_Port_23" verbose
```

**Delete firewall rule:**
```cmd
netsh advfirewall firewall delete rule name="Block_Telnet_Port_23"
```

**Verify rule removal:**
```cmd
netsh advfirewall firewall show rule name="Block_Telnet_Port_23"
```

## Result

Successfully created and verified an inbound firewall rule blocking TCP port 23. The temporary rule was subsequently removed, restoring the previous firewall configuration.

## Learning Outcome

Learned how to manage Windows Firewall rules, control incoming network traffic, block specific ports, and verify firewall configurations.
