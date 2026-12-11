# Latest from the PowerShell Gallery Filtered
![PS](images/powershell-emoji.png)

These are the latest 250 modules published to the [PowerShell Gallery](https://powershellgallery.org). Azure and AWS modules published by Microsoft and Amazon have been __excluded__ from this report. The newest modules are listed first. Use `Import-Module` to install them or check the online repository for more information.

## [GoogleTagManager](https://www.powershellgallery.com/Packages/GoogleTagManager/0.2.3) | 0.2.3

### Published: 12/11/2026 01:53:47 by electblake

Google Tag Manager API v2 through the official Google .NET SDK.

__Downloads__: 0 | __Repository__: 

## [SecureMFA_DSAR_TOOLS](https://www.powershellgallery.com/Packages/SecureMFA_DSAR_TOOLS/3.0.1.1) | 3.0.1.1

### Published: 12/11/2026 00:38:33 by SecureMFA.com

SecureMFA DSAR Tools.

An add-on to the SecureMFA DSAR Portal that lets you enable additional capabilities such as malware scanning and clean storage release, and provides functions to manage and review DSAR intake payload and telemetry across different SecureMFA DSAR components. All DSAR tools are developed as an open-source tools so the code can be modified and adapted for custom integrations free of charge, as no license is required for local infrastructure needs or integrations with different systems.

Prerequisites

- Azure CLI (>= 2.91.0) authenticated to the target Azure subscription.
- Exsisting SecureMFA DSAR Intake Portal Deployment
- OS with Windows x64 architecture or Linux x64.
- Minimum ASP.NET Core 10.0 Runtime for Linux container host
- Minimum Node.js v24 runtime for the Azure Functions

For quick start details visit https://www.securemfa.com/downloads/dsar-tools

__Downloads__: 0 | __Repository__: https://www.securemfa.com/

## [PSTcpIp](https://www.powershellgallery.com/Packages/PSTcpIp/9.2.3) | 9.2.3

### Published: 12/11/2026 00:29:48 by Anthony Guimelli

Provides cmdlets to perform various TCPIP and TLS/SSL related tasks.

__Downloads__: 19,192 | __Repository__: https://github.com/anthonyg-1/PSTcpIp

## [WindowsDeviceLink](https://www.powershellgallery.com/Packages/WindowsDeviceLink/1.1.1) | 1.1.1

### Published: 12/10/2026 23:30:30 by Rory Vossepoel

Generate TPM-backed DeviceLink identity information, inspect and reset local DeviceLink firmware state, identify the expected source tenant from local DeviceLink registry/JWT metadata, export the official Windows-generated .devicelink.csv, query/pre-associate/remove Microsoft Intune Device Association records for Windows Autopilot Device Preparation, test native DeviceLink discovery, complete device-side association with guarded post-state verification, support safe offboarding and multitenant reconcile workflows, and provide combined diagnostics, runtime validation, health assessment, non-destructive repair planning, readiness preflight, safe Association JWT validation, safe idempotent initialization, and an optional Windows operator GUI for inspection, onboarding, offboarding, tenant selection and activity logging. Local DeviceLink identity, local tenant correlation, firmware state, native association completion, and tenant-side Device Association are exposed as explicit separate operations.

__Downloads__: 0 | __Repository__: https://github.com/roryvossepoel/WindowsDeviceLink

## [macss-devops](https://www.powershellgallery.com/Packages/macss-devops/8.1.2) | 8.1.2

### Published: 12/10/2026 23:28:45 by ccisne.dev

Automation and deployment toolkit for DevOps workflows across Flutter, Node.js, SQL Server, PostgreSQL, Cloud Run, and repository governance.

__Downloads__: 74 | __Repository__: https://github.com/ccisnedev/PSDevOps

## [Docker-BuildAgent](https://www.powershellgallery.com/Packages/Docker-BuildAgent/2.6.0) | 2.6.0

### Published: 12/10/2026 23:27:13 by The-Running-Dev

A PowerShell module for orchestrating Docker-based builds with the Docker-BuildAgent.

__Downloads__: 0 | __Repository__: https://build-agent.subzerodev.com/docs/powershell-module

## [Shmuelie.Git](https://www.powershellgallery.com/Packages/Shmuelie.Git/0.12.1) | 0.12.1

### Published: 12/10/2026 23:22:48 by Shmueli Englard

Git repository, worktree, completion, status, and PSReadLine prediction helpers.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [d365bap.tools](https://www.powershellgallery.com/Packages/d365bap.tools/0.5.42) | 0.5.42

### Published: 12/10/2026 23:18:47 by Mötz Jensen

Tools used for Business Application Platform, One Dynamics One Platform - D365FO + Dataverse

__Downloads__: 2,179 | __Repository__: 

## [SXL](https://www.powershellgallery.com/Packages/SXL/0.3.0) | 0.3.0

### Published: 12/10/2026 23:06:25 by SXL contributors

SXL core 0.3 PowerShell cmdlets, backed by Sxl.Core.

__Downloads__: 0 | __Repository__: https://github.com/sxl-lang/sxl-powershell

## [FogApi](https://www.powershellgallery.com/Packages/FogApi/2612.11.4) | 2612.11.4

### Published: 12/10/2026 22:47:34 by JJ Fullmer FOG Project

# FOG Api Powershell Module

This is a powershell module to simplify the use of the Fog Project API.
This module is used to easily run Fog API commands on your fogserver from a powershell console or script.
FOG is an opensource tool for imaging comptuters, this module uses the API on your internal fog server to 
perform almost any operation you can do in the GUI of Fog and provides you with the ability to extend things further.
It can be used to create more automation or to simply have a command line method of controlling fog operations.
This essentially gives you a crossplatform commandline interface for fog tasks and makes many things easier to automate.

Docs for this module can be found at https://fogapi.readthedocs.io/en/latest/

For more information about FOG see

- https://FOGProject.org
- https://docs.fogproject.org
- https://github.com/FOGProject
- https://github.com/FOGProject/fogproject
- https://forums.fogproject.org

# Versioning

The versioning of this module follows this pattern

`{Year|Month}.{Major Version}.{Revision #}`

See https://github.com/darksidemilk/FogApi?tab=readme-ov-file#versioning for more info

# Usage

You can use Set-fogserverSettings to set your fogserver hostname and api keys.
Or, the first time you try to run a command the settings.json file will automatically open in an OS Specific editor.
You can also open the settings.json file and edit it manually before running your first command.
The default settings are explanations of where to find the proper settings since json cannot have comments

Once the settings are set you can utilze the fog documentation found here https://news.fogproject.org/simplified-api-documentation/ that was used to model the parameters for Get-FogObject, Update-FogObject, and Remove-FogObject.
You can also utilize simpler functions of common tasks, see the links below for more info.

# Additional info

  - Examples and More: https://github.com/darksidemilk/FogApi/blob/master/README.md
  - All Commands - https://fogapi.readthedocs.io/en/latest/commands/
  - FogForums module thread: https://forums.fogproject.org/topic/12026/powershell-api-module/2
  - Full change log available at https://fogapi.readthedocs.io/en/latest/ReleaseNotes/

__Downloads__: 49,288 | __Repository__: https://github.com/darksidemilk/FogApi

## [PSPublishModule](https://www.powershellgallery.com/Packages/PSPublishModule/3.0.205) | 3.0.205

### Published: 12/10/2026 22:39:54 by Przemyslaw Klys

Build, test, version, sign, and publish PowerShell modules with reusable PowerForge pipelines.

__Downloads__: 17,213 | __Repository__: https://github.com/EvotecIT/PSPublishModule

## [RadioArchive](https://www.powershellgallery.com/Packages/RadioArchive/0.14.0) | 0.14.0

### Published: 12/10/2026 22:11:02 by RadioArchive contributors

Manage a RadioArchive radio from PowerShell as one of its admins: sign in through its Authentik, and manage systems, talkgroups, units, groups and tags, call artwork and regions, attachments, recorders, retention and accounts, import and export the setup, see rejected calls, and save recordings, hidden talkgroups included.

__Downloads__: 0 | __Repository__: https://github.com/RIKIKU/RadioArchive

## [GenXdev](https://www.powershellgallery.com/Packages/GenXdev/3.39.0) | 3.39.0

### Published: 12/10/2026 21:40:27 by genXdev

An all-in-one PowerShell toolkit combining AI, browser automation, media control, databases, and Windows utilities into one module.

__Downloads__: 883 | __Repository__: https://powershell.genxdev.net/#GenXdev

## [Greenroom](https://www.powershellgallery.com/Packages/Greenroom/0.8.1) | 0.8.1

### Published: 12/10/2026 21:04:02 by Tyler Vigario

Always-on Claude Code Remote Control sessions on Windows. Each instance starts hidden at logon, stays supervised, and is revealed on demand with its full live scrollback. Windows-only: depends on Task Scheduler, Windows Terminal and user32.

__Downloads__: 0 | __Repository__: https://github.com/TylerVigario/greenroom-win

## [Fortytwo.Collections.Criteria](https://www.powershellgallery.com/Packages/Fortytwo.Collections.Criteria/1.63.3) | 1.63.3

### Published: 12/10/2026 19:53:01 by Fortytwo

Client for the Fortytwo Galaxy Collections Criteria API, which allows you to create and manage collection criteria for various applications and services.

__Downloads__: 156 | __Repository__: 

## [DriverAutomationToolCore](https://www.powershellgallery.com/Packages/DriverAutomationToolCore/10.5.4) | 10.5.4

### Published: 12/10/2026 19:06:17 by Maurice Daly

Driver Automation Tool core module: the function library behind the Driver Automation Tool, which downloads, extracts and packages OEM driver and BIOS updates for Configuration Manager and Intune. For scripting; install DriverAutomationTool-Official for the full tool with its UI. Settings, logs and downloads are kept in %ProgramData%\Driver Automation Tool.

__Downloads__: 0 | __Repository__: https://github.com/maurice-daly/DriverAutomationTool

## [DriverAutomationTool-Official](https://www.powershellgallery.com/Packages/DriverAutomationTool-Official/10.5.4) | 10.5.4

### Published: 12/10/2026 19:06:16 by Maurice Daly

Driver Automation Tool: downloads, extracts and packages OEM driver and BIOS updates (Dell, HP, Lenovo, Microsoft Surface, Acer, Panasonic, Fujitsu) for Configuration Manager and Intune. Run Start-DriverAutomationTool from an elevated PowerShell to open the tool, or Start-DATHeadlessBuild for unattended builds. Settings, logs and downloads are kept in %ProgramData%\Driver Automation Tool.

__Downloads__: 0 | __Repository__: https://github.com/maurice-daly/DriverAutomationTool

## [DriverAutomationTool](https://www.powershellgallery.com/Packages/DriverAutomationTool/10.5.4) | 10.5.4

### Published: 12/10/2026 19:06:14 by Maurice Daly

Driver Automation Tool: downloads, extracts and packages OEM driver and BIOS updates (Dell, HP, Lenovo, Microsoft Surface, Acer, Panasonic, Fujitsu) for Configuration Manager and Intune. Run Start-DriverAutomationTool from an elevated PowerShell to open the tool, or Start-DATHeadlessBuild for unattended builds. Settings, logs and downloads are kept in %ProgramData%\Driver Automation Tool.

__Downloads__: 66 | __Repository__: https://github.com/maurice-daly/DriverAutomationTool

## [Network-Tools](https://www.powershellgallery.com/Packages/Network-Tools/1.3.1) | 1.3.1

### Published: 12/10/2026 18:49:30 by Network Engineering Tools Ryan Gubele

Network Tools 1.3.1 is a PowerShell 7 toolkit for network engineers on Windows and Linux.

Measure network bandwidth with Invoke-BandwidthTest (Invoke-BWTest), including bidirectional TCP or UDP throughput, packet loss, round-trip time, jitter, and optional SVG and CSV recordings. Test against Network Tools, iperf3, iperf2, and MikroTik btest peers. Thank you to Ryan Gubele (https://github.com/ryangubele) for writing the network bandwidth test.

Use Invoke-BandwidthMonitor (Invoke-BwMon) for live SNMP interface monitoring with bandwidth meters, error and discard counters, alerts, and grid, errors, and list views. Get-SnmpInterface provides interface inventory, sampled traffic rates, and error deltas for scripts. Both support SNMP v1, v2c, and v3.

Discover hosts with Invoke-NetworkScan, a parallel ping sweep that streams results and can resolve DNS names and MAC vendors. Test TCP connectivity with Test-TcpPort, identify MAC vendors with Resolve-MacVendor, convert CIDR prefixes with Convert-FromCidr, and send UDP broadcast traffic with Send-Stimulus.

Find local devices and services with Invoke-DiscoveryListener. Announce this host with Send-DiscoveryAdvertisement.

Compare DNS and DNS-over-HTTPS answers with Invoke-DnsQuery, trace delegations from the roots, and check mail policy records. Domain-verification TXT records are labeled from a schema-versioned vendor list that refreshes itself (opt out with NETWORK_TOOLS_NO_AUTO_UPDATE=1; refresh on demand with Update-DnsTxtProviderList). Start-NetworkToolsWebUI runs independent DNS watches alongside the other tools.

Run a temporary DNS server with Invoke-DnsServer. Serve authoritative zones or individual overrides, forward queries to existing resolvers, or resolve them from the public roots. The web UI can run and edit multiple DNS listeners.

Inspect DHCPv4 exchanges with Invoke-DhcpClient. Run Invoke-DhcpServer on a local interface to assign leases and advertise network and PXE boot settings.

Transfer files with Start-TftpServer and Invoke-TftpClient. Inspect local connections with Get-LocalSocket and host details with Get-NetworkHostInfo.

Inspect TLS certificates with Get-TlsCertificate and calculate IPv4 subnet details with Invoke-SubnetCalculator, using an address with a prefix or subnet mask in one field. Install-NetworkToolsXdp installs the optional Windows XDP runtime.

__Downloads__: 0 | __Repository__: 

## [BrowserBox-Installer](https://www.powershellgallery.com/Packages/BrowserBox-Installer/21.1.2) | 21.1.2

### Published: 12/10/2026 18:27:05 by browserbox@dosaygo.com

Official installer for BrowserBox Remote Browser Isolation on Windows. Secure 60 FPS streaming of isolated browser sessions. Requires a License Key from https://browserbox.io/go/pkg-psgallery?to=evaluate

__Downloads__: 7,048 | __Repository__: https://browserbox.io/go/pkg-psgallery?to=evaluate

## [IntuneAssignmentChecker](https://www.powershellgallery.com/Packages/IntuneAssignmentChecker/4.5.0) | 4.5.0

### Published: 12/10/2026 18:18:16 by Ugur Koc

Analyze and audit Microsoft Intune policy assignments. Check user, group, and device assignments, simulate group membership changes, search policies and settings, generate HTML reports, and more.

__Downloads__: 15,792 | __Repository__: https://github.com/ugurkocde/IntuneAssignmentChecker

## [PowerShellUniversal.Component.Pivot](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Pivot/0.15.0) | 0.15.0

### Published: 12/10/2026 18:11:08 by eizedev

Pivot report builder for PowerShell Universal apps (docs: https://powershell-universal-components.eize.dev/pivot/): readers drag fields into rows, columns, values and filters and get a table or a chart, with date grouping, drill-down to the source rows, templates, undo, Excel, CSV, PNG, SVG and HTML export and the reader's own CSV, JSON and Excel files read in the browser; light and dark theme, English and German, fed straight from SQL DataTables, REST results and PowerShell objects.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/pivot/

## [M365DSC.mgx](https://www.powershellgallery.com/Packages/M365DSC.mgx/2.1.12) | 2.1.12

### Published: 12/10/2026 18:05:23 by Thomas Maillo Grome Fabien Tschanz

Resilient companion for Microsoft.Graph PowerShell. Adds retry, circuit breaker, rate limiting, streaming pagination, batching, and fan-out to any Graph API endpoint.

__Downloads__: 0 | __Repository__: https://github.com/Microsoft365DSC/mgx

## [SambaAD](https://www.powershellgallery.com/Packages/SambaAD/0.5.0) | 0.5.0

### Published: 12/10/2026 17:46:04 by HardenSamba

Harden Box for Samba AD: the Active Directory cmdlets of the Windows module, for Samba AD, over Active Directory Web Services.

__Downloads__: 0 | __Repository__: https://github.com/HardenSamba/Harden-Box-For-Samba-AD-Powershell

## [Transferetto](https://www.powershellgallery.com/Packages/Transferetto/2.0.5) | 2.0.5

### Published: 12/10/2026 17:32:30 by Przemyslaw Klys

Transferetto provides reusable .NET and PowerShell data transfer across filesystems, FTP, FTPS, SFTP, SCP, FXP, Amazon S3 and S3-compatible storage, Azure Blob Storage, and SSH operations.

__Downloads__: 14,066,505 | __Repository__: https://github.com/EvotecIT/Transferetto

## [ConsoleMonster](https://www.powershellgallery.com/Packages/ConsoleMonster/3.2.1) | 3.2.1

### Published: 12/10/2026 17:31:12 by Przemyslaw Klys

Readable output for the commands you already run, and tables, trees, charts, live runs, dashboards, menus and forms when you need more. One engine for Windows PowerShell 5.1, PowerShell 7 and .NET, with no extra modules to install and plain text when output is redirected.

__Downloads__: 2,849 | __Repository__: https://consolemonster.dev/

## [FabricClientX](https://www.powershellgallery.com/Packages/FabricClientX/0.1.3) | 0.1.3

### Published: 12/10/2026 17:30:57 by Przemyslaw Klys

Microsoft Fabric and Power BI automation for PowerShell

__Downloads__: 0 | __Repository__: https://github.com/EvotecIT/DbaClientX

## [PowerBGInfo](https://www.powershellgallery.com/Packages/PowerBGInfo/2.0.10) | 2.0.10

### Published: 12/10/2026 17:30:30 by Przemyslaw Klys

PowerBGInfo is a module that allows you to create background images with information about your environment.

__Downloads__: 612,914 | __Repository__: https://powerbginfo.com/

## [WizCloud](https://www.powershellgallery.com/Packages/WizCloud/1.0.1) | 1.0.1

### Published: 12/10/2026 17:30:01 by Przemyslaw Klys

WizCloud is a PowerShell module that provides a set of cmdlets for managing and interacting with Wiz.io service

__Downloads__: 60 | __Repository__: https://github.com/EvotecIT/WizCloud

## [Mailozaurr](https://www.powershellgallery.com/Packages/Mailozaurr/3.1.5) | 3.1.5

### Published: 12/10/2026 17:08:02 by Przemyslaw Klys

PowerShell email toolkit for SMTP, IMAP, POP3, Microsoft Graph, Gmail, SendGrid, Mailgun, and Amazon SES, with message-file, PST/OST archive, signing, and encryption workflows.

__Downloads__: 1,245,739 | __Repository__: https://github.com/EvotecIT/MailoZaurr

## [DTX.Cloud.Management](https://www.powershellgallery.com/Packages/DTX.Cloud.Management/1.40.52) | 1.40.52

### Published: 12/10/2026 16:50:39 by Platform Operations Team

Dotmatics cloud automation tool.

__Downloads__: 41,118 | __Repository__: 

## [PSEventViewer](https://www.powershellgallery.com/Packages/PSEventViewer/4.2.2) | 4.2.2

### Published: 12/10/2026 16:43:19 by Przemyslaw Klys

High-performance typed Windows Event Log queries, reports, exports, watchers, WEC, custom providers, diagnostics, and administration for PowerShell.

__Downloads__: 1,046,177 | __Repository__: https://github.com/EvotecIT/EventViewerX

## [Avm.Authoring](https://www.powershellgallery.com/Packages/Avm.Authoring/1.10.9) | 1.10.9

### Published: 12/10/2026 16:26:21 by Azure Verified Modules

Cross-platform PowerShell CLI for Azure Verified Modules authors. Check and fix Terraform modules locally, then validate changes before opening a pull request. Includes formatting, linting, policy checks, and Terraform validation.

__Downloads__: 42 | __Repository__: https://github.com/Azure/azure-verified-modules-tools

## [PS365](https://www.powershellgallery.com/Packages/PS365/0.8.0) | 0.8.0

### Published: 12/10/2026 16:21:21 by Bastien Perez

Module PS365

__Downloads__: 557 | __Repository__: https://github.com/bastienperez/PS365

## [SqlReliabilityKit](https://www.powershellgallery.com/Packages/SqlReliabilityKit/0.10.0) | 0.10.0

### Published: 12/10/2026 15:46:46 by Deepesh Dhake

A SQL Server reliability toolkit: backup restore-chain checks with optional test restore and DBCC CHECKDB, Query Store regression analysis, and HTML recoverability reports. Built on dbatools.

__Downloads__: 0 | __Repository__: https://github.com/deepeshd87/SqlReliabilityKit

## [OEMWrapPS](https://www.powershellgallery.com/Packages/OEMWrapPS/1.1.16) | 1.1.16

### Published: 12/10/2026 15:40:54 by Gary Blok (@gwblok)

PowerShell module wrapping OEM hardware management functions for Dell and HP devices. Includes Dell BIOS WMI management, Dell Command Update (DCU), native Dell and HP model-catalog update scanning and installation, Dell Warranty retrieval, and HP Image Assistant (HPIA) support functions.

__Downloads__: 0 | __Repository__: https://github.com/gwblok/OEMWrapPS

## [GPODocumentation](https://www.powershellgallery.com/Packages/GPODocumentation/1.14.8) | 1.14.8

### Published: 12/10/2026 15:24:30 by Jan Tiedemann

Create revision-proof Active Directory GPO documentation (inventory, links and precedence per OU, settings, change log, backup), evaluate security filtering and WMI filters, compare GPOs or the applied GPOs of servers, document a whole forest and rate domain controller and member server hardening against security benchmarks (Microsoft baseline, CIS, DISA STIG, BSI IT-Grundschutz) with score, HTML report and CSV. Supports other forests/domains with a dedicated credential.

__Downloads__: 0 | __Repository__: https://github.com/BetaHydri/GPODocumentation

## [Tecman.Tfs.Tools](https://www.powershellgallery.com/Packages/Tecman.Tfs.Tools/1.2.41.0) | 1.2.41.0

### Published: 12/10/2026 15:09:57 by Clever Dynamics

Functions to support Microsoft Dynamics 365 Business Central / Dynamics NAV development and integration with the Azure DevOps REST API

__Downloads__: 8,290 | __Repository__: 

## [MSIXForcelets](https://www.powershellgallery.com/Packages/MSIXForcelets/1.1.1) | 1.1.1

### Published: 12/10/2026 14:52:50 by Andreas Nick

PowerShell framework for MSIX/AppX packaging and Package Support Framework (PSF) injection: edit captured packages, add/repair PSF fixups, manage shortcuts/services/dependencies, generate assets, sign and publish. Docs: https://msixforcelets.nick-it.de — Source on GitHub: https://github.com/AndreasNick/MSIXForcelets

__Downloads__: 45 | __Repository__: https://msixforcelets.nick-it.de/

## [ImagePlayground](https://www.powershellgallery.com/Packages/ImagePlayground/3.2.8) | 3.2.8

### Published: 12/10/2026 14:49:08 by Przemyslaw Klys

Unified PowerShell commands for image processing, charts, topology diagrams, visual stories, QR codes, and barcodes.

__Downloads__: 706,895 | __Repository__: https://github.com/EvotecIT/ImagePlayground

## [VirusTotalAnalyzer](https://www.powershellgallery.com/Packages/VirusTotalAnalyzer/1.0.1) | 1.0.1

### Published: 12/10/2026 14:47:22 by Przemyslaw Klys

VirusTotal API v3 module for reports, submissions, community data, and publisher Monitor workflows.

__Downloads__: 28,216 | __Repository__: https://github.com/EvotecIT/VirusTotalAnalyzer

## [HomeAssistantX](https://www.powershellgallery.com/Packages/HomeAssistantX/0.1.3) | 0.1.3

### Published: 12/10/2026 14:41:03 by Przemyslaw Klys

Task-oriented PowerShell access to Home Assistant Core and Supervisor through HomeAssistantX.

__Downloads__: 0 | __Repository__: https://github.com/EvotecIT/HomeAssistantX

## [FileInspectorX](https://www.powershellgallery.com/Packages/FileInspectorX/1.1.15) | 1.1.15

### Published: 12/10/2026 14:38:19 by Przemyslaw Klys

Detects file types from content and analyzes files, signatures, permissions, containers and installer metadata. Accepts file paths and pipeline input from Get-ChildItem.

__Downloads__: 56 | __Repository__: https://github.com/EvotecIT/FileInspectorX

## [DesktopManager](https://www.powershellgallery.com/Packages/DesktopManager/5.2.0) | 5.2.0

### Published: 12/10/2026 14:36:42 by Przemyslaw Klys

Desktop Manager automates the Windows desktop: wallpapers and monitors, windows and their layouts, virtual desktops, audio and media, input and workspace recovery.

__Downloads__: 575,403 | __Repository__: https://github.com/EvotecIT/DesktopManager

## [DbaClientX](https://www.powershellgallery.com/Packages/DbaClientX/1.0.26) | 1.0.26

### Published: 12/10/2026 14:33:25 by Przemyslaw Klys

Query, stream and move data in SQL Server, PostgreSQL, MySQL, Oracle and SQLite from Windows PowerShell 5.1 and PowerShell 7: streaming results, fast bulk copy, SSMS-style GO scripts across many servers, metadata and plan-first table copies.

__Downloads__: 988 | __Repository__: https://github.com/EvotecIT/DbaClientX

## [Bylaw](https://www.powershellgallery.com/Packages/Bylaw/1.1.0) | 1.1.0

### Published: 12/10/2026 13:19:57 by Mark Wragg

A Pester-style PowerShell DSL that compiles desired-state policy descriptions to Azure Policy definition JSON (EPAC-compatible).

__Downloads__: 0 | __Repository__: https://github.com/markwragg/PowerShell-Bylaw

## [LibreDevOpsHelpers](https://www.powershellgallery.com/Packages/LibreDevOpsHelpers/3.4.1) | 3.4.1

### Published: 12/10/2026 12:19:58 by Craig Thacker

Enterprise grade PowerShell helpers for Azure, Terraform, Microsoft Graph, and DevOps tooling. All commands use the Ldo prefix.

__Downloads__: 678 | __Repository__: https://github.com/libre-devops/powershell-helpers

## [WindmillClient](https://www.powershellgallery.com/Packages/WindmillClient/1.906.0) | 1.906.0

### Published: 12/10/2026 12:15:47 by Windmill Labs

Client for the Windmill platform.

__Downloads__: 17,324 | __Repository__: https://github.com/windmill-labs/windmill/tree/main/powershell-client

## [VenafiPS](https://www.powershellgallery.com/Packages/VenafiPS/7.3.1) | 7.3.1

### Published: 12/10/2026 11:54:58 by Greg Brownstein

Automate your CyberArk Certificate Manager Self-Hosted/SaaS and Palo Alto Networks NGTS platforms!

__Downloads__: 82,465 | __Repository__: https://github.com/Venafi/venafips

## [SixPivot.Azure](https://www.powershellgallery.com/Packages/SixPivot.Azure/1.0.94) | 1.0.94

### Published: 12/10/2026 11:43:54 by David Gardiner

Azure cmdlets created by SixPivot

__Downloads__: 2,298 | __Repository__: https://github.com/SixPivot/sixpivot-azure-powershell-module

## [Delegate365](https://www.powershellgallery.com/Packages/Delegate365/11.0.0.2) | 11.0.0.2

### Published: 12/10/2026 11:34:19 by atwork

Delegate365 v11 Module for PowerShell Core. For more information contact support@atwork.at

__Downloads__: 2,189 | __Repository__: https://www.delegate365.com/

## [Glaass](https://www.powershellgallery.com/Packages/Glaass/1.0.17984) | 1.0.17984

### Published: 12/10/2026 11:23:22 by Tom Burger

A PowerShell module that helps to interface with Glaass Pro.

__Downloads__: 39 | __Repository__: 

## [SqlChangeAutomation](https://www.powershellgallery.com/Packages/SqlChangeAutomation/5.1.26344.10259) | 5.1.26344.10259

### Published: 12/10/2026 10:25:19 by Red Gate Software Ltd.

Automation tools for production quality database deployment

__Downloads__: 7,793,786 | __Repository__: https://www.red-gate.com/products/sql-change-automation/support/

## [PSSailpoint.IdentityProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityProfiles/2.1.99) | 2.1.99

### Published: 12/10/2026 08:26:19 by OpenAPI Generator Team

PSSailpoint.IdentityProfiles - the PowerShell module for SailPoint Identity Security API - Identity Profiles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IdentityAttributes](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityAttributes/2.1.99) | 2.1.99

### Published: 12/10/2026 08:24:47 by OpenAPI Generator Team

PSSailpoint.IdentityAttributes - the PowerShell module for SailPoint Identity Security API - Identity Attributes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Identities](https://www.powershellgallery.com/Packages/PSSailpoint.Identities/2.1.99) | 2.1.99

### Published: 12/10/2026 08:24:39 by OpenAPI Generator Team

PSSailpoint.Identities - the PowerShell module for SailPoint Identity Security API - Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRecommendations/2.1.99) | 2.1.99

### Published: 12/10/2026 08:24:12 by OpenAPI Generator Team

PSSailpoint.IaiRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiPeerGroupStrategies](https://www.powershellgallery.com/Packages/PSSailpoint.IaiPeerGroupStrategies/2.1.99) | 2.1.99

### Published: 12/10/2026 08:24:07 by OpenAPI Generator Team

PSSailpoint.IaiPeerGroupStrategies - the PowerShell module for SailPoint Identity Security API - IAI Peer Group Strategies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiOutliers](https://www.powershellgallery.com/Packages/PSSailpoint.IaiOutliers/2.1.99) | 2.1.99

### Published: 12/10/2026 08:23:52 by OpenAPI Generator Team

PSSailpoint.IaiOutliers - the PowerShell module for SailPoint Identity Security API - IAI Outliers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiCommonAccess](https://www.powershellgallery.com/Packages/PSSailpoint.IaiCommonAccess/2.1.99) | 2.1.99

### Published: 12/10/2026 08:23:43 by OpenAPI Generator Team

PSSailpoint.IaiCommonAccess - the PowerShell module for SailPoint Identity Security API - IAI Common Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiAccessRequestRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiAccessRequestRecommendations/2.1.99) | 2.1.99

### Published: 12/10/2026 08:23:38 by OpenAPI Generator Team

PSSailpoint.IaiAccessRequestRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Access Request Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.HumanAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountSubtypes/2.1.99) | 2.1.99

