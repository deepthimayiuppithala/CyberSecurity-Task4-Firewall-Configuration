# Task 4: Setup and Use a Firewall on Windows

## Internship
Cyber Security Internship – Elevate Labs

## Objective
To configure and test basic firewall rules to allow or block network traffic using Windows Defender Firewall.

## Tools Used
- Windows 11
- Windows Defender Firewall with Advanced Security
- Windows PowerShell

## Steps Performed

### 1. Opened Windows Firewall
Opened Windows Defender Firewall with Advanced Security using the `wf.msc` command.

### 2. Explored Existing Rules
Viewed the existing inbound and outbound firewall rules.

### 3. Blocked Incoming Traffic on Port 23
Created an inbound firewall rule to block TCP port 23 (Telnet).

Command used:
```powershell
New-NetFirewallRule -DisplayName "Block Telnet Port 23" -Direction Inbound -Protocol TCP -LocalPort 23 -Action Block -Profile Any
```

### 4. Tested the Connection
Used PowerShell to test connectivity to port 23 on localhost.

Command:
```powershell
Test-NetConnection -ComputerName 127.0.0.1 -Port 23
```

Result:
`TcpTestSucceeded : False`

The connection attempt failed. However, this result alone does not confirm that the firewall caused the failure.

### 5. Allowed SSH Traffic
Created an inbound rule to allow TCP traffic on port 22 (SSH).

Command used:
```powershell
New-NetFirewallRule -DisplayName "Allow SSH Port 22" -Direction Inbound -Protocol TCP -LocalPort 22 -Action Allow -Profile Any
```

### 6. Removed Temporary Rules
Removed both test rules after completing the exercise.

Commands:
```powershell
Remove-NetFirewallRule -DisplayName "Block Telnet Port 23"
Remove-NetFirewallRule -DisplayName "Allow SSH Port 22"
```

### 7. Checked Firewall Status
Used PowerShell to check the status of all firewall profiles.

Command:
```powershell
Get-NetFirewallProfile | Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction
```

Result:
Windows Firewall was enabled for Domain, Private, and Public profiles.

## Key Concepts Learned

- Firewall and its importance in network security.
- Difference between inbound and outbound traffic.
- Firewall rules and port filtering.
- Blocking Telnet traffic on port 23.
- Allowing SSH traffic on port 22.
- Managing firewall rules using PowerShell.

## Conclusion
Successfully configured and verified basic firewall rules using Windows Defender Firewall. This task provided practical experience in managing firewall settings and understanding how firewalls help protect systems by filtering network traffic.

## Screenshots
Screenshots of firewall configuration and PowerShell verification are included in the `screenshots` folder.
