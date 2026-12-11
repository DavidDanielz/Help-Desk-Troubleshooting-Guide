<h1 align="center">IT Help Desk Troubleshooting Guide</h1>

<p align="center">
  <img src="https://img.shields.io/badge/IT_SUPPORT-TIER_1-0078D4?style=for-the-badge&labelColor=003366"/>
  <img src="https://img.shields.io/badge/HELP_DESK-TROUBLESHOOTING-0078D4?style=for-the-badge&labelColor=003366"/>
  <img src="https://img.shields.io/badge/KNOWLEDGE_BASE-20_SCENARIOS-0078D4?style=for-the-badge&labelColor=003366"/>
</p>

<h2>Project Overview</h2>

This repository is a practical IT Help Desk knowledge base designed to document troubleshooting procedures for 20 common technical support incidents encountered in a Windows-based enterprise environment.

The objective is to develop a structured approach to identifying technical problems, investigating potential causes, implementing appropriate solutions, verifying functionality, and documenting incidents.

This project also serves as a personal technical reference that I can continue expanding throughout my IT career.

The scenarios are representative support cases intended for training and reference purposes. They do not represent actual production incidents.

<h2>Project Objectives</h2>

- Develop practical Tier 1 troubleshooting skills.
- Understand common enterprise IT support incidents.
- Practice systematic problem identification and resolution.
- Develop familiarity with Windows administrative tools.
- Strengthen identity and access management knowledge.
- Improve technical documentation and ticket management.
- Understand when and how to escalate technical incidents.
- Build a reusable IT support knowledge base.

<h2>Technologies and Tools</h2>

<p>
  <img src="https://img.shields.io/badge/Windows-0078D4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Active_Directory-003366?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Microsoft_365-003366?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/PowerShell-0078D4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/DNS-003366?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/TCP_IP-0078D4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/osTicket-003366?style=for-the-badge"/>
</p>

- Windows 10 and Windows 11
- Windows Server and Active Directory
- Microsoft Entra ID
- Microsoft 365 Admin Center
- Microsoft Authenticator
- Microsoft Outlook
- Microsoft Teams
- Command Prompt
- Windows PowerShell
- Event Viewer
- Task Manager
- Device Manager
- Windows Services
- Ticketing and remote support systems

<h2>Table of Contents</h2>

### Account and Access Management