### Published: 12/10/2026 08:23:32 by OpenAPI Generator Team

PSSailpoint.HumanAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Human Account Subtypes

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.HumanAccountRequests](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountRequests/2.1.99) | 2.1.99

### Published: 12/10/2026 08:23:29 by OpenAPI Generator Team

PSSailpoint.HumanAccountRequests - the PowerShell module for SailPoint Identity Security API - Human Account Requests

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GovCertification](https://www.powershellgallery.com/Packages/PSSailpoint.GovCertification/2.1.99) | 2.1.99

### Published: 12/10/2026 08:22:53 by OpenAPI Generator Team

PSSailpoint.GovCertification - the PowerShell module for SailPoint Identity Security API - Next Generation Certification Campaigns

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GlobalTenantSecuritySettings](https://www.powershellgallery.com/Packages/PSSailpoint.GlobalTenantSecuritySettings/2.1.99) | 2.1.99

### Published: 12/10/2026 08:22:36 by OpenAPI Generator Team

PSSailpoint.GlobalTenantSecuritySettings - the PowerShell module for SailPoint Identity Security API - Global Tenant Security Settings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.GenericRequestApprovalConfig](https://www.powershellgallery.com/Packages/PSSailpoint.GenericRequestApprovalConfig/2.1.99) | 2.1.99

### Published: 12/10/2026 08:22:16 by OpenAPI Generator Team

PSSailpoint.GenericRequestApprovalConfig - the PowerShell module for SailPoint Identity Security API - Generic Request Approval Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Generic](https://www.powershellgallery.com/Packages/PSSailpoint.Generic/2.1.99) | 2.1.99

### Published: 12/10/2026 08:21:52 by OpenAPI Generator Team

PSSailpoint.Generic - the PowerShell module for SailPoint Identity Security API - Generic

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.EntitlementConnections](https://www.powershellgallery.com/Packages/PSSailpoint.EntitlementConnections/2.1.99) | 2.1.99

### Published: 12/10/2026 08:21:29 by OpenAPI Generator Team

PSSailpoint.EntitlementConnections - the PowerShell module for SailPoint Identity Security API - Entitlement Connections

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Dimensions](https://www.powershellgallery.com/Packages/PSSailpoint.Dimensions/2.1.99) | 2.1.99

### Published: 12/10/2026 08:21:03 by OpenAPI Generator Team

PSSailpoint.Dimensions - the PowerShell module for SailPoint Identity Security API - Dimensions

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Devices](https://www.powershellgallery.com/Packages/PSSailpoint.Devices/2.1.99) | 2.1.99

### Published: 12/10/2026 08:20:48 by OpenAPI Generator Team

PSSailpoint.Devices - the PowerShell module for SailPoint Identity Security API - Devices

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.DeclassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.DeclassifySource/2.1.99) | 2.1.99

