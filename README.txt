WINDOWS SYSTEM & NETWORK INSPECTOR
Version 1.0.0
Portable Windows x64 release

OVERVIEW
Windows System & Network Inspector is a read-only desktop utility for viewing
selected system and network information from the Windows computer on which it
runs.

The application is intended for Windows 10 and Windows 11, 64-bit (x64).
The published build is self-contained and does not require a separate .NET
runtime installation.

FEATURES
- Overview of collected system and network information.
- System information, including Windows, hardware, memory, and storage details.
- Network adapter information, including adapter status, IP addresses, MAC
  addresses, gateways, DNS settings, DHCP state, link speed, and traffic
  counters where Windows makes those values available.
- Diagnostics showing collection status, warnings, and errors.
- Manual refresh of collected information.
- Copying selected summaries and exporting a local diagnostic report.

READ-ONLY AND PRIVACY
This release is designed for inspection only.
- It does not provide controls to change network, firewall, or system settings.
- It does not require administrator privileges for normal operation.
- It does not intentionally upload collected information or send it to a
  remote service.
- Reports are created locally only when the user chooses to export one.

Some information may be unavailable depending on Windows permissions, device
hardware, adapter state, or the configuration of the computer. A missing value
does not necessarily indicate a fault. The Diagnostics tab reports collection
warnings and errors where available.

HOW TO RUN
1. Extract the ZIP package to a folder on the Windows computer.
2. Open the extracted WInspector-1.0.0 folder.
3. Double-click WInspector.exe.
4. Use Refresh to collect the latest available information.
5. Use the Diagnostics tab to review collection warnings or errors.

Do not run the executable directly from inside the ZIP file.

SYSTEM REQUIREMENTS
- Windows 10 or Windows 11, 64-bit (x64).
- A standard Windows user account is sufficient for normal operation.
- Internet access is not required for local system and network inspection.
- No separate .NET runtime installation is required for this self-contained
  release.

RELEASE INFORMATION
Product: Windows System & Network Inspector
Version: 1.0.0
Architecture: Windows x64
Distribution: Portable, self-contained executable
Mode: Read-only

SUPPORT AND LIMITATIONS
This release reports information exposed by Windows and the available hardware
and network interfaces. It is not a network diagnostic scanner, security
assessment tool, antivirus product, or system configuration utility.

If a value is shown as unavailable, review the Diagnostics tab. Adapter
statistics and configuration details can vary by adapter, driver, and Windows
version.

LICENCE
No licence terms are included in this package. All rights and permissions
remain with the project owner unless a separate licence is provided.