1. [Forgotten Password](#01-forgotten-password)
2. [Locked User Account](#02-locked-user-account)
3. [MFA Authentication Failure](#03-mfa-authentication-failure)
4. [Unable to Log In](#04-unable-to-log-in)
5. [Access Denied to Files or Folders](#05-access-denied-to-files-or-folders)

### Networking and Connectivity

6. [No Internet Connection](#06-no-internet-connection)
7. [Wi-Fi Connection Issues](#07-wi-fi-connection-issues)
8. [VPN Connection Failure](#08-vpn-connection-failure)
9. [DNS Resolution Issues](#09-dns-resolution-issues)
10. [Unable to Access Network Drives](#10-unable-to-access-network-drives)

### Microsoft 365 and Software

11. [Outlook Email Issues](#11-outlook-email-issues)
12. [Microsoft Teams Issues](#12-microsoft-teams-issues)
13. [Software Installation Failure](#13-software-installation-failure)
14. [Application Crashing or Freezing](#14-application-crashing-or-freezing)
15. [Microsoft 365 Licensing Issues](#15-microsoft-365-licensing-issues)

### Hardware and Operating Systems

16. [Computer Running Slowly](#16-computer-running-slowly)
17. [Printer Not Printing](#17-printer-not-printing)
18. [Monitor or Docking Station Issues](#18-monitor-or-docking-station-issues)
19. [Windows Update Failure](#19-windows-update-failure)
20. [Computer Freezing or Blue Screen](#20-computer-freezing-or-blue-screen)

### Additional Reference Material

- [Essential Help Desk Commands](#essential-help-desk-commands)
- [Common Windows Event IDs](#common-windows-event-ids)
- [Ticket Prioritization](#ticket-prioritization)
- [Help Desk Ticket Documentation Template](#help-desk-ticket-documentation-template)
- [Example Completed Support Ticket](#example-completed-support-ticket)
- [Escalation Guidelines](#escalation-guidelines)
- [Security Best Practices](#security-best-practices)
- [Practical Lab Progress](#practical-lab-progress)
- [Related Hands-On Projects](#related-hands-on-projects)

---

<h2>Knowledge Base Color Guide</h2>

| Section | Purpose |
|---|---|
| <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge"/> | Identifies the issue reported by the user. |
| <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge"/> | Identifies possible causes of the issue. |
| <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge"/> | Provides step-by-step troubleshooting instructions. |
| <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge"/> | Describes the expected successful outcome. |
| <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge"/> | Identifies when additional support is required. |
| <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge"/> | Demonstrates professional ticket documentation. |

---

<h2>Standard Troubleshooting Methodology</h2>

The following methodology is applied throughout this knowledge base:

1. Identify the problem.
2. Gather information from the user.
3. Establish a theory of probable cause.
4. Test the theory.
5. Establish and implement an appropriate solution.
6. Verify full system functionality.
7. Document findings, actions, and outcomes.

All administrative actions must follow organizational security policies, identity verification procedures, change management requirements, and assigned permissions.

<h3>Troubleshooting Workflow</h3>

```mermaid
flowchart TD
    A[User Reports Issue] --> B[Create Support Ticket]
    B --> C[Gather Information]
    C --> D[Identify Probable Cause]
    D --> E[Test Theory]
    E --> F{Cause Confirmed?}
    F -->|No| D
    F -->|Yes| G{Within Tier 1 Authority?}
    G -->|Yes| H[Implement Solution]
    G -->|No| I[Escalate Ticket]
    H --> J[Verify Functionality]
    J --> K{Issue Resolved?}
    K -->|No| I
    K -->|Yes| L[Document Resolution]
    L --> M[Close Ticket]

    style A fill:#D32F2F,color:#FFFFFF
    style B fill:#003366,color:#FFFFFF
    style C fill:#0078D4,color:#FFFFFF
    style D fill:#0078D4,color:#FFFFFF
    style E fill:#0078D4,color:#FFFFFF
    style F fill:#E67E22,color:#FFFFFF
    style G fill:#E67E22,color:#FFFFFF
    style H fill:#0078D4,color:#FFFFFF
    style I fill:#7952B3,color:#FFFFFF
    style J fill:#0078D4,color:#FFFFFF
    style K fill:#E67E22,color:#FFFFFF
    style L fill:#003366,color:#FFFFFF
    style M fill:#228B22,color:#FFFFFF
```

---

<h2>Account and Access Management</h2>

<a name="01-forgotten-password"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_01-FORGOTTEN_PASSWORD-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 01: Forgotten Password"/>
</h3>

**Category:** Identity and Access Management

**Example Ticket:** HD-001

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user cannot access their workstation because they have forgotten their password.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Forgotten password.
- Recently changed password.
- Incorrect keyboard layout.
- Expired password.
- Incorrect username.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Verify the user's identity according to company policy.
2. Confirm the correct username and domain.
3. Determine whether the account is managed by Active Directory or Microsoft Entra ID.
4. Check whether the account is locked, disabled, or expired.
5. Open Active Directory Users and Computers for an on-premises account.
6. Locate the user account.
7. Right-click the account and select **Reset Password**.
8. Assign a temporary password according to organizational policy.
9. Enable **User must change password at next logon**, where appropriate.
10. Securely communicate the temporary password.
11. Have the user sign in and create a new password.

For cloud-only accounts, use the authorized password reset procedure in Microsoft Entra ID. For hybrid accounts, follow the organization's designated password management process.

**Administrative Tool:**

```cmd
dsa.msc
```

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The user successfully authenticates with a new password.

**Verification:**

Confirm that the user can sign in and access authorized resources.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Escalate if the password reset fails, the account is privileged, or suspicious activity is identified.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Verified user identity and account status. Reset password according to policy. User successfully authenticated and confirmed access.

---

<a name="02-locked-user-account"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_02-LOCKED_USER_ACCOUNT-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 02: Locked User Account"/>
</h3>

**Category:** Identity and Access Management

**Example Ticket:** HD-002

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user receives a message indicating that their account has been locked.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Repeated incorrect password attempts.
- Cached credentials.
- Saved credentials on another device.
- Outdated credentials in a scheduled task or service.
- Unauthorized authentication attempts.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Verify the user's identity.
2. Open Active Directory Users and Computers.
3. Locate the affected account.
4. Open account properties.
5. Select the **Account** tab.
6. Confirm that the account is locked.
7. Investigate the probable cause.
8. Unlock the account if authorized.
9. Ask the user to update outdated saved credentials.
10. Confirm successful authentication.

**PowerShell Diagnostic Command:**

```powershell
Search-ADAccount -LockedOut
```

**Authorized Account Unlock:**

```powershell
Unlock-ADAccount -Identity username
```

These commands require the Active Directory PowerShell module and appropriate permissions.

**Relevant Security Event:**

- Event ID 4740: A user account was locked out.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The account is unlocked and the user regains access.

**Verification:**

Confirm successful authentication and check whether the account becomes locked again.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Repeated lockouts, suspicious authentication attempts, or an unidentified source of failed authentication.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Confirmed account lockout. Investigated authentication failures, unlocked the account, and verified successful user sign-in.

---

<a name="03-mfa-authentication-failure"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_03-MFA_AUTHENTICATION_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 03: MFA Authentication Failure"/>
</h3>

**Category:** Identity and Access Management

**Example Ticket:** HD-003

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user cannot complete multifactor authentication after replacing or losing their mobile device.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Lost or replaced mobile device.
- Outdated authentication method.
- Microsoft Authenticator registration failure.
- Incorrect device time.
- Network connectivity issues.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Verify the user's identity using an approved recovery procedure.
2. Determine whether the user has another registered authentication method.
3. Navigate to the Microsoft Entra admin center.
4. Select **Entra ID > Users > All users**.
5. Locate the affected user.
6. Review **Authentication methods**.
7. Confirm an approved recovery method is available before removing existing methods.
8. Remove an obsolete authentication method or require MFA re-registration if authorized.
9. Revoke active sessions when appropriate under organizational security policy.
10. Have the user register an approved authentication method.
11. Verify successful authentication and application access.
12. Review relevant audit and sign-in logs.

**Administrative Portal:**

https://entra.microsoft.com

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The user restores access using a valid authentication method.

**Verification:**

Confirm that the authentication method is registered and usable. Where possible, verify a fresh MFA challenge.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Suspected account compromise, privileged accounts, unavailable recovery methods, or Conditional Access restrictions.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Verified user identity. Reviewed registered authentication methods and completed authorized MFA recovery. Confirmed restored account access and documented verification results.

**Related Hands-On Lab:**

[Microsoft Entra ID User Support Lab](https://github.com/DavidDanielz/Entra-ID-User-Support-Lab)

---

<a name="04-unable-to-log-in"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_04-UNABLE_TO_LOG_IN-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 04: Unable to Log In"/>
</h3>

**Category:** Authentication Troubleshooting

**Example Ticket:** HD-004

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user cannot authenticate to their workstation or corporate application.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Incorrect credentials.
- Disabled or locked account.
- Expired password.
- Domain connectivity failure.
- Incorrect DNS configuration.
- Authentication policy restrictions.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Obtain the exact error message.
2. Verify the user's identity.
3. Confirm the username and domain.
4. Check account status.
5. Determine whether other users are affected.
6. Verify network connectivity.
7. Check domain controller availability where applicable.
8. Review relevant authentication logs.
9. Apply the appropriate authorized correction.
10. Verify successful sign-in.

**Diagnostic Commands:**

```cmd
ipconfig /all
nslookup example.com
whoami
hostname
```

Run workstation diagnostics from an authorized support session if the affected user cannot sign in.

**Relevant Events and Errors:**

- Windows Event ID 4625: Failed account logon.
- Microsoft Entra error 50126: Invalid username or password.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The user successfully authenticates.

**Verification:**

Confirm successful sign-in and access to required applications.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Domain controller outages, trust relationship failures, policy restrictions, or suspected account compromise.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Reviewed authentication error, account status, and network connectivity. Applied the appropriate correction and verified successful authentication.

---

<a name="05-access-denied-to-files-or-folders"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_05-ACCESS_DENIED-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 05: Access Denied"/>
</h3>

**Category:** Access Management

**Example Ticket:** HD-005

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user receives an Access Denied message when attempting to open a shared folder.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Missing security group membership.
- Incorrect NTFS permissions.
- Incorrect share permissions.
- Recently modified access rights.
- Unauthorized access request.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Obtain the exact folder path.
2. Determine whether the user previously had access.
3. Confirm that the resource is available.
4. Review the user's security group membership.
5. Review share and NTFS permissions where authorized.
6. Verify that the user is approved to access the resource.
7. Obtain approval from the resource owner if required.
8. Apply or request the appropriate group membership change.
9. Have the user sign out and sign back in if necessary.
10. Verify that the user can access only the authorized resources.

**Diagnostic Commands:**

```cmd
whoami /groups
```

```powershell
Get-Acl -Path "C:\SharedFolder"
```

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The user receives the minimum permissions required to perform their assigned responsibilities.

**Verification:**

Confirm that the user can perform authorized actions without receiving unnecessary permissions.

**Security Consideration:**

Never grant access solely because a user requests it. Follow least privilege and approved access management procedures.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Missing approval, sensitive resources, complex permission inheritance, or conflicting permissions.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Reviewed group membership and resource permissions. Confirmed access authorization and applied the approved correction. Verified access.

---

<h2>Networking and Connectivity</h2>

<a name="06-no-internet-connection"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_06-NO_INTERNET_CONNECTION-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 06: No Internet Connection"/>
</h3>

**Category:** Network Troubleshooting

**Example Ticket:** HD-006

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user cannot access websites or internet-based applications.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Disconnected Ethernet cable.
- Disabled network adapter.
- Invalid IP configuration.
- DHCP failure.
- DNS failure.
- Network outage.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Determine whether one or multiple users are affected.
2. Check Ethernet or wireless connectivity.
3. Confirm that the network adapter is enabled.
4. Review the IP address, subnet mask, gateway, and DNS servers.
5. Check for an unexpected 169.254.x.x address.
6. Test connectivity to the default gateway.
7. Test connectivity to an approved external destination.
8. Test DNS resolution.
9. Correct the identified issue within authorized permissions.
10. Verify internet and application connectivity.

**Diagnostic Commands:**

```cmd
ipconfig /all
ping 127.0.0.1
ping 8.8.8.8
nslookup microsoft.com
tracert microsoft.com
```

Use external destinations only when permitted by company policy. A failed ping alone does not prove that a destination is unavailable.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

Network connectivity and access to required applications are restored.

**Verification:**

Confirm that the user can access approved websites and required business applications.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Multiple affected users, DHCP server failure, infrastructure outage, or firewall restrictions.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Checked network adapter, IP configuration, gateway connectivity, and DNS resolution. Identified the connectivity issue and verified restoration.

---

<a name="07-wi-fi-connection-issues"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_07-WIFI_CONNECTION_ISSUES-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 07: Wi-Fi Connection Issues"/>
</h3>

**Category:** Wireless Networking

**Example Ticket:** HD-007

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user's laptop cannot connect to the corporate wireless network.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Airplane mode enabled.
- Incorrect wireless credentials.
- Weak wireless signal.
- Disabled wireless adapter.
- Authentication or certificate failure.
- Outdated wireless driver.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Confirm that airplane mode is disabled.
2. Verify that Wi-Fi is enabled.
3. Confirm the correct wireless network.
4. Check signal strength.
5. Verify the appropriate authentication method.
6. Review IP configuration.
7. Check the wireless adapter in Device Manager.
8. Reconnect using the approved wireless configuration.
9. Update or repair the driver if authorized.
10. Verify connectivity.

**Diagnostic Commands:**

```cmd
netsh wlan show interfaces
netsh wlan show profiles
ipconfig /all
```

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The workstation connects to the approved wireless network.

**Verification:**

Confirm a valid IP address and stable access to required network resources.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Wireless infrastructure failure, certificate problems, or multiple affected users.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Reviewed wireless adapter, network configuration, and authentication settings. Restored connectivity and confirmed network access.

---

<a name="08-vpn-connection-failure"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_08-VPN_CONNECTION_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 08: VPN Connection Failure"/>
</h3>

**Category:** Remote Access

**Example Ticket:** HD-008

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

A remote employee cannot connect to the corporate VPN.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Unstable internet connection.
- Incorrect credentials.
- MFA failure.
- Expired certificate.
- Outdated VPN client.
- VPN gateway outage.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Obtain the VPN error message.
2. Confirm that the user's internet connection works.
3. Verify account status.
4. Confirm that the user can complete MFA.
5. Review the VPN client configuration.
6. Confirm the approved VPN server address.
7. Review available VPN client logs.
8. Restart the VPN client.
9. Apply approved updates if required.
10. Reconnect and verify access to internal resources.

**Diagnostic Commands:**

```cmd
ipconfig /all
nslookup vpn.example.com
route print
```

**PowerShell Diagnostic Command:**

```powershell
Test-NetConnection vpn.example.com -Port 443
```

Port 443 is an example. Use the port required by the organization's VPN solution.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The user establishes a secure VPN connection and accesses authorized internal resources.

**Verification:**

Confirm VPN connection status and access to an approved internal resource.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Certificate errors, gateway outages, firewall restrictions, or persistent authentication failures.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Verified internet connectivity, account status, MFA, and VPN configuration. Applied approved troubleshooting steps and confirmed remote access.

---

<a name="09-dns-resolution-issues"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_09-DNS_RESOLUTION_ISSUES-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 09: DNS Resolution Issues"/>
</h3>

**Category:** DNS Troubleshooting

**Example Ticket:** HD-009

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user can reach a server by IP address but cannot access it using its hostname.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Incorrect DNS server configuration.
- Stale DNS cache.
- Missing or incorrect DNS record.
- Unavailable DNS server.
- Incorrect DNS suffix.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Confirm the affected hostname.
2. Verify basic network connectivity.
3. Review the configured DNS servers.
4. Use nslookup to test name resolution.
5. Compare results against an approved DNS server.
6. Review the local DNS cache.
7. Flush the cache if stale entries are suspected.
8. Retest hostname resolution.
9. Escalate server-side DNS record problems if necessary.

**Diagnostic Commands:**

```cmd
ipconfig /all
ipconfig /displaydns
nslookup server.example.com
```

**Corrective Command:**

```cmd
ipconfig /flushdns
```

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The affected hostname resolves to the correct IP address.

**Verification:**

Repeat the DNS lookup and confirm that the user can access the resource by hostname.

**Security Consideration:**

Domain-joined workstations should use organization-approved DNS servers. Do not replace internal DNS settings with public DNS servers as a routine fix.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Missing DNS records, server outages, or widespread resolution failures.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Verified network connectivity and identified a name resolution issue. Reviewed DNS configuration, applied the appropriate correction, and verified hostname resolution.

---

<a name="10-unable-to-access-network-drives"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_10-NETWORK_DRIVE_ISSUES-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 10: Network Drive Issues"/>
</h3>

**Category:** Network Resources

**Example Ticket:** HD-010

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

A mapped network drive is disconnected or unavailable.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Disconnected VPN.
- Incorrect UNC path.
- DNS failure.
- File server outage.
- Missing permissions.
- Stale mapped drive connection.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Obtain the affected drive letter and network path.
2. Verify network or VPN connectivity.
3. Confirm that the file server resolves through DNS.
4. Test access using the UNC path.
5. Review existing mapped drives.
6. Confirm the user's access permissions.
7. Reconnect the mapped drive if authorized.
8. Verify access to required files.

**Diagnostic Commands:**

```cmd
net use
nslookup fileserver.example.com
```

**PowerShell Diagnostic Command:**

```powershell
Test-NetConnection fileserver.example.com -Port 445
```

**Example Drive Mapping:**

```cmd
net use Z: \\fileserver\shared /persistent:yes
```

Replace the example server and share names with approved organizational values.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The mapped network drive becomes available.

**Verification:**

Confirm that the user can open the mapped drive and access authorized files.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

File server outage, SMB connectivity restrictions, or unauthorized access.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Verified network connectivity, share availability, and access permissions. Restored the approved network drive mapping and confirmed access.

---

<h2>Microsoft 365 and Software</h2>

<a name="11-outlook-email-issues"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_11-OUTLOOK_EMAIL_ISSUES-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 11: Outlook Email Issues"/>
</h3>

**Category:** Microsoft 365 Support

**Example Ticket:** HD-011

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user cannot send or receive email through Microsoft Outlook.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Network connectivity failure.
- Outlook working offline.
- Mailbox storage limit.
- Authentication failure.
- Damaged Outlook profile.
- Microsoft 365 service outage.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Determine whether sending, receiving, or both are affected.
2. Verify internet connectivity.
3. Test Outlook on the web.
4. Check whether classic Outlook is working offline.
5. Review mailbox storage.
6. Confirm account and license status.
7. Check Microsoft 365 service health if authorized.
8. Restart Outlook.
9. Test classic Outlook in Safe Mode if applicable.
10. Repair or recreate the profile only when appropriate and authorized.
11. Send and receive a test message.

**Classic Outlook Diagnostic Command:**

```cmd
outlook.exe /safe
```

**Administrative Resources:**

- https://outlook.office.com
- https://admin.microsoft.com

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The user can send and receive email.

**Verification:**

Send and receive a test message and confirm normal mailbox synchronization.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Mail flow restrictions, Exchange Online outages, mailbox corruption, or unresolved authentication issues.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Compared desktop and web Outlook functionality. Reviewed connectivity, account status, and mailbox configuration. Verified successful email transmission.

---

<a name="12-microsoft-teams-issues"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_12-MICROSOFT_TEAMS_ISSUES-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 12: Microsoft Teams Issues"/>
</h3>

**Category:** Collaboration Software

**Example Ticket:** HD-012

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user cannot join a Teams meeting or use their microphone or camera.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Incorrect audio or video device selected.
- Disabled camera or microphone permissions.
- Network connectivity issues.
- Outdated Teams application.
- Account or licensing restrictions.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Determine whether the issue affects meetings, chat, or authentication.
2. Verify internet connectivity.
3. Test Teams through the web browser.
4. Check selected microphone, speaker, and camera.
5. Review Windows privacy permissions.
6. Confirm that the correct account is signed in.
7. Check service health if authorized.
8. Restart or update Teams.
9. Repair or reset the application if necessary and approved.
10. Conduct a test call or meeting.

**Administrative Resources:**

- https://teams.microsoft.com
- https://admin.microsoft.com

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The user successfully joins meetings and uses required audio and video devices.

**Verification:**

Conduct a test meeting and confirm microphone, speaker, and camera functionality.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Organization-wide service issues, policy restrictions, or persistent device failures.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Reviewed Teams connectivity, device selection, and Windows privacy permissions. Applied corrective actions and verified meeting functionality.

---

<a name="13-software-installation-failure"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_13-SOFTWARE_INSTALLATION_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 13: Software Installation Failure"/>
</h3>

**Category:** Application Support

**Example Ticket:** HD-013

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user receives an error when attempting to install required software.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Insufficient administrative privileges.
- Incompatible operating system.
- Insufficient disk space.
- Missing dependencies.
- Corrupted installer.
- Application control restrictions.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Obtain the installation error message.
2. Verify that the software is approved.
3. Confirm system requirements.
4. Check available storage.
5. Review required dependencies.
6. Determine whether administrative privileges are required.
7. Use the approved software deployment method.
8. Review installation logs.
9. Retry installation after correcting the identified issue.
10. Launch the application and verify functionality.

**Diagnostic Tools:**

```cmd
appwiz.cpl
eventvwr.msc
systeminfo
```

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

Approved software is installed and operates correctly.

**Verification:**

Launch the application and test the functionality required by the user.

**Security Consideration:**

Never disable security controls or grant permanent administrative access simply to complete an installation.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Application control restrictions, licensing problems, missing deployment permissions, or persistent installation failures.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Verified software approval, system compatibility, storage, and installation requirements. Completed installation using the authorized deployment process.

---

<a name="14-application-crashing-or-freezing"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_14-APPLICATION_CRASHING-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 14: Application Crashing"/>
</h3>

**Category:** Application Troubleshooting

**Example Ticket:** HD-014

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

An application repeatedly crashes or becomes unresponsive.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Insufficient system resources.
- Corrupted application files.
- Incompatible updates.
- Outdated software.
- Conflicting background processes.
- Damaged user profile.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Identify the affected application and version.
2. Determine when the issue began.
3. Ask whether recent changes occurred.
4. Attempt to reproduce the issue.
5. Review CPU, memory, and disk utilization.
6. Close the unresponsive application after considering unsaved work.
7. Review application errors in Event Viewer.
8. Review Reliability Monitor.
9. Apply approved updates or repair the application.
10. Verify normal operation.

**Diagnostic Tools:**

```cmd
taskmgr
eventvwr.msc
perfmon /rel
```

**Relevant Events:**

- Event ID 1000: Application error.
- Event ID 1002: Application hang.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The application operates without repeated crashes or freezing.

**Verification:**

Repeat the operation that previously caused the application to crash and confirm stable performance.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Persistent crashes, data corruption, multiple affected applications, or suspected malware.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Reproduced application failure, reviewed system resources and application logs, and performed approved corrective actions. Verified stable operation.

---

<a name="15-microsoft-365-licensing-issues"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_15-MICROSOFT_365_LICENSING-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 15: Microsoft 365 Licensing"/>
</h3>

**Category:** Microsoft 365 Administration

**Example Ticket:** HD-015

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user receives an Unlicensed Product message when opening Microsoft Office.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Missing Microsoft 365 license.
- Incorrect account signed in.
- Expired subscription.
- Disabled service plan.
- Application activation failure.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Verify the user's identity and account.
2. Confirm that the correct organizational account is signed in.
3. Navigate to the Microsoft 365 Admin Center.
4. Select **Users > Active users**.
5. Locate the affected user.
6. Review **Licenses and apps**.
7. Confirm that the assigned license includes the required application.
8. Request or assign an approved license if authorized.
9. Have the user refresh their application sign-in.
10. Verify successful activation.

**Administrative Portal:**

https://admin.microsoft.com

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The required Microsoft 365 application activates successfully.

**Verification:**

Confirm that the application recognizes the assigned license and that the user can access the required features.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Unavailable licenses, subscription problems, group-based licensing errors, or insufficient administrative permissions.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Reviewed account and license assignment. Corrected the approved licensing configuration and verified successful application activation.

---

<h2>Hardware and Operating Systems</h2>

<a name="16-computer-running-slowly"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_16-SLOW_COMPUTER-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 16: Slow Computer"/>
</h3>

**Category:** Windows Performance

**Example Ticket:** HD-016

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user's workstation is responding slowly.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- High CPU utilization.
- Insufficient available memory.
- High disk utilization.
- Excessive startup applications.
- Insufficient storage.
- Background updates.
- Malware or failing hardware.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Determine when the performance issue began.
2. Identify whether one application or the entire system is affected.
3. Open Task Manager.
4. Review CPU, memory, and disk utilization.
5. Identify resource-intensive processes.
6. Review startup applications.
7. Check available storage.
8. Review recent updates.
9. Run an approved security scan if appropriate.
10. Apply corrective actions and verify performance.

**Diagnostic Tools:**

```cmd
taskmgr
resmon
perfmon
```

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

System responsiveness improves and normal workstation functionality is restored.

**Verification:**

Compare resource utilization before and after troubleshooting and confirm improved responsiveness with the user.

**Security Consideration:**

Do not terminate endpoint security processes or disable corporate security software.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Suspected malware, failing storage, insufficient hardware capacity, or persistent performance issues.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Reviewed workstation resource utilization and startup configuration. Identified the performance bottleneck, applied approved corrective actions, and verified improvement.

---

<a name="17-printer-not-printing"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_17-PRINTER_NOT_PRINTING-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 17: Printer Not Printing"/>
</h3>

**Category:** Peripheral Support

**Example Ticket:** HD-017

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The user sends a document to a printer, but nothing prints.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Printer offline.
- Incorrect printer selected.
- Paper jam or low toner.
- Stuck print job.
- Print Spooler failure.
- Network connectivity or driver issue.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Confirm the correct printer is selected.
2. Verify printer power and physical status.
3. Check paper and toner levels.
4. Review the print queue.
5. Confirm network connectivity for network printers.
6. Cancel the affected stuck print job if authorized.
7. Check the Print Spooler service.
8. Restart the service if appropriate and authorized.
9. Review or reinstall the approved printer driver.
10. Print a test page.

**Diagnostic Commands:**

```cmd
services.msc
```

```powershell
Get-Printer
Get-Service -Name Spooler
```

**Authorized Corrective Command:**

```powershell
Restart-Service -Name Spooler
```

Restarting the spooler can interrupt other print jobs. Assess the impact before proceeding.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The printer successfully processes print jobs.

**Verification:**

Print a test page and confirm that the user can print from their required application.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Hardware failure, print server outage, driver restrictions, or multiple affected users.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Checked printer status, connectivity, print queue, and spooler service. Applied the appropriate correction and verified a successful test print.

---

<a name="18-monitor-or-docking-station-issues"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_18-MONITOR_AND_DOCKING_STATION-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 18: Monitor and Docking Station"/>
</h3>

**Category:** Hardware Support

**Example Ticket:** HD-018

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

An external monitor is not detected when connected to a laptop or docking station.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Loose or damaged cable.
- Incorrect monitor input.
- Docking station power failure.
- Incorrect display configuration.
- Outdated graphics driver.
- Incompatible USB-C port or docking station.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Verify monitor and docking station power.
2. Inspect HDMI, DisplayPort, or USB-C connections.
3. Confirm the correct monitor input.
4. Reconnect the docking station.
5. Open Windows Display Settings.
6. Select **Detect** where available.
7. Use Windows + P to select the correct display mode.
8. Test with a known-good cable or monitor.
9. Review graphics and docking station drivers.
10. Apply approved driver or firmware updates if necessary.
11. Verify external display functionality.

**Diagnostic Tools:**

```cmd
devmgmt.msc
dxdiag
```

**Windows Shortcut:**

```text
Windows + P
```

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The external monitor is detected and displays correctly.

**Verification:**

Confirm the correct resolution, display arrangement, and extended or duplicated display mode.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Damaged hardware, unsupported docking configuration, or persistent graphics failure.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Verified power, cable connections, monitor input, and display configuration. Restored external monitor functionality and confirmed normal operation.

---

<a name="19-windows-update-failure"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_19-WINDOWS_UPDATE_FAILURE-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 19: Windows Update Failure"/>
</h3>

**Category:** Operating System Support

**Example Ticket:** HD-019

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

Windows fails to download or install required updates.

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Insufficient storage.
- Network connectivity issues.
- Pending restart.
- Corrupted system files.
- Windows Update service failure.
- Enterprise update policy restrictions.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Record the Windows Update error code.
2. Review update history.
3. Check available disk space.
4. Verify network connectivity.
5. Determine whether a restart is pending.
6. Confirm the organization's update management policy.
7. Run approved Windows Update diagnostics.
8. Review relevant event logs.
9. Repair system files if indicated and authorized.
10. Retry the approved update.
11. Verify installation and system functionality.

**Diagnostic Commands:**

```cmd
winver
eventvwr.msc
```

**Authorized System Repair Commands:**

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

These commands require administrative privileges and may take time to complete.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

Required Windows updates install successfully.

**Verification:**

Review Windows Update history, confirm successful installation, and verify normal workstation functionality.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Repeated update failures, enterprise policy restrictions, servicing corruption, or failed security updates requiring specialist intervention.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Reviewed update history, error codes, storage, and connectivity. Performed approved diagnostics and corrective actions. Verified update installation.

---

<a name="20-computer-freezing-or-blue-screen"></a>

<h3>
  <img src="https://img.shields.io/badge/SCENARIO_20-SYSTEM_FREEZE_OR_BSOD-0078D4?style=for-the-badge&labelColor=003366" alt="Scenario 20: System Freeze or BSOD"/>
</h3>

**Category:** Operating System and Hardware Support

**Example Ticket:** HD-020

<p>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-D32F2F?style=for-the-badge" alt="Reported Problem"/>
</p>

The workstation freezes unexpectedly or displays a Blue Screen of Death (BSOD).

<p>
  <img src="https://img.shields.io/badge/POTENTIAL_CAUSES-E67E22?style=for-the-badge" alt="Potential Causes"/>
</p>

- Faulty device driver.
- Defective memory.
- Storage failure.
- Overheating.
- Corrupted system files.
- Incompatible software or updates.

<p>
  <img src="https://img.shields.io/badge/TROUBLESHOOTING_PROCEDURE-0078D4?style=for-the-badge" alt="Troubleshooting Procedure"/>
</p>

1. Record the stop code or error message.
2. Determine when the issue began.
3. Ask about recent hardware or software changes.
4. Determine whether the problem can be reproduced safely.
5. Review Event Viewer.
6. Review Reliability Monitor.
7. Check available system resources.
8. Review recent driver and Windows updates.
9. Run approved memory or storage diagnostics if appropriate.
10. Apply authorized corrective actions.
11. Monitor system stability.
12. Escalate persistent failures.

**Diagnostic Tools:**

```cmd
eventvwr.msc
perfmon /rel
mdsched.exe
```

Windows Memory Diagnostic requires a restart. Coordinate with the user before running it.

**Relevant Events:**

- Event ID 41: Unexpected system shutdown.
- Event ID 1001: BugCheck, when recorded.

Event ID 41 indicates an unexpected shutdown but does not independently identify its cause.

<p>
  <img src="https://img.shields.io/badge/EXPECTED_RESOLUTION-228B22?style=for-the-badge" alt="Expected Resolution"/>
</p>

The workstation operates without repeated crashes or freezing.

**Verification:**

Confirm that the system remains stable during normal use. Document the observation period and any recurring errors.

<p>
  <img src="https://img.shields.io/badge/ESCALATION_CRITERIA-7952B3?style=for-the-badge" alt="Escalation Criteria"/>
</p>

Repeated BSOD incidents, suspected hardware failure, data loss, boot failure, or unresolved system instability.

<p>
  <img src="https://img.shields.io/badge/EXAMPLE_TICKET_DOCUMENTATION-003366?style=for-the-badge" alt="Example Ticket Documentation"/>
</p>

> Recorded system error information, reviewed reliability and event logs, and performed approved diagnostics. Documented findings and verified stability or escalated for further investigation.

---

## Essential Help Desk Commands

### Networking Commands

| Command | Purpose |
|---|---|
| `ipconfig` | Display basic IP configuration |
| `ipconfig /all` | Display detailed network configuration |
| `ipconfig /flushdns` | Clear the local DNS resolver cache |
| `ipconfig /displaydns` | Display cached DNS records |
| `ipconfig /release` | Release a DHCP-assigned IP address |
| `ipconfig /renew` | Renew a DHCP lease |
| `ping` | Test network reachability |
| `nslookup` | Investigate DNS resolution |
| `tracert` | Trace the network path |
| `netstat -ano` | Display network connections and process IDs |
| `route print` | Display the routing table |
| `net use` | View and manage network drive mappings |
| `netsh wlan show interfaces` | Display wireless connection information |
| `Test-NetConnection` | Test network and TCP port connectivity using PowerShell |

### Identity and Account Management Commands

| Command | Purpose |
|---|---|
| `whoami` | Identify the current user |
| `whoami /groups` | Display current user group memberships |
| `hostname` | Display the computer name |
| `dsa.msc` | Open Active Directory Users and Computers |
| `gpupdate /force` | Refresh Group Policy |
| `gpresult /r` | Review applied Group Policy |
| `Search-ADAccount -LockedOut` | Identify locked Active Directory accounts |
| `Unlock-ADAccount` | Unlock an authorized Active Directory account |
| `Get-Acl` | Review resource access control information |

### Windows Troubleshooting Commands

| Command | Purpose |
|---|---|
| `systeminfo` | Display system information |
| `taskmgr` | Open Task Manager |
| `eventvwr.msc` | Open Event Viewer |
| `services.msc` | Open Windows Services |
| `devmgmt.msc` | Open Device Manager |
| `appwiz.cpl` | Open Programs and Features |
| `perfmon /rel` | Open Reliability Monitor |
| `perfmon` | Open Performance Monitor |
| `resmon` | Open Resource Monitor |
| `sfc /scannow` | Check and repair protected system files |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Repair the Windows component store |
| `winver` | Display the Windows version |
| `dxdiag` | Open DirectX Diagnostic Tool |
| `mdsched.exe` | Open Windows Memory Diagnostic |
| `outlook.exe /safe` | Start classic Outlook in Safe Mode |
| `Get-Printer` | Display installed printers using PowerShell |
| `Get-Service -Name Spooler` | Check the Print Spooler service |

> [!IMPORTANT]
> Some commands require administrative privileges or additional Windows components. Commands that modify system settings should only be used when appropriate and authorized.

> [!WARNING]
> Releasing an IP address can disconnect a remote support session. Coordinate restarts, service interruptions, and other potentially disruptive actions with the user.

---

## Common Windows Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |
| 4720 | User account created |
| 4722 | User account enabled |
| 4724 | Attempt to reset an account password |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4740 | User account locked out |
| 4767 | User account unlocked |
| 1000 | Application error |
| 1002 | Application hang |
| 1001 | BugCheck, when recorded by the relevant provider |
| 41 | Unexpected system shutdown |

Event IDs should be interpreted alongside their event source, log location, timestamp, and surrounding activity.

---

## Ticket Prioritization

| Priority | Description | Example |
|---|---|---|
| <img src="https://img.shields.io/badge/P1-CRITICAL-D32F2F?style=flat-square"/> | Widespread business-critical outage | Organization-wide authentication outage |
| <img src="https://img.shields.io/badge/P2-HIGH-E67E22?style=flat-square"/> | Significant business disruption | Department unable to access required systems |
| <img src="https://img.shields.io/badge/P3-MEDIUM-0078D4?style=flat-square"/> | Individual user unable to perform required work | Locked account or workstation failure |
| <img src="https://img.shields.io/badge/P4-LOW-228B22?style=flat-square"/> | Minor issue or routine request | Approved software installation request |

Priority should be determined using organizational impact, urgency, and established service-level agreements.

---

## Help Desk Ticket Documentation Template

The following template provides a consistent approach to documenting support incidents.

```text
Ticket ID:

Date and Time:

Affected User:

Department:

Category:

Priority:

Reported Issue:

Business Impact:

Error Message:

Troubleshooting Steps:

1.
2.
3.

Identified Root Cause:

Resolution:

Verification:

User Confirmation:

Escalation Details:

Final Status:
```

> [!CAUTION]
> Never include passwords, authentication codes, recovery secrets, or unnecessary personal information in support tickets.

---

## Example Completed Support Ticket

The following is a simulated support ticket demonstrating the documentation process.

| Field | Details |
|---|---|
| Ticket ID | HD-002 |
| Organization | Westeros Enterprises |
| Affected User | Jon Snow |
| Department | Security |
| Category | Account Management |
| Priority | P3 - Medium |
| Reported Issue | Unable to authenticate to workstation |
| Business Impact | Individual employee unable to access required resources |
| Root Cause | Account locked after repeated incorrect password attempts |
| Troubleshooting | Verified identity, reviewed account status, and investigated authentication failures |
| Resolution | Unlocked account following approved procedures |
| Verification | User successfully authenticated |
| Final Status | <img src="https://img.shields.io/badge/STATUS-RESOLVED-228B22?style=flat-square"/> |

---

## Escalation Guidelines

<p>
  <img src="https://img.shields.io/badge/TIER_1-TIER_2_ESCALATION-7952B3?style=for-the-badge&labelColor=003366"/>
</p>

A Tier 1 technician should escalate incidents when:

- The issue exceeds assigned administrative permissions.
- A business-critical service is unavailable.
- Multiple users are affected.
- A cybersecurity incident is suspected.
- A privileged account is involved.
- Required changes need additional authorization.
- Standard troubleshooting procedures have failed.
- Hardware replacement is required.
- An established SLA requires escalation.

An escalation should include:

- Reported issue.
- Affected users and systems.
- Business impact and urgency.
- Exact error messages.
- Troubleshooting already performed.
- Relevant logs and diagnostic results.
- Current incident status.
- Recommended next steps, when appropriate.

---

## Security Best Practices

<p>
  <img src="https://img.shields.io/badge/SECURITY-LEAST_PRIVILEGE-003366?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/IDENTITY-VERIFICATION-0078D4?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/ACCESS-AUTHORIZATION-003366?style=for-the-badge"/>
</p>

- Verify user identity before resetting passwords or MFA methods.
- Follow the principle of least privilege.
- Obtain approval before granting access.
- Never request a user's password or MFA verification code.
- Protect confidential information in tickets and screenshots.
- Use approved software and administrative tools.
- Follow organizational change management procedures.
- Escalate suspected security incidents.
- Document administrative actions.
- Verify functionality before closing support tickets.

---

## Practical Lab Progress

This checklist tracks hands-on validation of the troubleshooting scenarios. Scenarios should be marked complete only after practical testing and documentation.

### Account and Access Management

- [ ] 01 - Forgotten password
- [ ] 02 - Locked user account
- [ ] 03 - MFA authentication failure
- [ ] 04 - Unable to log in
- [ ] 05 - Access denied to files or folders

### Networking and Connectivity

- [ ] 06 - No internet connection
- [ ] 07 - Wi-Fi connection issues
- [ ] 08 - VPN connection failure
- [ ] 09 - DNS resolution issues
- [ ] 10 - Unable to access network drives

### Microsoft 365 and Software

- [ ] 11 - Outlook email issues
- [ ] 12 - Microsoft Teams issues
- [ ] 13 - Software installation failure
- [ ] 14 - Application crashing or freezing
- [ ] 15 - Microsoft 365 licensing issues

### Hardware and Operating Systems

- [ ] 16 - Computer running slowly
- [ ] 17 - Printer not printing
- [ ] 18 - Monitor or docking station issues
- [ ] 19 - Windows Update failure
- [ ] 20 - Computer freezing or blue screen

---

## Related Hands-On Projects

This knowledge base complements my practical IT infrastructure, identity management, and technical support projects.

<table>
  <tr>
    <td width="150" align="center">
      <img src="https://i.imgur.com/pU5A58S.png" width="130" alt="Active Directory"/>
    </td>
    <td>
      <h3>Active Directory Infrastructure and User Management</h3>
      <p>Deployment and administration of a Windows Server Active Directory environment using Microsoft Azure virtual machines.</p>
      <ul>
        <li>Domain controller deployment</li>
        <li>User account administration</li>
        <li>Password resets and account unlocking</li>
        <li>Group Policy configuration</li>
        <li>PowerShell automation</li>
        <li>DNS and authentication troubleshooting</li>
      </ul>
      <a href="https://github.com/DavidDanielz/configure-ad">
        <img src="https://img.shields.io/badge/VIEW_PROJECT-0078D4?style=for-the-badge&logo=github&logoColor=white"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="150" align="center">
      <img src="https://img.shields.io/badge/Microsoft-Entra_ID-0078D4?style=for-the-badge&labelColor=003366" alt="Microsoft Entra ID"/>
    </td>
    <td>
      <h3>Microsoft Entra ID User Support Lab</h3>
      <p>A cloud identity support lab demonstrating account administration, authentication troubleshooting, and MFA recovery.</p>
      <ul>
        <li>Cloud identity management</li>
        <li>Security group administration</li>
        <li>Multifactor authentication</li>
        <li>MFA recovery</li>
        <li>Session revocation</li>
        <li>Audit and sign-in log analysis</li>
      </ul>
      <a href="https://github.com/DavidDanielz/Entra-ID-User-Support-Lab">
        <img src="https://img.shields.io/badge/VIEW_PROJECT-0078D4?style=for-the-badge&logo=github&logoColor=white"/>
      </a>
    </td>
  </tr>
  <tr>
    <td width="150" align="center">
      <img src="https://i.imgur.com/Clzj7Xs.png" width="130" alt="osTicket"/>
    </td>
    <td>
      <h3>osTicket Help Desk Ticketing System</h3>
      <p>Deployment, configuration, and administration of a Help Desk ticketing system with simulated enterprise support incidents.</p>
      <ul>
        <li>Ticketing system deployment</li>
        <li>Ticket lifecycle management</li>
        <li>Ticket prioritization</li>
        <li>SLA configuration</li>
        <li>Incident documentation</li>
        <li>Ticket escalation and resolution</li>
      </ul>
      <a href="https://github.com/DavidDanielz/osticket-prereqs">
        <img src="https://img.shields.io/badge/VIEW_PROJECT-0078D4?style=for-the-badge&logo=github&logoColor=white"/>
      </a>
    </td>
  </tr>
</table>

---

## What I Am Learning

Developing this knowledge base reinforces the importance of approaching technical problems systematically rather than relying on assumptions or immediately applying a solution.

Effective IT support requires more than technical knowledge. It requires clear communication, patience, attention to detail, security awareness, and the ability to understand how technical problems affect the people experiencing them.

My objective is not simply to memorize troubleshooting commands, but to understand why a problem occurs, how to investigate it, and how to resolve it without creating additional problems.

Coming from a strong customer service background, I understand the importance of remaining calm under pressure, communicating clearly, and following through until an issue is resolved.

This repository will continue to evolve as I develop additional hands-on experience and expand my knowledge of enterprise IT support.

---

## Additional Resources

- [Microsoft Learn](https://learn.microsoft.com/)
- [Windows Documentation](https://learn.microsoft.com/en-us/windows/)
- [Microsoft Entra Documentation](https://learn.microsoft.com/en-us/entra/)
- [Microsoft 365 Documentation](https://learn.microsoft.com/en-us/microsoft-365/)
- [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Support](https://support.microsoft.com/)
- [osTicket Documentation](https://docs.osticket.com/)

---

## Author

<h3>David Peralta</h3>

IT Support | Help Desk | Active Directory | Microsoft Entra ID | Azure | DNS & Networking | Technical Troubleshooting

<p>
  <a href="https://www.linkedin.com/in/daviddperalta/">
    <img src="https://img.shields.io/badge/LinkedIn-0078D4?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://github.com/DavidDanielz">
    <img src="https://img.shields.io/badge/GitHub-003366?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
  <a href="mailto:david.peralta.tech@gmail.com">
    <img src="https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <i>Identify the problem. Investigate the cause. Implement the solution. Verify the results.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/KNOWLEDGE_BASE-CONTINUOUSLY_EVOLVING-0078D4?style=for-the-badge&labelColor=003366"/>
</p>