### Published: 12/10/2026 08:20:25 by OpenAPI Generator Team

PSSailpoint.DeclassifySource - the PowerShell module for SailPoint Identity Security API - Declassify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataSegmentation](https://www.powershellgallery.com/Packages/PSSailpoint.DataSegmentation/2.1.99) | 2.1.99

### Published: 12/10/2026 08:20:14 by OpenAPI Generator Team

PSSailpoint.DataSegmentation - the PowerShell module for SailPoint Identity Security API - Data Segmentation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataAccessSecurity](https://www.powershellgallery.com/Packages/PSSailpoint.DataAccessSecurity/2.1.99) | 2.1.99

### Published: 12/10/2026 08:20:02 by OpenAPI Generator Team

PSSailpoint.DataAccessSecurity - the PowerShell module for SailPoint Identity Security API - Data Access Security

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomForms](https://www.powershellgallery.com/Packages/PSSailpoint.CustomForms/2.1.99) | 2.1.99

### Published: 12/10/2026 08:19:07 by OpenAPI Generator Team

PSSailpoint.CustomForms - the PowerShell module for SailPoint Identity Security API - Custom Forms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Credentials](https://www.powershellgallery.com/Packages/PSSailpoint.Credentials/2.1.99) | 2.1.99

### Published: 12/10/2026 08:18:53 by OpenAPI Generator Team

PSSailpoint.Credentials - the PowerShell module for SailPoint Identity Security API - Credentials

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Connectors](https://www.powershellgallery.com/Packages/PSSailpoint.Connectors/2.1.99) | 2.1.99

### Published: 12/10/2026 08:18:27 by OpenAPI Generator Team

PSSailpoint.Connectors - the PowerShell module for SailPoint Identity Security API - Connectors

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorRuleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorRuleManagement/2.1.99) | 2.1.99

