# TryHackMe Lab: Windows Fundamentals 1

## Project Summary

This project documents my hands-on practice with Windows Fundamentals 1 through TryHackMe. The goal was to build practical Windows knowledge for entry-level help desk, desktop support, and IT support roles.

## Lab Details

- Platform: TryHackMe
- Room: Windows Fundamentals 1
- Category: Windows basics
- Focus: Windows desktop, file system, users, permissions, system tools, and troubleshooting
- Status: Completed

## Skills Practiced

- Navigated the Windows desktop environment
- Reviewed Windows editions and basic operating system history
- Learned about the NTFS file system
- Reviewed the Windows folder and System32 folder
- Used Windows environment variables
- Reviewed local users and groups
- Learned the purpose of User Account Control
- Used Control Panel and system settings
- Reviewed Task Manager
- Connected Windows tools to help desk troubleshooting

## Tools Used

- TryHackMe
- Windows virtual machine
- File Explorer
- Control Panel
- Task Manager
- Local Users and Groups
- Command Prompt
- Windows Settings

## Section 1: Windows Editions
<img width="1415" height="834" alt="screenshots03-windows-editions" src="https://github.com/user-attachments/assets/8c88656a-3fb7-4d2d-bb90-f08a4ea7e500" />

In this section, I reviewed different Windows versions and editions. I learned that Windows is widely used in home and business environments, which makes it important for IT support roles.

### Help Desk Connection

Help desk technicians need to know the Windows edition because some features are only available in certain versions. For example, business features may be available in Windows Pro or Enterprise but not in Windows Home.

## Section 2: Windows Desktop
<img width="1188" height="867" alt="screenshots04-windows-desktop" src="https://github.com/user-attachments/assets/8435482b-af98-4ab4-8d0a-6564929c9345" />

In this section, I reviewed the Windows desktop, Start Menu, taskbar, search box, notification area, and basic navigation features.

### What I Learned

The Windows desktop gives users access to applications, settings, files, and system notifications. Understanding the desktop layout helps with guiding users through basic support steps.

### Help Desk Connection

A help desk technician may need to walk a user through opening Settings, checking network status, using search, or finding system tools.

## Section 3: File System and NTFS
<img width="1301" height="793" alt="screenshots05-ntfs-file-system" src="https://github.com/user-attachments/assets/406646af-70d1-409f-81e2-91d25933cce2" />

In this section, I learned that NTFS stands for New Technology File System. NTFS is used by modern Windows systems and supports features like file permissions, large file sizes, compression, and encryption.

### Help Desk Connection

NTFS permissions matter in support roles because users may have issues accessing files, folders, or shared drives. Understanding permissions helps troubleshoot access problems.

## Section 4: Windows and System32 Folders
<img width="1822" height="761" alt="screenshots07-system32-folder" src="https://github.com/user-attachments/assets/2efa931d-955f-4096-8ede-572b62c5c192" />

In this section, I reviewed the Windows folder and System32 folder. These folders contain important operating system files, tools, and system components.

I also learned that `%windir%` is an environment variable that points to the Windows directory.

### Help Desk Connection

Support technicians should know that system folders are important and should not be changed without a clear reason. Damaging system files can cause Windows errors or boot problems.

## Section 5: Basic Windows Commands

I practiced basic Windows commands to identify the logged-in user, computer name, network configuration, and system information.

### Commands Practiced

```cmd
whoami
hostname
ipconfig
systeminfo
```
<img width="934" height="534" alt="Screenshot 2026-05-26 065207" src="https://github.com/user-attachments/assets/442b8565-ad68-46cd-91b9-85eb5b3a47cc" />
<img width="939" height="534" alt="Screenshot 2026-05-26 065402" src="https://github.com/user-attachments/assets/6726e532-2f94-434d-a592-244886f18ab8" />
<img width="939" height="540" alt="Screenshot 2026-05-26 065314" src="https://github.com/user-attachments/assets/1fbbea5d-e2a9-4202-903c-9993ecc550bd" />
<img width="918" height="518" alt="Screenshot 2026-05-26 065236" src="https://github.com/user-attachments/assets/30602e45-e8e0-4512-8aff-444729a40aca" />

## Section 6: Local Users and Groups
<img width="924" height="741" alt="screenshots09-local-users-and-groups" src="https://github.com/user-attachments/assets/b9bd88ad-9969-49b8-9f11-d46c167b891b" />

In this section, I reviewed local users and groups on a Windows system. I learned that user accounts control login access, while groups help manage permissions.

### What I Learned

Local users are accounts stored on the computer. Groups allow administrators to assign permissions to multiple users at once.

### Help Desk Connection

This connects to help desk work because technicians often deal with login issues, disabled accounts, password problems, and access requests.

## Section 7: User Account Control
<img width="790" height="654" alt="screenshots10-user-account-control" src="https://github.com/user-attachments/assets/ffca4780-6b86-4145-83a7-1e19d2073b44" />

In this section, I learned that User Account Control helps prevent unauthorized system changes by prompting for approval when an action requires administrator permission.

### Help Desk Connection

User Account Control matters in support roles because users may need help understanding why Windows is asking for administrator approval. It also helps protect systems from unwanted changes.

## Section 8: Control Panel
<img width="796" height="613" alt="screenshots11-control-panel" src="https://github.com/user-attachments/assets/946ec587-2ffe-4e88-83d5-32cda2eea28d" />

In this section, I reviewed Control Panel and common system settings. Control Panel allows users and technicians to manage hardware, programs, network settings, user accounts, and system configuration.

### Help Desk Connection

Control Panel is useful for troubleshooting printers, programs, network settings, user accounts, and system settings.

## Section 9: Task Manager
<img width="687" height="579" alt="screenshots12-task-manager" src="https://github.com/user-attachments/assets/bf331f07-82a4-40ea-815f-d30ace17afa0" />

In this section, I reviewed Task Manager. Task Manager shows running applications, background processes, CPU usage, memory usage, startup apps, users, and services.

### Help Desk Connection

Task Manager helps troubleshoot slow computers, frozen applications, high CPU usage, high memory usage, and startup performance issues.

## Example Help Desk Scenario

### Issue

A user reports that their Windows computer is running slowly.

### Troubleshooting Steps

1. Ask the user when the issue started.
2. Check if the issue happens with one application or the whole computer.
3. Open Task Manager.
4. Review CPU, memory, and disk usage.
5. Check startup applications.
6. Restart the affected application if needed.
7. Reboot the computer if the issue continues.
8. Document the issue, steps taken, and result.

### Tools Used

- Task Manager
- Windows Settings
- Control Panel
- Command Prompt

### Result

This process helps identify if the issue is caused by a frozen application, high resource usage, too many startup apps, or a larger Windows problem.

## Key Takeaway

Windows Fundamentals 1 helped me build a stronger foundation in Windows support. I practiced using common Windows tools and connected them to real help desk tasks like checking system information, reviewing users, checking network settings, and troubleshooting performance issues.