### Published: 12/10/2026 08:18:16 by OpenAPI Generator Team

PSSailpoint.ConnectorRuleManagement - the PowerShell module for SailPoint Identity Security API - Connector Rule Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorCustomizers](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorCustomizers/2.1.99) | 2.1.99

### Published: 12/10/2026 08:17:50 by OpenAPI Generator Team

PSSailpoint.ConnectorCustomizers - the PowerShell module for SailPoint Identity Security API - Connector Customizers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConfigurationHub](https://www.powershellgallery.com/Packages/PSSailpoint.ConfigurationHub/2.1.99) | 2.1.99

### Published: 12/10/2026 08:17:41 by OpenAPI Generator Team

PSSailpoint.ConfigurationHub - the PowerShell module for SailPoint Identity Security API - Configuration Hub

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ClassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.ClassifySource/2.1.99) | 2.1.99

### Published: 12/10/2026 08:17:23 by OpenAPI Generator Team

PSSailpoint.ClassifySource - the PowerShell module for SailPoint Identity Security API - Classify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Certifications](https://www.powershellgallery.com/Packages/PSSailpoint.Certifications/2.1.99) | 2.1.99

### Published: 12/10/2026 08:17:01 by OpenAPI Generator Team

PSSailpoint.Certifications - the PowerShell module for SailPoint Identity Security API - Certifications

__Downloads__: 9 | __Repository__: 

## [TOPdesk](https://www.powershellgallery.com/Packages/TOPdesk/0.2.2) | 0.2.2

### Published: 12/10/2026 08:16:56 by Andrew Pla

Module to interact with the TOPdesk API. Interact with changes, incidents, assets, supporting files, notifications and more.

__Downloads__: 0 | __Repository__: https://kraleemil.github.io/TOPdesk

## [PSSailpoint.CertificationSummaries](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationSummaries/2.1.99) | 2.1.99

### Published: 12/10/2026 08:16:38 by OpenAPI Generator Team

PSSailpoint.CertificationSummaries - the PowerShell module for SailPoint Identity Security API - Certification Summaries

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationCampaigns](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationCampaigns/2.1.99) | 2.1.99

### Published: 12/10/2026 08:16:25 by OpenAPI Generator Team

PSSailpoint.CertificationCampaigns - the PowerShell module for SailPoint Identity Security API - Certification Campaigns

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Capabilities](https://www.powershellgallery.com/Packages/PSSailpoint.Capabilities/2.1.99) | 2.1.99

### Published: 12/10/2026 08:15:46 by OpenAPI Generator Team

PSSailpoint.Capabilities - the PowerShell module for SailPoint Identity Security API - Capabilities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.BusinessApplications](https://www.powershellgallery.com/Packages/PSSailpoint.BusinessApplications/2.1.99) | 2.1.99

### Published: 12/10/2026 08:15:33 by OpenAPI Generator Team

PSSailpoint.BusinessApplications - the PowerShell module for SailPoint Identity Security API - Business Applications

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Branding](https://www.powershellgallery.com/Packages/PSSailpoint.Branding/2.1.99) | 2.1.99

### Published: 12/10/2026 08:15:17 by OpenAPI Generator Team

PSSailpoint.Branding - the PowerShell module for SailPoint Identity Security API - Branding

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Apps](https://www.powershellgallery.com/Packages/PSSailpoint.Apps/2.1.99) | 2.1.99

### Published: 12/10/2026 08:14:27 by OpenAPI Generator Team

PSSailpoint.Apps - the PowerShell module for SailPoint Identity Security API - Apps

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Approvals](https://www.powershellgallery.com/Packages/PSSailpoint.Approvals/2.1.99) | 2.1.99

### Published: 12/10/2026 08:14:03 by OpenAPI Generator Team

PSSailpoint.Approvals - the PowerShell module for SailPoint Identity Security API - Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApplicationDiscovery](https://www.powershellgallery.com/Packages/PSSailpoint.ApplicationDiscovery/2.1.99) | 2.1.99

### Published: 12/10/2026 08:13:41 by OpenAPI Generator Team

PSSailpoint.ApplicationDiscovery - the PowerShell module for SailPoint Identity Security API - Application Discovery

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApiUsage](https://www.powershellgallery.com/Packages/PSSailpoint.ApiUsage/2.1.99) | 2.1.99

### Published: 12/10/2026 08:13:23 by OpenAPI Generator Team

PSSailpoint.ApiUsage - the PowerShell module for SailPoint Identity Security API - Api Usage

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Accounts](https://www.powershellgallery.com/Packages/PSSailpoint.Accounts/2.1.99) | 2.1.99

### Published: 12/10/2026 08:12:56 by OpenAPI Generator Team

PSSailpoint.Accounts - the PowerShell module for SailPoint Identity Security API - Accounts

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountUsages](https://www.powershellgallery.com/Packages/PSSailpoint.AccountUsages/2.1.99) | 2.1.99

### Published: 12/10/2026 08:12:27 by OpenAPI Generator Team

PSSailpoint.AccountUsages - the PowerShell module for SailPoint Identity Security API - Account Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountRequestConfig](https://www.powershellgallery.com/Packages/PSSailpoint.AccountRequestConfig/2.1.99) | 2.1.99

### Published: 12/10/2026 08:12:17 by OpenAPI Generator Team

PSSailpoint.AccountRequestConfig - the PowerShell module for SailPoint Identity Security API - Account Request Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.AccountDeletionRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccountDeletionRequests/2.1.99) | 2.1.99

### Published: 12/10/2026 08:12:02 by OpenAPI Generator Team

PSSailpoint.AccountDeletionRequests - the PowerShell module for SailPoint Identity Security API - Account Deletion Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountAggregations](https://www.powershellgallery.com/Packages/PSSailpoint.AccountAggregations/2.1.99) | 2.1.99

### Published: 12/10/2026 08:11:51 by OpenAPI Generator Team

PSSailpoint.AccountAggregations - the PowerShell module for SailPoint Identity Security API - Account Aggregations

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountActivities](https://www.powershellgallery.com/Packages/PSSailpoint.AccountActivities/2.1.99) | 2.1.99

### Published: 12/10/2026 08:11:39 by OpenAPI Generator Team

PSSailpoint.AccountActivities - the PowerShell module for SailPoint Identity Security API - Account Activities

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequests/2.1.99) | 2.1.99

### Published: 12/10/2026 08:11:22 by OpenAPI Generator Team

PSSailpoint.AccessRequests - the PowerShell module for SailPoint Identity Security API - Access Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestIdentityMetrics](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestIdentityMetrics/2.1.99) | 2.1.99

### Published: 12/10/2026 08:11:06 by OpenAPI Generator Team

PSSailpoint.AccessRequestIdentityMetrics - the PowerShell module for SailPoint Identity Security API - Access Request Identity Metrics

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestApprovals](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestApprovals/2.1.99) | 2.1.99

### Published: 12/10/2026 08:11:00 by OpenAPI Generator Team

PSSailpoint.AccessRequestApprovals - the PowerShell module for SailPoint Identity Security API - Access Request Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.AccessProfiles/2.1.99) | 2.1.99

### Published: 12/10/2026 08:10:53 by OpenAPI Generator Team

PSSailpoint.AccessProfiles - the PowerShell module for SailPoint Identity Security API - Access Profiles

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessModelMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.AccessModelMetadata/2.1.99) | 2.1.99

### Published: 12/10/2026 08:10:47 by OpenAPI Generator Team

PSSailpoint.AccessModelMetadata - the PowerShell module for SailPoint Identity Security API - Access Model Metadata

__Downloads__: 8 | __Repository__: 

## [AgentBrief](https://www.powershellgallery.com/Packages/AgentBrief/0.1.0) | 0.1.0

### Published: 12/10/2026 07:51:36 by Ninja Builder Team

Write and check short briefs for AI coding agents (Claude Code, Codex, Copilot): Test-AgentBrief checks a brief names a Goal and a Done when line; New-AgentBrief writes one. Made by the Ninja Builder Team (https://ninjabuilder.app).

__Downloads__: 0 | __Repository__: https://ninjabuilder.app/

## [ModuleForge](https://www.powershellgallery.com/Packages/ModuleForge/1.5.1) | 1.5.1

### Published: 12/10/2026 06:54:17 by Adrian.Andersson

Takes the grunt work out of PowerShell module development. Scaffolds project structure, Pester test stubs, and GitHub Actions or Azure DevOps CI/CD pipelines with semantic versioning, automated changelogs, and PSGallery publishing -> up and running in minutes.

__Downloads__: 464 | __Repository__: https://github.com/adrian-andersson/ModuleForge

## [Infrastructure.Network.Windows](https://www.powershellgallery.com/Packages/Infrastructure.Network.Windows/1.7.0) | 1.7.0

### Published: 12/10/2026 05:12:38 by Klark Morrigan

Windows host network utilities for infrastructure repos (ICS, netsh portproxy, firewall, network profile, DNS).

__Downloads__: 70 | __Repository__: https://github.com/Klark-Morrigan/Infrastructure-Network-Windows

## [WindowsSetupDoctor](https://www.powershellgallery.com/Packages/WindowsSetupDoctor/1.0.0) | 1.0.0

### Published: 12/10/2026 04:41:41 by UniqueOSS

Run the local read-only Windows Setup Doctor scanner and emit its structured report.

__Downloads__: 0 | __Repository__: https://github.com/Unique50101/windowssetupdoctor

## [IntuneHydrationKit](https://www.powershellgallery.com/Packages/IntuneHydrationKit/1.5.3) | 1.5.3

### Published: 12/10/2026 04:17:33 by Jorgeasaurus

Hydrates Microsoft Intune tenants with best-practice baseline configurations including policies, compliance packs, enrollment profiles, dynamic groups, security baselines, and conditional access starter packs.

__Downloads__: 894 | __Repository__: https://intunehydrationkit.com/

## [PiHoleShell](https://www.powershellgallery.com/Packages/PiHoleShell/1.3.0) | 1.3.0

### Published: 12/10/2026 03:37:55 by Mike Madeja

A module to interact with the v6 version of PiHole API

__Downloads__: 99 | __Repository__: https://github.com/mikemadeja/PiHoleShell

## [Sentry](https://www.powershellgallery.com/Packages/Sentry/0.6.0) | 0.6.0

### Published: 12/10/2026 00:19:00 by Sentry

An error reporting module that sends reports to Sentry.io

__Downloads__: 320,163 | __Repository__: https://github.com/getsentry/sentry-powershell

## [NovaModuleTools](https://www.powershellgallery.com/Packages/NovaModuleTools/3.6.0) | 3.6.0

### Published: 12/09/2026 23:30:03 by Stiwi Gabriel Courage

NovaModuleTools is an enterprise-focused build tool for PowerShell module development, with a strong emphasis on structure, maintainability, and build for automated CI/CD pipelines.

__Downloads__: 11,906 | __Repository__: https://www.novamoduletools.com/

## [CrossroadsIntegration](https://www.powershellgallery.com/Packages/CrossroadsIntegration/1.0.30) | 1.0.30

### Published: 12/09/2026 23:12:42 by Roy Ashbrook

Source adapters and durable request delivery for Crossroads.

__Downloads__: 0 | __Repository__: https://github.com/royashbrook/crossroads-integration

## [Eigenverft.Manifested.Package](https://www.powershellgallery.com/Packages/Eigenverft.Manifested.Package/1.20267.4203) | 1.20267.4203

### Published: 12/09/2026 22:20:14 by Eigenverft

Windows-focused PowerShell package-assignment engine for signed catalogs, verified multi-file artifacts, shared depots, and offline developer-machine bootstrap.

__Downloads__: 318 | __Repository__: https://github.com/eigenverft/Eigenverft.Manifested.Package

## [EasyPIM](https://www.powershellgallery.com/Packages/EasyPIM/2.3.5) | 2.3.5

### Published: 12/09/2026 22:16:40 by Loïc MICHEL

EasyPIM simplifies Microsoft PIM management by abstracting complex Graph and ARM APIs into intuitive PowerShell cmdlets. Overcome portal limitations with bulk operations, export/import policies across tenants, manage Azure RBAC and Entra roles using friendly role names instead of GUIDs, track changes with interactive HTML reports, and automate what the portal cannot. One unified module for Azure Resources, Entra Roles, and PIM Groups—built for ease and automation at scale.

__Downloads__: 90,238 | __Repository__: https://kayasax.github.io/EasyPIM/

## [Devolutions.PowerShellUniversal](https://www.powershellgallery.com/Packages/Devolutions.PowerShellUniversal/2027.1.1) | 2027.1.1

### Published: 12/09/2026 22:01:49 by Devolutions Inc

Module for PowerShell Universal.

__Downloads__: 597 | __Repository__: https://ironmansoftware.com/powershell-universal

## [PSModuleUpdate](https://www.powershellgallery.com/Packages/PSModuleUpdate/1.0.0) | 1.0.0

### Published: 12/09/2026 21:56:21 by Stiwi Gabriel Courage

Generic self-update functionality for PowerShell modules.

__Downloads__: 0 | __Repository__: https://github.com/stiwicourage/PSModuleUpdate

## [EasyPIM.Orchestrator](https://www.powershellgallery.com/Packages/EasyPIM.Orchestrator/1.6.1) | 1.6.1

### Published: 12/09/2026 21:34:45 by Loïc MICHEL

PIM-as-Code orchestration for EasyPIM. Deploy role policies and assignments from JSON configuration files with WhatIf validation, delta mode for incremental changes, and drift detection. Automate PIM governance across Azure Resources, Entra Roles, and PIM Groups with reusable templates, CI/CD integration, and comprehensive audit trails. Turn configuration files into enforceable PIM state.

__Downloads__: 2,534 | __Repository__: https://kayasax.github.io/EasyPIM/template-guide.html

## [Citrix.Daas](https://www.powershellgallery.com/Packages/Citrix.Daas/1.0.0.0) | 1.0.0.0

### Published: 12/09/2026 20:19:30 by Oort Cloud Systems

Cmdlets for the Citrix DaaS REST APIs: machine catalogs, delivery groups, machines, sessions, applications, hypervisors, provisioning, policies, tags, zones, jobs and backup and restore (555 cmdlets). Signs in through the Citrix.Cloud.Authentication session. Not affiliated with or endorsed by Cloud Software Group or Citrix.

__Downloads__: 0 | __Repository__: https://github.com/bb8-a/Citrix.Daas

## [Citrix.Cvad](https://www.powershellgallery.com/Packages/Citrix.Cvad/1.0.0.0) | 1.0.0.0

### Published: 12/09/2026 20:19:22 by Oort Cloud Systems

Cmdlets for the Citrix Virtual Apps and Desktops REST APIs on an on-premises Delivery Controller: machine catalogs, delivery groups, machines, sessions, applications, hypervisors, provisioning, policies, tags, zones, jobs, administrators and backup and restore (520 cmdlets). Connect-Cvad signs in with a domain credential or Windows integrated authentication. Not affiliated with or endorsed by Cloud Software Group or Citrix.

__Downloads__: 0 | __Repository__: https://github.com/bb8-a/Citrix.Cvad

## [Citrix.Cloud](https://www.powershellgallery.com/Packages/Citrix.Cloud/1.0.0.0) | 1.0.0.0

### Published: 12/09/2026 20:19:16 by Oort Cloud Systems

Cmdlets for the Citrix Cloud REST APIs: administrators, Connectors, resource locations, notifications, service states, system log, webhook subscriptions, licensing and the public connectivity allowlist. Signs in through the Citrix.Cloud.Authentication session. Not affiliated with or endorsed by Cloud Software Group or Citrix.

__Downloads__: 0 | __Repository__: https://github.com/bb8-a/Citrix.Cloud

## [Citrix.Cloud.Status](https://www.powershellgallery.com/Packages/Citrix.Cloud.Status/1.0.0.1) | 1.0.0.1

### Published: 12/09/2026 20:02:14 by Oort Cloud Systems

Reads the public Citrix Cloud service health dashboard (status.cloud.com): current status, incident history and the scheduled maintenance calendar. No authentication is required.

__Downloads__: 0 | __Repository__: https://github.com/bb8-a/Citrix.Cloud.Status

## [Citrix.Cloud.Authentication](https://www.powershellgallery.com/Packages/Citrix.Cloud.Authentication/1.0.0.1) | 1.0.0.1

### Published: 12/09/2026 20:02:00 by Oort Cloud Systems

Authenticates to the Citrix Cloud REST APIs with a service principal (OAuth 2.0 client credentials) and shares the resulting session with other Citrix.Cloud component modules.

__Downloads__: 0 | __Repository__: https://github.com/bb8-a/Citrix.Cloud.Authentication

## [Fluence.Wpf.PowerShell](https://www.powershellgallery.com/Packages/Fluence.Wpf.PowerShell/0.9.9) | 0.9.9

### Published: 12/09/2026 19:35:07 by Dan Cunningham

Declarative Fluent (Windows 11) dialogs, prompts, progress and windows for PowerShell 5.1 and 7, built on Fluence.Wpf.

__Downloads__: 0 | __Repository__: https://github.com/sintaxasn/Fluence.Wpf

## [Devolutions.PowerShell](https://www.powershellgallery.com/Packages/Devolutions.PowerShell/2027.1.0) | 2027.1.0

### Published: 12/09/2026 18:45:01 by Devolutions

The Devolutions.PowerShell module is a set of cmdlets that allow administrators to manage Remote Desktop Manager, Devolutions Server and Devolutions Cloud using PowerShell. This module provides a simple and consistent interface for interacting with these products, making it easy to automate various tasks, such as creating and managing connections, sessions, and credentials, configuring security settings, and generating reports. The module can be easily integrated with other PowerShell modules, allowing administrators to automate tasks across multiple products and platforms, streamline their workflows and increase efficiency.

__Downloads__: 557,362 | __Repository__: https://devolutions.net/

## [Liquit.Server.PowerShell](https://www.powershellgallery.com/Packages/Liquit.Server.PowerShell/4.5.4448.8227) | 4.5.4448.8227

### Published: 12/09/2026 18:39:20 by Liquit Software B.V.

Liquit Workspace PowerShell Module

__Downloads__: 27,641 | __Repository__: 

## [DevolutionsGateway](https://www.powershellgallery.com/Packages/DevolutionsGateway/2027.1.0) | 2027.1.0

### Published: 12/09/2026 18:33:04 by Devolutions

Devolutions Gateway PowerShell Module

__Downloads__: 19,534 | __Repository__: https://github.com/Devolutions/devolutions-gateway/tree/master/powershell/

## [BridgeWatcher](https://www.powershellgallery.com/Packages/BridgeWatcher/1.0.104) | 1.0.104

### Published: 12/09/2026 18:19:39 by Γιάννης Καπλατζής

Παρακολούθηση κατάστασης γεφυρών Ισθμίας & Ποσειδωνίας, με υποστήριξη OCR και ειδοποιήσεις Pushover.

__Downloads__: 528 | __Repository__: https://github.com/mrjcap/BridgeWatcher

## [XtbSandbox](https://www.powershellgallery.com/Packages/XtbSandbox/0.2.0) | 0.2.0

### Published: 12/09/2026 18:14:37 by Comentality

For XrmToolBox tool developers: try each build of your tool without touching the XrmToolBox you work in, and ship release notes the Tool Library shows the way you wrote them. Start-XtbSandbox builds the tool and opens it in a private XrmToolBox instance with its own tools folder, settings and connections; deleting that folder undoes everything. ConvertTo-XtbReleaseNotes generates the nuspec release notes from CHANGELOG.md, and Test-XtbReleaseNotes fails your publish script when the two drift apart.

__Downloads__: 0 | __Repository__: https://github.com/comentality/xrmtoolbox-sandbox

## [InvokeZEP](https://www.powershellgallery.com/Packages/InvokeZEP/0.8.0) | 0.8.0

### Published: 12/09/2026 17:21:18 by Klaus Kupferschmid

PowerShell module for reading ZEP offers, offer items, offer categories, offer documents, projects, employees and customer contacts via REST API (offer documents via SOAP).

__Downloads__: 0 | __Repository__: https://github.com/Kupferschmid/PowerShell-Modules

## [IsamsBatchApi](https://www.powershellgallery.com/Packages/IsamsBatchApi/0.0.5) | 0.0.5

### Published: 12/09/2026 16:28:42 by Craig Chamberlain

This is a free community authored tool to provide access to the Core/Free section of the iSAMS BatchAPI.
It will be of most use to System Administratiors of Schools for reconciling AD with Staff and Pupil data held in iSAMS.

__Downloads__: 121 | __Repository__: https://github.com/CraigChamberlain/IsamsBatchApiClient.NET.Core

## [DOrcDeployModule](https://www.powershellgallery.com/Packages/DOrcDeployModule/26.12.9.1) | 26.12.9.1

### Published: 12/09/2026 14:57:27 by Trading DevOps

Functions used by DOrc deployment scripts

__Downloads__: 993 | __Repository__: 

## [VirtualMetric](https://www.powershellgallery.com/Packages/VirtualMetric/2.9.0) | 2.9.0

### Published: 12/09/2026 12:39:30 by VirtualMetric B.V.

Manage VirtualMetric DataStream from PowerShell: sign in from the browser, with a device code or an API token; read and change directors, devices, targets, pipelines, routes, the Library, Content Hub and the rest of the fleet through the deployment engine, with -WhatIf showing what it would change; run Bicep deployments; and read the audit log.

__Downloads__: 0 | __Repository__: https://www.virtualmetric.com/

## [IntuneOperator](https://www.powershellgallery.com/Packages/IntuneOperator/0.0.7) | 0.0.7

### Published: 12/09/2026 11:30:57 by Frederik Hjorslev Nylander

A PowerShell module for managing and enhancing Microsoft Intune.

__Downloads__: 62 | __Repository__: https://github.com/hjorslev/IntuneOperator

## [PureStorage.AzureNative.Tools](https://www.powershellgallery.com/Packages/PureStorage.AzureNative.Tools/1.0.218) | 1.0.218

### Published: 12/09/2026 11:13:59 by Pure Storage

Pure Storage RunCommand Tools

__Downloads__: 432 | __Repository__: https://support.purestorage.com/Pure_Cloud_Block_Store/Azure_VMware_Solution_and_Cloud_Block_Store_Implementation_Guide

## [KeyNub.LicenseDongle](https://www.powershellgallery.com/Packages/KeyNub.LicenseDongle/1.2.0) | 1.2.0

### Published: 12/09/2026 10:50:38 by KeyNub

Client for the KeyNub USB license dongle: proves that a dongle is genuine, reads and writes the license records it holds, reads and increments its monotonic counters, and encrypts data that only a dongle can decrypt. Includes the native library for Windows, Linux and macOS; no driver to install.

__Downloads__: 0 | __Repository__: https://www.keynub.com/developers/powershell/

## [Belin.Sql](https://www.powershellgallery.com/Packages/Belin.Sql/2027.1.0) | 2027.1.0

### Published: 12/09/2026 10:05:52 by Cédric Belin <cedx@outlook.com>

A simple micro-ORM, based on ADO.NET and data annotations.

__Downloads__: 266 | __Repository__: https://github.com/CedX/Sql.ps1

## [NTware.Ufo.PowerShell.ObjectManagement](https://www.powershellgallery.com/Packages/NTware.Ufo.PowerShell.ObjectManagement/2026.4.0.0) | 2026.4.0.0

### Published: 12/09/2026 09:59:34 by NT-ware Systemprogrammierungs-GmbH

PowerShell cmdlets which allow to manage uniFLOW Online

__Downloads__: 93,165 | __Repository__: 

## [Belin.FSharp](https://www.powershellgallery.com/Packages/Belin.FSharp/11.0.102) | 11.0.102

### Published: 12/09/2026 09:53:22 by Cédric Belin <cedx@outlook.com>

FSharp.Core redistributables from F#, for PowerShell modules.

__Downloads__: 0 | __Repository__: https://github.com/CedX/FSharp.ps1

## [Corsinvest.ProxmoxVE.Api](https://www.powershellgallery.com/Packages/Corsinvest.ProxmoxVE.Api/9.3.0) | 9.3.0

### Published: 12/09/2026 09:53:04 by Daniele Corsini

PowerShell for Proxmox VE

__Downloads__: 548,380 | __Repository__: https://github.com/Corsinvest/cv4pve-api-powershell

## [PowerCraft.Sites](https://www.powershellgallery.com/Packages/PowerCraft.Sites/0.4.0) | 0.4.0

### Published: 12/09/2026 09:06:27 by The Code Kitchen

Markdown to static-website tool: a thin PowerShell shell over the PowerCraft.Sites.Core kernel. Builds a markdown content tree into a themed, file://-portable static site with deterministic output and machine-readable build reports.

__Downloads__: 0 | __Repository__: https://github.com/The-Code-Kitchen/PowerCraft.Sites

## [PowerDataOps](https://www.powershellgallery.com/Packages/PowerDataOps/2.0.0.85) | 2.0.0.85

### Published: 12/09/2026 09:02:06 by Aymeric Mouillé

PowerShell module for Microsoft Dataverse (ex Common Data Service) and Power Platform automation (Data Management, administration and DevOps activities)

__Downloads__: 173,273 | __Repository__: https://github.com/AymericM78/PowerDataOps

## [PSSailpoint](https://www.powershellgallery.com/Packages/PSSailpoint/2.1.98) | 2.1.98

### Published: 12/09/2026 08:27:58 by Sailpoint Developer Relations

PSSailpoint - the PowerShell module for IdentityNow

__Downloads__: 28,212 | __Repository__: 

## [PSSailpoint.NERMV2025](https://www.powershellgallery.com/Packages/PSSailpoint.NERMV2025/2.1.98) | 2.1.98

### Published: 12/09/2026 08:26:34 by OpenAPI Generator Team

PSSailpoint.NERMV2025 - the PowerShell module for NERM API v2025

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.NERM](https://www.powershellgallery.com/Packages/PSSailpoint.NERM/2.1.98) | 2.1.98

### Published: 12/09/2026 08:26:29 by OpenAPI Generator Team

PSSailpoint.NERM - the PowerShell module for NERM API

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.Workflows](https://www.powershellgallery.com/Packages/PSSailpoint.Workflows/2.1.98) | 2.1.98

### Published: 12/09/2026 08:26:24 by OpenAPI Generator Team

PSSailpoint.Workflows - the PowerShell module for SailPoint Identity Security API - Workflows

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.WorkReassignment](https://www.powershellgallery.com/Packages/PSSailpoint.WorkReassignment/2.1.98) | 2.1.98

### Published: 12/09/2026 08:26:21 by OpenAPI Generator Team

PSSailpoint.WorkReassignment - the PowerShell module for SailPoint Identity Security API - Work Reassignment

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.WorkItems](https://www.powershellgallery.com/Packages/PSSailpoint.WorkItems/2.1.98) | 2.1.98

### Published: 12/09/2026 08:26:15 by OpenAPI Generator Team

PSSailpoint.WorkItems - the PowerShell module for SailPoint Identity Security API - Work Items

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.UiMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.UiMetadata/2.1.98) | 2.1.98

### Published: 12/09/2026 08:26:07 by OpenAPI Generator Team

PSSailpoint.UiMetadata - the PowerShell module for SailPoint Identity Security API - UI Metadata

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Triggers](https://www.powershellgallery.com/Packages/PSSailpoint.Triggers/2.1.98) | 2.1.98

### Published: 12/09/2026 08:26:03 by OpenAPI Generator Team

PSSailpoint.Triggers - the PowerShell module for SailPoint Identity Security API - Triggers

__Downloads__: 9 | __Repository__: 

## [CoinLore.CryptoApi](https://www.powershellgallery.com/Packages/CoinLore.CryptoApi/1.0.0) | 1.0.0

### Published: 12/09/2026 08:25:58 by CoinLore

Free cryptocurrency API for PowerShell: live prices, history, technicals and forecasts for 15,000+ coins from the CoinLore API v2. No API key or registration required.

__Downloads__: 0 | __Repository__: https://github.com/coinlore/coinlore-crypto-api-powershell

## [PSSailpoint.Transforms](https://www.powershellgallery.com/Packages/PSSailpoint.Transforms/2.1.98) | 2.1.98

### Published: 12/09/2026 08:25:58 by OpenAPI Generator Team

PSSailpoint.Transforms - the PowerShell module for SailPoint Identity Security API - Transforms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TenantContext](https://www.powershellgallery.com/Packages/PSSailpoint.TenantContext/2.1.98) | 2.1.98

### Published: 12/09/2026 08:25:50 by OpenAPI Generator Team

PSSailpoint.TenantContext - the PowerShell module for SailPoint Identity Security API - Tenant Context

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Tenant](https://www.powershellgallery.com/Packages/PSSailpoint.Tenant/2.1.98) | 2.1.98

### Published: 12/09/2026 08:25:38 by OpenAPI Generator Team

PSSailpoint.Tenant - the PowerShell module for SailPoint Identity Security API - Tenant

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TaskManagement](https://www.powershellgallery.com/Packages/PSSailpoint.TaskManagement/2.1.98) | 2.1.98

### Published: 12/09/2026 08:25:34 by OpenAPI Generator Team

PSSailpoint.TaskManagement - the PowerShell module for SailPoint Identity Security API - Task Management

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Tags](https://www.powershellgallery.com/Packages/PSSailpoint.Tags/2.1.98) | 2.1.98

### Published: 12/09/2026 08:25:29 by OpenAPI Generator Team

PSSailpoint.Tags - the PowerShell module for SailPoint Identity Security API - Tags

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.TaggedObjects](https://www.powershellgallery.com/Packages/PSSailpoint.TaggedObjects/2.1.98) | 2.1.98

### Published: 12/09/2026 08:25:17 by OpenAPI Generator Team

PSSailpoint.TaggedObjects - the PowerShell module for SailPoint Identity Security API - Tagged Objects

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SuggestedEntitlementDescription](https://www.powershellgallery.com/Packages/PSSailpoint.SuggestedEntitlementDescription/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:59 by OpenAPI Generator Team

PSSailpoint.SuggestedEntitlementDescription - the PowerShell module for SailPoint Identity Security API - Suggested Entitlement Description

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SpConfig](https://www.powershellgallery.com/Packages/PSSailpoint.SpConfig/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:40 by OpenAPI Generator Team

PSSailpoint.SpConfig - the PowerShell module for SailPoint Identity Security API - SP-Config

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Sources](https://www.powershellgallery.com/Packages/PSSailpoint.Sources/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:35 by OpenAPI Generator Team

PSSailpoint.Sources - the PowerShell module for SailPoint Identity Security API - Sources

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SourceUsages](https://www.powershellgallery.com/Packages/PSSailpoint.SourceUsages/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:31 by OpenAPI Generator Team

PSSailpoint.SourceUsages - the PowerShell module for SailPoint Identity Security API - Source Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SodViolations](https://www.powershellgallery.com/Packages/PSSailpoint.SodViolations/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:27 by OpenAPI Generator Team

PSSailpoint.SodViolations - the PowerShell module for SailPoint Identity Security API - SOD Violations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.SodPolicies/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:22 by OpenAPI Generator Team

PSSailpoint.SodPolicies - the PowerShell module for SailPoint Identity Security API - SOD Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodControls](https://www.powershellgallery.com/Packages/PSSailpoint.SodControls/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:19 by OpenAPI Generator Team

PSSailpoint.SodControls - the PowerShell module for SailPoint Identity Security API - SOD Controls

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.SimIntegrations](https://www.powershellgallery.com/Packages/PSSailpoint.SimIntegrations/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:15 by OpenAPI Generator Team

PSSailpoint.SimIntegrations - the PowerShell module for SailPoint Identity Security API - SIM Integrations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SharedSignalsFrameworkSsf](https://www.powershellgallery.com/Packages/PSSailpoint.SharedSignalsFrameworkSsf/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:11 by OpenAPI Generator Team

PSSailpoint.SharedSignalsFrameworkSsf - the PowerShell module for SailPoint Identity Security API - Shared Signals Framework (SSF)

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ServiceDeskIntegration](https://www.powershellgallery.com/Packages/PSSailpoint.ServiceDeskIntegration/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:07 by OpenAPI Generator Team

PSSailpoint.ServiceDeskIntegration - the PowerShell module for SailPoint Identity Security API - Service Desk Integration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Segments](https://www.powershellgallery.com/Packages/PSSailpoint.Segments/2.1.98) | 2.1.98

### Published: 12/09/2026 08:24:03 by OpenAPI Generator Team

PSSailpoint.Segments - the PowerShell module for SailPoint Identity Security API - Segments

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Search](https://www.powershellgallery.com/Packages/PSSailpoint.Search/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:53 by OpenAPI Generator Team

PSSailpoint.Search - the PowerShell module for SailPoint Identity Security API - Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ScheduledSearch](https://www.powershellgallery.com/Packages/PSSailpoint.ScheduledSearch/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:44 by OpenAPI Generator Team

PSSailpoint.ScheduledSearch - the PowerShell module for SailPoint Identity Security API - Scheduled Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SavedSearch](https://www.powershellgallery.com/Packages/PSSailpoint.SavedSearch/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:40 by OpenAPI Generator Team

PSSailpoint.SavedSearch - the PowerShell module for SailPoint Identity Security API - Saved Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Roles](https://www.powershellgallery.com/Packages/PSSailpoint.Roles/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:34 by OpenAPI Generator Team

PSSailpoint.Roles - the PowerShell module for SailPoint Identity Security API - Roles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RolePropagation](https://www.powershellgallery.com/Packages/PSSailpoint.RolePropagation/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:22 by OpenAPI Generator Team

PSSailpoint.RolePropagation - the PowerShell module for SailPoint Identity Security API - Role Propagation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RoleInsights](https://www.powershellgallery.com/Packages/PSSailpoint.RoleInsights/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:18 by OpenAPI Generator Team

PSSailpoint.RoleInsights - the PowerShell module for SailPoint Identity Security API - Role Insights

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RequestableObjects](https://www.powershellgallery.com/Packages/PSSailpoint.RequestableObjects/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:14 by OpenAPI Generator Team

PSSailpoint.RequestableObjects - the PowerShell module for SailPoint Identity Security API - Requestable Objects

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReportsDataExtraction](https://www.powershellgallery.com/Packages/PSSailpoint.ReportsDataExtraction/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:11 by OpenAPI Generator Team

PSSailpoint.ReportsDataExtraction - the PowerShell module for SailPoint Identity Security API - Reports Data Extraction

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReminderEscalations](https://www.powershellgallery.com/Packages/PSSailpoint.ReminderEscalations/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:07 by OpenAPI Generator Team

PSSailpoint.ReminderEscalations - the PowerShell module for SailPoint Identity Security API - Reminder Escalations

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicMachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicMachineIdentities/2.1.98) | 2.1.98

### Published: 12/09/2026 08:23:03 by OpenAPI Generator Team

PSSailpoint.PublicMachineIdentities - the PowerShell module for SailPoint Identity Security API - Public Machine Identities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicIdentitiesConfig](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentitiesConfig/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:58 by OpenAPI Generator Team

PSSailpoint.PublicIdentitiesConfig - the PowerShell module for SailPoint Identity Security API - Public Identities Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PublicIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentities/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:54 by OpenAPI Generator Team

PSSailpoint.PublicIdentities - the PowerShell module for SailPoint Identity Security API - Public Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PrivilegeCriteriaConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.PrivilegeCriteriaConfiguration/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:50 by OpenAPI Generator Team

PSSailpoint.PrivilegeCriteriaConfiguration - the PowerShell module for SailPoint Identity Security API - Privilege Criteria Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PrivilegeCriteria](https://www.powershellgallery.com/Packages/PSSailpoint.PrivilegeCriteria/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:43 by OpenAPI Generator Team

PSSailpoint.PrivilegeCriteria - the PowerShell module for SailPoint Identity Security API - Privilege Criteria

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PersonalAccessTokens](https://www.powershellgallery.com/Packages/PSSailpoint.PersonalAccessTokens/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:40 by OpenAPI Generator Team

PSSailpoint.PersonalAccessTokens - the PowerShell module for SailPoint Identity Security API - Personal Access Tokens

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordSyncGroups](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordSyncGroups/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:35 by OpenAPI Generator Team

PSSailpoint.PasswordSyncGroups - the PowerShell module for SailPoint Identity Security API - Password Sync Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordPolicies/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:30 by OpenAPI Generator Team

PSSailpoint.PasswordPolicies - the PowerShell module for SailPoint Identity Security API - Password Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordManagement](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordManagement/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:24 by OpenAPI Generator Team

PSSailpoint.PasswordManagement - the PowerShell module for SailPoint Identity Security API - Password Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordDictionary](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordDictionary/2.1.98) | 2.1.98

### Published: 12/09/2026 08:22:11 by OpenAPI Generator Team

PSSailpoint.PasswordDictionary - the PowerShell module for SailPoint Identity Security API - Password Dictionary

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordConfiguration/2.1.98) | 2.1.98

### Published: 12/09/2026 08:21:58 by OpenAPI Generator Team

PSSailpoint.PasswordConfiguration - the PowerShell module for SailPoint Identity Security API - Password Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ParameterStorage](https://www.powershellgallery.com/Packages/PSSailpoint.ParameterStorage/2.1.98) | 2.1.98

### Published: 12/09/2026 08:21:36 by OpenAPI Generator Team

PSSailpoint.ParameterStorage - the PowerShell module for SailPoint Identity Security API - Parameter Storage

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.OrgConfig](https://www.powershellgallery.com/Packages/PSSailpoint.OrgConfig/2.1.98) | 2.1.98

### Published: 12/09/2026 08:21:07 by OpenAPI Generator Team

PSSailpoint.OrgConfig - the PowerShell module for SailPoint Identity Security API - Org Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.OauthClients](https://www.powershellgallery.com/Packages/PSSailpoint.OauthClients/2.1.98) | 2.1.98

### Published: 12/09/2026 08:20:38 by OpenAPI Generator Team

PSSailpoint.OauthClients - the PowerShell module for SailPoint Identity Security API - OAuth Clients

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Notifications](https://www.powershellgallery.com/Packages/PSSailpoint.Notifications/2.1.98) | 2.1.98

### Published: 12/09/2026 08:20:10 by OpenAPI Generator Team

PSSailpoint.Notifications - the PowerShell module for SailPoint Identity Security API - Notifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.NonEmployeeLifecycleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.NonEmployeeLifecycleManagement/2.1.98) | 2.1.98

### Published: 12/09/2026 08:19:49 by OpenAPI Generator Team

PSSailpoint.NonEmployeeLifecycleManagement - the PowerShell module for SailPoint Identity Security API - Non-Employee Lifecycle Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MultiHostIntegration](https://www.powershellgallery.com/Packages/PSSailpoint.MultiHostIntegration/2.1.98) | 2.1.98

### Published: 12/09/2026 08:19:19 by OpenAPI Generator Team

PSSailpoint.MultiHostIntegration - the PowerShell module for SailPoint Identity Security API - Multi-Host Integration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusterTypes](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusterTypes/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:57 by OpenAPI Generator Team

PSSailpoint.ManagedClusterTypes - the PowerShell module for SailPoint Identity Security API - Managed Cluster Types

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClients](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClients/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:53 by OpenAPI Generator Team

PSSailpoint.ManagedClients - the PowerShell module for SailPoint Identity Security API - Managed Clients

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineMappingMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineMappingMetadata/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:50 by OpenAPI Generator Team

PSSailpoint.MachineMappingMetadata - the PowerShell module for SailPoint Identity Security API - Machine Mapping Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentityMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentityMetadata/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:46 by OpenAPI Generator Team

PSSailpoint.MachineIdentityMetadata - the PowerShell module for SailPoint Identity Security API - Machine Identity Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentitiesLifecycleActions](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentitiesLifecycleActions/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:43 by OpenAPI Generator Team

PSSailpoint.MachineIdentitiesLifecycleActions - the PowerShell module for SailPoint Identity Security API - Machine Identity Lifecycle Actions

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentities/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:38 by OpenAPI Generator Team

PSSailpoint.MachineIdentities - the PowerShell module for SailPoint Identity Security API - Machine Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineClassificationConfig](https://www.powershellgallery.com/Packages/PSSailpoint.MachineClassificationConfig/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:24 by OpenAPI Generator Team

PSSailpoint.MachineClassificationConfig - the PowerShell module for SailPoint Identity Security API - Machine Classification Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccounts](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccounts/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:13 by OpenAPI Generator Team

PSSailpoint.MachineAccounts - the PowerShell module for SailPoint Identity Security API - Machine Accounts

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountSubtypes/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:09 by OpenAPI Generator Team

PSSailpoint.MachineAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Machine Account Subtypes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountRecommendation](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountRecommendation/2.1.98) | 2.1.98

### Published: 12/09/2026 08:18:05 by OpenAPI Generator Team

PSSailpoint.MachineAccountRecommendation - the PowerShell module for SailPoint Identity Security API - Machine Account Recommendation

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineAccountCreationRequest](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountCreationRequest/2.1.98) | 2.1.98

### Published: 12/09/2026 08:17:56 by OpenAPI Generator Team

PSSailpoint.MachineAccountCreationRequest - the PowerShell module for SailPoint Identity Security API - Machine Account Creation Request

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountClassify](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountClassify/2.1.98) | 2.1.98

### Published: 12/09/2026 08:17:53 by OpenAPI Generator Team

PSSailpoint.MachineAccountClassify - the PowerShell module for SailPoint Identity Security API - Machine Account Classify

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.LifecycleStates](https://www.powershellgallery.com/Packages/PSSailpoint.LifecycleStates/2.1.98) | 2.1.98

### Published: 12/09/2026 08:17:47 by OpenAPI Generator Team

PSSailpoint.LifecycleStates - the PowerShell module for SailPoint Identity Security API - Lifecycle States

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivations](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivations/2.1.98) | 2.1.98

### Published: 12/09/2026 08:17:38 by OpenAPI Generator Team

PSSailpoint.JitActivations - the PowerShell module for SailPoint Identity Security API - JIT Activations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivationConvert](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivationConvert/2.1.98) | 2.1.98

### Published: 12/09/2026 08:17:34 by OpenAPI Generator Team

PSSailpoint.JitActivationConvert - the PowerShell module for SailPoint Identity Security API - JIT Activation Convert

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.JitAccess](https://www.powershellgallery.com/Packages/PSSailpoint.JitAccess/2.1.98) | 2.1.98

### Published: 12/09/2026 08:17:30 by OpenAPI Generator Team

PSSailpoint.JitAccess - the PowerShell module for SailPoint Identity Security API - JIT Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Intelligence](https://www.powershellgallery.com/Packages/PSSailpoint.Intelligence/2.1.98) | 2.1.98

### Published: 12/09/2026 08:17:26 by OpenAPI Generator Team

PSSailpoint.Intelligence - the PowerShell module for SailPoint Identity Security API - Intelligence

__Downloads__: 0 | __Repository__: 

## [OZOTaskScheduler](https://www.powershellgallery.com/Packages/OZOTaskScheduler/1.1.1) | 1.1.1

### Published: 12/09/2026 07:58:39 by Andy Lievertz <alievertz@onezeroone.dev>

Provides functions for managing Windows Task Scheduler tasks.

__Downloads__: 0 | __Repository__: https://github.com/onezeroone-dev/OZOTaskScheduler-PowerShell-Module

## [FoundationaLLM.Core](https://www.powershellgallery.com/Packages/FoundationaLLM.Core/1.1.0) | 1.1.0

### Published: 12/09/2026 07:21:31 by ciprian@foundationallm.ai

Provides core functionality for FoundationaLLM, including package deployment and management.

__Downloads__: 347 | __Repository__: 

## [OZOFiles](https://www.powershellgallery.com/Packages/OZOFiles/1.2.0) | 1.2.0

### Published: 12/09/2026 05:50:42 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One file management functions.

__Downloads__: 57 | __Repository__: https://github.com/onezeroone-dev/OZOFiles-PowerShell-Module

## [OZORegistry](https://www.powershellgallery.com/Packages/OZORegistry/1.1.0) | 1.1.0

### Published: 12/09/2026 05:44:35 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One registry management functions.

__Downloads__: 43 | __Repository__: https://github.com/onezeroone-dev/OZORegistry-PowerShell-Module

## [OZOStrings](https://www.powershellgallery.com/Packages/OZOStrings/1.4.0) | 1.4.0

### Published: 12/09/2026 05:31:23 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One string manipulation and processing functions

__Downloads__: 51 | __Repository__: https://github.com/onezeroone-dev/OZOStrings-PowerShell-Module

## [OZOAD](https://www.powershellgallery.com/Packages/OZOAD/1.1.1) | 1.1.1

### Published: 12/09/2026 04:24:55 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One Active Directory functions

__Downloads__: 49 | __Repository__: https://github.com/onezeroone-dev/OZOAD-PowerShell-Module

## [OZOLogger](https://www.powershellgallery.com/Packages/OZOLogger/1.2.1) | 1.2.1

### Published: 12/09/2026 04:24:09 by Andy Lievertz <alievertz@onezeroone.dev>

Provides a simple way to log to the Windows Event Log from PowerShell scripts.

__Downloads__: 156 | __Repository__: https://github.com/onezeroone-dev/OZOLogger-PowerShell-Module

## [OZO](https://www.powershellgallery.com/Packages/OZO/1.9.1) | 1.9.1

### Published: 12/09/2026 04:18:48 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One custom functions with few (or no) dependencies that do not fit into a more specific module. Windows only: Windows PowerShell 5.1 and PowerShell 7.

__Downloads__: 215 | __Repository__: https://github.com/onezeroone-dev/OZO-PowerShell-Module

## [Xcd](https://www.powershellgallery.com/Packages/Xcd/1.2.0) | 1.2.0

### Published: 12/09/2026 02:28:08 by involvex

Smart directory navigation and file viewing (extended cd)

__Downloads__: 0 | __Repository__: https://github.com/involvex/xcd

## [Works4me.Xurrent.GraphQL](https://www.powershellgallery.com/Packages/Works4me.Xurrent.GraphQL/1.1.0) | 1.1.0

### Published: 12/09/2026 01:11:23 by Klaas Vandeweerdt

This PowerShell module provides an easy and efficient way to interact with the Xurrent GraphQL API. The module leverages the Works4me.Xurrent.GraphQL library to simplify the process of interacting with the Xurrent GraphQL API, allowing you to take full advantage of its query and mutation capabilities.

__Downloads__: 310 | __Repository__: https://github.com/klaasvandeweerdt/works4me-xurrent-graphql-powershell

## [OCI.PSModules](https://www.powershellgallery.com/Packages/OCI.PSModules/151.0.0) | 151.0.0

### Published: 12/08/2026 21:55:20 by Oracle Cloud Infrastructure

Oracle Cloud Infrastructure (OCI) PowerShell Modules - Cmdlets to manage resources in OCI.
For more information, please visit: https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/powershell.htm

__Downloads__: 12,201 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Zpr](https://www.powershellgallery.com/Packages/OCI.PSModules.Zpr/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:50 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Zpr Service

__Downloads__: 4,212 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Workrequests](https://www.powershellgallery.com/Packages/OCI.PSModules.Workrequests/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:45 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Workrequests Service

__Downloads__: 14,831 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Wlms](https://www.powershellgallery.com/Packages/OCI.PSModules.Wlms/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:40 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Wlms Service

__Downloads__: 2,604 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Waf](https://www.powershellgallery.com/Packages/OCI.PSModules.Waf/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:34 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Waf Service

__Downloads__: 13,371 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Waas](https://www.powershellgallery.com/Packages/OCI.PSModules.Waas/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:28 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Waas Service

__Downloads__: 15,498 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Waa](https://www.powershellgallery.com/Packages/OCI.PSModules.Waa/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:22 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Waa Service

__Downloads__: 12,150 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Vulnerabilityscanning](https://www.powershellgallery.com/Packages/OCI.PSModules.Vulnerabilityscanning/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:16 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Vulnerabilityscanning Service

__Downloads__: 14,256 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Vnmonitoring](https://www.powershellgallery.com/Packages/OCI.PSModules.Vnmonitoring/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:10 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Vnmonitoring Service

__Downloads__: 12,159 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Visualbuilder](https://www.powershellgallery.com/Packages/OCI.PSModules.Visualbuilder/151.0.0) | 151.0.0

### Published: 12/08/2026 21:40:05 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Visualbuilder Service

__Downloads__: 12,923 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Vbsinst](https://www.powershellgallery.com/Packages/OCI.PSModules.Vbsinst/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:59 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Vbsinst Service

__Downloads__: 11,026 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Vault](https://www.powershellgallery.com/Packages/OCI.PSModules.Vault/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:54 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Vault Service

__Downloads__: 16,857 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Usageapi](https://www.powershellgallery.com/Packages/OCI.PSModules.Usageapi/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:48 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Usageapi Service

__Downloads__: 21,800 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Usage](https://www.powershellgallery.com/Packages/OCI.PSModules.Usage/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:42 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Usage Service

__Downloads__: 13,271 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Threatintelligence](https://www.powershellgallery.com/Packages/OCI.PSModules.Threatintelligence/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:36 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Threatintelligence Service

__Downloads__: 13,122 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Tenantmanagercontrolplane](https://www.powershellgallery.com/Packages/OCI.PSModules.Tenantmanagercontrolplane/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:31 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Tenantmanagercontrolplane Service

__Downloads__: 14,484 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Streaming](https://www.powershellgallery.com/Packages/OCI.PSModules.Streaming/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:25 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Streaming Service

__Downloads__: 14,673 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Stackmonitoring](https://www.powershellgallery.com/Packages/OCI.PSModules.Stackmonitoring/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:19 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Stackmonitoring Service

__Downloads__: 12,510 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Servicemanagerproxy](https://www.powershellgallery.com/Packages/OCI.PSModules.Servicemanagerproxy/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:14 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Servicemanagerproxy Service

__Downloads__: 14,509 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Servicecatalog](https://www.powershellgallery.com/Packages/OCI.PSModules.Servicecatalog/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:08 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Servicecatalog Service

__Downloads__: 13,870 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Self](https://www.powershellgallery.com/Packages/OCI.PSModules.Self/151.0.0) | 151.0.0

### Published: 12/08/2026 21:39:03 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Self Service

__Downloads__: 680 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Securityattribute](https://www.powershellgallery.com/Packages/OCI.PSModules.Securityattribute/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:58 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Securityattribute Service

__Downloads__: 4,235 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Secrets](https://www.powershellgallery.com/Packages/OCI.PSModules.Secrets/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:53 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Secrets Service

__Downloads__: 17,148 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Sch](https://www.powershellgallery.com/Packages/OCI.PSModules.Sch/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:47 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Sch Service

__Downloads__: 14,695 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Rover](https://www.powershellgallery.com/Packages/OCI.PSModules.Rover/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:41 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Rover Service

__Downloads__: 14,378 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Resourcesearch](https://www.powershellgallery.com/Packages/OCI.PSModules.Resourcesearch/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:35 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Resourcesearch Service

__Downloads__: 15,545 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Resourcescheduler](https://www.powershellgallery.com/Packages/OCI.PSModules.Resourcescheduler/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:29 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Resourcescheduler Service

__Downloads__: 7,198 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Resourcemanager](https://www.powershellgallery.com/Packages/OCI.PSModules.Resourcemanager/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:23 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Resourcemanager Service

__Downloads__: 14,749 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Resourceanalytics](https://www.powershellgallery.com/Packages/OCI.PSModules.Resourceanalytics/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:17 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Resourceanalytics Service

__Downloads__: 2,012 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Redis](https://www.powershellgallery.com/Packages/OCI.PSModules.Redis/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:12 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Redis Service

__Downloads__: 9,602 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Recovery](https://www.powershellgallery.com/Packages/OCI.PSModules.Recovery/151.0.0) | 151.0.0

### Published: 12/08/2026 21:38:07 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Recovery Service

__Downloads__: 11,099 | __Repository__: https://github.com/oracle/oci-powershell-modules/

*Updated: Friday, 11 December 2026 02:55:31 UTC*
