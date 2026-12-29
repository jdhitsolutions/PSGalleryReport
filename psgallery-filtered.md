# Latest from the PowerShell Gallery Filtered
![PS](images/powershell-emoji.png)

These are the latest 250 modules published to the [PowerShell Gallery](https://powershellgallery.org). Azure and AWS modules published by Microsoft and Amazon have been __excluded__ from this report. The newest modules are listed first. Use `Import-Module` to install them or check the online repository for more information.

## [EntraAccessAudit](https://www.powershellgallery.com/Packages/EntraAccessAudit/1.6.3) | 1.6.3

### Published: 12/29/2026 02:58:56 by Riff Millar

A read-only audit of who can get into a Microsoft Entra ID tenant and how: privileged roles and PIM, stale and guest accounts, MFA coverage, app credentials and permissions, service accounts, Conditional Access gaps and tenant-wide settings. Reads Microsoft Graph with GET requests and .Read. scopes only, and writes HTML, CSV and JSON reports. Signing in needs Microsoft.Graph.Authentication; evaluating a saved snapshot needs nothing else.

__Downloads__: 0 | __Repository__: https://github.com/riffmillar-itadmin/entra-access-audit

## [W10k](https://www.powershellgallery.com/Packages/W10k/1.0.0) | 1.0.0

### Published: 12/29/2026 02:42:29 by w10k

Fast, native prompt for PowerShell 7.4+: in-memory C# render plus async gitstatusd status, one line by default, presets and a configure TUI.

__Downloads__: 0 | __Repository__: 

## [psmxc](https://www.powershellgallery.com/Packages/psmxc/0.1.1) | 0.1.1

### Published: 12/29/2026 01:41:05 by PSMCX

Microsoft Execution Containers (MXC) as first-class PowerShell objects.

__Downloads__: 0 | __Repository__: https://github.com/jpsnover/PSMXC

## [IntuneTroubleshooter](https://www.powershellgallery.com/Packages/IntuneTroubleshooter/1.0.2) | 1.0.2

### Published: 12/29/2026 01:30:17 by Maurice Daly

Intune Troubleshooter reads a Microsoft Intune diagnostic package from a Windows device or a Mac and reports what went wrong, where it stopped, and how sure that is. The result is one HTML report that you can search, filter and print. Support for macOS is a preview.

COLLECT ON THE DEVICE: New-IntuneDiagnosticPackage collects on the Windows device or Mac you are using, analyses what it collected and opens the report.

ANALYSE A PACKAGE: Invoke-IntuneTroubleshooter reads the ZIP from Intune's Collect diagnostics action, or one that was collected on a device or a Mac. Export-IntuneTroubleshooterReport writes the report later from a saved result, and Get-IntuneDiagnosticSummary lists what a package holds and what is missing.

ON WINDOWS it follows Win32, Store and line-of-business apps, platform scripts, remediations, policy settings, Windows Update, the check-in of the Intune Management Extension, MDM sync, enrollment and Autopilot.

ON A MAC (preview) it follows DMG and PKG apps, shell scripts, configuration profiles, updates of macOS and of Microsoft apps, enrollment and setup, Platform SSO and FileVault.

YOUR DATA stays with you. Nothing from the device or the package is uploaded, nothing inside a package is run, and no AI is used. -Redact writes a report with names, addresses and IDs replaced, to share.

NETWORK: collecting tests the Microsoft endpoints Intune needs, and on a Mac Apple's too (-SkipEndpointTest turns that off). On Windows it also runs dsregcmd /status, which contacts Microsoft Entra ID. Writing a report asks the PowerShell Gallery once for the newest version of this module, sending only its name (-NoVersionCheck turns that off).

CHANGES TO THE DEVICE: on Windows, when the logs no longer name the apps, an elevated collection restarts the Intune Management Extension once (-SkipAppNameRefresh turns that off). On a Mac it only reads.

REQUIREMENTS: Windows with Windows PowerShell 5.1 or PowerShell 7. To collect on a Mac: macOS 15 or later, PowerShell 7.3 or later and an administrator account.

Source-available under the PolyForm Shield License 1.0.0. An independent community project, not affiliated with Microsoft.

__Downloads__: 0 | __Repository__: https://github.com/maurice-daly/IntuneTroubleshooter

## [Deskcheck.Fleet](https://www.powershellgallery.com/Packages/Deskcheck.Fleet/0.1.5) | 0.1.5

### Published: 12/29/2026 01:22:09 by Deskcheck

Hyper-V VM fleet for Deskcheck GUI test runs: leases, claims, health, push plan, run record.

__Downloads__: 0 | __Repository__: https://deskcheck.pro/

## [ToolInstall](https://www.powershellgallery.com/Packages/ToolInstall/0.3.10) | 0.3.10

### Published: 12/29/2026 00:55:52 by Jeffrey Snover

PowerShell module (Windows PowerShell 5.1 and PowerShell 7) that treats a missing command as a page fault: resolves a catalog or index recipe, prompts for consent, installs dependencies and the tool, refreshes PATH, verifies the binary, and resumes execution.

__Downloads__: 0 | __Repository__: 

## [PSMicrosoftEntraID](https://www.powershellgallery.com/Packages/PSMicrosoftEntraID/3.0.1) | 3.0.1

### Published: 12/29/2026 00:25:37 by Ondrej Kracmar

Administer Microsoft Entra ID from PowerShell over Microsoft Graph: users, guests and their authentication methods, groups and their members, applications and service principals, directory roles with Privileged Identity Management, Conditional Access, sign-in and audit logs, administrative units, contacts, devices, organization and Message Center, licence assignment down to individual service plans, batched requests, and incremental (delta) reads with resumable sessions. Returns typed objects rather than raw JSON.

__Downloads__: 0 | __Repository__: https://github.com/ondrejkracmar/PSMicrosoftEntraID

## [WindmillClient](https://www.powershellgallery.com/Packages/WindmillClient/1.922.0) | 1.922.0

### Published: 12/29/2026 00:23:14 by Windmill Labs

Client for the Windmill platform.

__Downloads__: 17,324 | __Repository__: https://github.com/windmill-labs/windmill/tree/main/powershell-client

## [WindowsDeviceLink](https://www.powershellgallery.com/Packages/WindowsDeviceLink/1.2.0) | 1.2.0

### Published: 12/29/2026 00:17:39 by Rory Vossepoel

Manage Microsoft Intune Device Association for Windows Autopilot device preparation. Use PowerShell or the GUI to pre-associate devices before OOBE, assign device names and move devices between tenants.

__Downloads__: 0 | __Repository__: https://github.com/roryvossepoel/WindowsDeviceLink

## [macss-devops](https://www.powershellgallery.com/Packages/macss-devops/10.9.0) | 10.9.0

### Published: 12/29/2026 00:01:08 by ccisne.dev

Automation and deployment toolkit for DevOps workflows across Flutter, Node.js, Dart, SQL Server, PostgreSQL, Oracle, Cloud Run, and repository governance.

__Downloads__: 74 | __Repository__: https://github.com/ccisnedev/PSDevOps

## [PasswordSolution](https://www.powershellgallery.com/Packages/PasswordSolution/2.2.0) | 2.2.0

### Published: 12/28/2026 23:33:47 by Przemyslaw Klys

This module allows the creation of password expiry emails for users, managers, administrators, and security according to defined templates. It's able to work with different rules allowing to fully customize who gets the email and when.

__Downloads__: 32,810 | __Repository__: https://github.com/EvotecIT/PasswordSolution

## [PSSharedGoods](https://www.powershellgallery.com/Packages/PSSharedGoods/0.0.315) | 0.0.315

### Published: 12/28/2026 23:19:10 by Przemyslaw Klys

Module covering functions that are shared within multiple projects

__Downloads__: 670,687 | __Repository__: https://github.com/EvotecIT/PSSharedGoods

## [DomainDetective](https://www.powershellgallery.com/Packages/DomainDetective/1.0.0) | 1.0.0

### Published: 12/28/2026 23:01:08 by Przemyslaw Klys

DomainDetective is a PowerShell module that provides features to work with domains, DNS, and other related information.

__Downloads__: 0 | __Repository__: https://github.com/EvotecIT/DomainDetective

## [PoSh-oVirt](https://www.powershellgallery.com/Packages/PoSh-oVirt/4.5.5.1570032) | 4.5.5.1570032

### Published: 12/28/2026 22:57:48 by Authored by David A. Stewart

Powershell functions for Managing Oracle Linux Virtualization Manager (or oVirt)

__Downloads__: 90 | __Repository__: https://www.powershellgallery.com/packages/PoSh-oVirt

## [PSMutant](https://www.powershellgallery.com/Packages/PSMutant/0.10.1) | 0.10.1

### Published: 12/28/2026 22:32:37 by Fortigi

Mutation testing for PowerShell. Injects small faults (flip -eq to -ne, $true to $false, N to N+1, drop -not) into your scripts using the PowerShell AST and reports how many your Pester suite catches - the metric line coverage cannot give you. Runs mutants in a throwaway sandbox so your source is never modified. Requires Pester 5.2.0 or later AT RUN TIME, and deliberately does not declare it as a RequiredModule: PSMutant runs under whichever Pester >= 5.2.0 you have loaded rather than importing one for you. Install Pester yourself if you do not already have it.

__Downloads__: 0 | __Repository__: https://github.com/Fortigi/PSMutant

## [SnowflakeTools](https://www.powershellgallery.com/Packages/SnowflakeTools/0.3.2) | 0.3.2

### Published: 12/28/2026 22:28:12 by Wondi Wolde

dbatools-style PowerShell module for managing Snowflake warehouses, clusters, FinOps, and queries via the Snowflake SQL REST API.

__Downloads__: 0 | __Repository__: https://github.com/wondisha/snowflake_ps_tools

## [PSComplexity](https://www.powershellgallery.com/Packages/PSComplexity/0.7.3) | 0.7.3

### Published: 12/28/2026 21:59:00 by Fortigi

Cyclomatic and cognitive complexity for PowerShell. Cognitive complexity implements the SonarSource metric in full (nesting-aware -- the better signal for "hard to understand"), scoring every reference example exactly as published, and extends it for PowerShell constructs the specification does not cover: ForEach-Object and Where-Object, the .ForEach() and .Where() methods, the && and || pipeline chains, and ?? and ??=. Measures per unit (function/filter, class method/constructor, initialised class property, + script body) via the PowerShell AST; ships a Test-PSComplexity gate for CI.

__Downloads__: 0 | __Repository__: https://github.com/Fortigi/PSComplexity

## [XProtectAssistant](https://www.powershellgallery.com/Packages/XProtectAssistant/2.3.0) | 2.3.0

### Published: 12/28/2026 21:42:26 by nerdy-rob

Installs, updates and starts XProtect Assistant: a local app that turns plain-English Milestone XProtect admin tasks into MilestonePSTools PowerShell, with a built-in AI model. Downloads the installer from the project's GitHub release and checks its SHA-256 before installing.

__Downloads__: 0 | __Repository__: https://github.com/nerdy-rob/xprotect-assistant

## [ClaudeCodeLauncher](https://www.powershellgallery.com/Packages/ClaudeCodeLauncher/0.5.0) | 0.5.0

### Published: 12/28/2026 21:36:48 by Mobe

Pick a folder or a previous session before starting Claude Code.

__Downloads__: 0 | __Repository__: https://github.com/Moarcoo/Claude-Code-Launcher

## [Aer](https://www.powershellgallery.com/Packages/Aer/0.2.1) | 0.2.1

### Published: 12/28/2026 20:40:57 by Henderson Andrade (GitHub: @hendersonandrade) | Henrique Mizael (GitHub: @hmizael)

AER: Azure Estate Report is a PowerShell module that collects Azure Resource Manager and Azure Resource Graph data to generate structured HTML assessments of Azure environments. It helps cloud, platform, governance, security, FinOps, and operations teams document subscriptions, resources, diagnostic settings, observability coverage, governance posture, and operational metadata for architecture reviews, environment assessments, and cloud management reporting. It can also generate Excel and PDF reports.

__Downloads__: 70 | __Repository__: https://kutiaio.github.io/azure-estate-report/

## [ConsoleMonster](https://www.powershellgallery.com/Packages/ConsoleMonster/3.3.0) | 3.3.0

### Published: 12/28/2026 20:32:42 by Przemyslaw Klys

Readable output for the commands you already run, and tables, trees, charts, live runs, dashboards, menus and forms when you need more. One engine for Windows PowerShell 5.1, PowerShell 7.6 or later and .NET, with no extra modules to install and plain text when output is redirected.

__Downloads__: 2,849 | __Repository__: https://consolemonster.dev/

## [TaxVett](https://www.powershellgallery.com/Packages/TaxVett/0.2.0) | 0.2.0

### Published: 12/28/2026 20:22:40 by TaxVett

Official TaxVett API PowerShell module

__Downloads__: 0 | __Repository__: https://taxvett.com/

## [Shmuelie.Utilities](https://www.powershellgallery.com/Packages/Shmuelie.Utilities/0.10.0) | 0.10.0

### Published: 12/28/2026 20:20:28 by Shmueli Englard

General developer utilities for PowerShell, .NET, Python, VS Code, Windows Terminal, services, and WPR.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.WinRT](https://www.powershellgallery.com/Packages/Shmuelie.WinRT/0.2.0) | 0.2.0

### Published: 12/28/2026 19:58:15 by Shmueli Englard

Windows-only PowerShell 7.4+ helpers for safely awaiting and converting Windows Runtime (WinRT) asynchronous APIs.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.Tui.Spectre](https://www.powershellgallery.com/Packages/Shmuelie.Tui.Spectre/0.1.0) | 0.1.0

### Published: 12/28/2026 19:53:29 by Shmueli Englard

Cross-platform PowerShell 7.4+ cmdlets exposing Spectre.Console rich terminal markup, composable widgets, progress/status/live displays, and interactive prompts.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [SelectHtml](https://www.powershellgallery.com/Packages/SelectHtml/1.1.19) | 1.1.19

### Published: 12/28/2026 19:15:51 by Brian Lalonde

Extracts content from an HTML document using an XPath expression.

__Downloads__: 1,563 | __Repository__: https://github.com/brianary/SelectHtml/

## [DnsClientX](https://www.powershellgallery.com/Packages/DnsClientX/2.4.0) | 2.4.0

### Published: 12/28/2026 19:08:47 by Przemyslaw Klys

DnsClientX is PowerShell module that allows you to query DNS servers for information. It supports DNS over UDP, TCP and DNS over HTTPS (DoH) and DNS over TLS (DoT). It supports multiple types of DNS queries and can be used to query public DNS servers, private DNS servers and has built-in DNS Providers.

__Downloads__: 946 | __Repository__: https://github.com/EvotecIT/DnsClientX

## [PsBash](https://www.powershellgallery.com/Packages/PsBash/0.15.19) | 0.15.19

### Published: 12/28/2026 19:01:26 by Andy Brummer

Real bash commands for PowerShell with typed objects. 76 commands (ls, grep, sort, awk, sed, jq, find, ps, du, tar, etc.) that accept real bash flags and return structured PowerShell objects while producing identical text output. Pipeline bridge pattern preserves typed objects through grep, sort, head, tail.

__Downloads__: 759 | __Repository__: https://github.com/standardbeagle/ps-bash

## [psake](https://www.powershellgallery.com/Packages/psake/5.0.5) | 5.0.5

### Published: 12/28/2026 18:32:37 by James Kovacs

psake is a build automation tool written in PowerShell. Define tasks with
dependencies, pre/post conditions, setup/teardown hooks, and input/output
caching. Supports a compile-only mode for inspecting build plans in tests,
structured output for GitHub Actions, and JSON output for tooling integration.

__Downloads__: 1,329,011 | __Repository__: https://github.com/psake/psake

## [fullscreen](https://www.powershellgallery.com/Packages/fullscreen/0.6.1) | 0.6.1

### Published: 12/28/2026 15:54:45 by trackd

fullscreen terminal apps, visual TUI designer and custom PowerShell TUIs.

__Downloads__: 0 | __Repository__: https://github.com/trackd/fullscreen

## [TextMate](https://www.powershellgallery.com/Packages/TextMate/0.4.2) | 0.4.2

### Published: 12/28/2026 15:52:28 by trackd

Managed TextMate syntax highlighting with built-in output and optional Spectre or XenoAtom rendering.

__Downloads__: 587 | __Repository__: https://github.com/trackd/TextMate

## [AzureBasicLoadBalancerUpgrade](https://www.powershellgallery.com/Packages/AzureBasicLoadBalancerUpgrade/2.5.41) | 2.5.41

### Published: 12/28/2026 15:16:47 by Matthew Bratschun

This module will migrate a Basic SKU load balancer connected to a Virtual Machine Scaleset or Virtual Machines to a Standard SKU load balancer, preserving the existing configuration and functionality.

__Downloads__: 45,240 | __Repository__: https://github.com/Azure/AzLoadBalancerMigration

## [IntuneHydrationKit](https://www.powershellgallery.com/Packages/IntuneHydrationKit/1.6.0) | 1.6.0

### Published: 12/28/2026 15:06:13 by Jorgeasaurus

Hydrates Microsoft Intune tenants with best-practice baseline configurations including policies, compliance packs, enrollment profiles, dynamic groups, security baselines, and conditional access starter packs.

__Downloads__: 894 | __Repository__: https://intunehydrationkit.com/

## [TerminalStyles](https://www.powershellgallery.com/Packages/TerminalStyles/0.13.0) | 0.13.0

### Published: 12/28/2026 14:40:14 by Felipe Cremerius

Theme your terminal from PowerShell: 20 bundled color schemes with an arrow-key picker that previews each theme live in your current tab (Enter keeps, Esc reverts). Switch color scheme, cursor, font, opacity, and background image in one command, and install curated coding fonts (JetBrains Mono, Fira Code, Cascadia Code and more) straight from their official sources. Works on Windows Terminal, macOS Terminal.app, iTerm2, and any terminal that supports OSC color sequences -- and can style zsh and bash as well as PowerShell. Runs on PowerShell 7 and Windows PowerShell 5.1, on Windows, macOS, and Linux.

__Downloads__: 77 | __Repository__: https://github.com/fcreme/TerminalStyles

## [QlikCloudCLI](https://www.powershellgallery.com/Packages/QlikCloudCLI/2.2.7) | 2.2.7

### Published: 12/28/2026 11:59:02 by Marc Collins

Qlik Cloud REST and Engine PowerShell commands generated from the QlikCloud client catalog.

__Downloads__: 0 | __Repository__: https://github.com/Nillth/QlikCloudCLI

## [M365Internals](https://www.powershellgallery.com/Packages/M365Internals/0.1.0) | 0.1.0

### Published: 12/28/2026 09:29:18 by Nathan McNulty

Inspect Microsoft 365 tenant settings, service health, licensing and reports, and preview supported configuration changes. Uses unofficial Microsoft 365 admin center APIs.

__Downloads__: 0 | __Repository__: https://github.com/MSCloudInternals/M365Internals

## [PurviewInternals](https://www.powershellgallery.com/Packages/PurviewInternals/0.1.0) | 0.1.0

### Published: 12/28/2026 09:29:01 by Nathan McNulty

Unofficial PowerShell tools for the Microsoft Purview portal. Inspect audit history and device inventory, manage DLP and retention policies, and work with sensitivity labels and eDiscovery cases.

__Downloads__: 0 | __Repository__: https://github.com/MSCloudInternals/PurviewInternals

## [DA.Library](https://www.powershellgallery.com/Packages/DA.Library/0.0.24) | 0.0.24

### Published: 12/28/2026 09:05:31 by Michael S. Clark

Wrapper and utility library for app and API endpoints for Dundee and Angus College Azure App Services

__Downloads__: 0 | __Repository__: 

## [PSEventViewer](https://www.powershellgallery.com/Packages/PSEventViewer/5.0.0) | 5.0.0

### Published: 12/28/2026 08:34:59 by Przemyslaw Klys

High-performance typed Windows Event Log queries, reports, exports, watchers, WEC, custom providers, diagnostics, and administration for PowerShell.

__Downloads__: 1,046,177 | __Repository__: https://github.com/EvotecIT/EventViewerX

## [PSSailpoint](https://www.powershellgallery.com/Packages/PSSailpoint/2.1.111) | 2.1.111

### Published: 12/28/2026 08:20:49 by Sailpoint Developer Relations

PSSailpoint - the PowerShell module for IdentityNow

__Downloads__: 28,212 | __Repository__: 

## [PSSailpoint.NERMV2025](https://www.powershellgallery.com/Packages/PSSailpoint.NERMV2025/2.1.111) | 2.1.111

### Published: 12/28/2026 08:19:18 by OpenAPI Generator Team

PSSailpoint.NERMV2025 - the PowerShell module for NERM API v2025

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.NERM](https://www.powershellgallery.com/Packages/PSSailpoint.NERM/2.1.111) | 2.1.111

### Published: 12/28/2026 08:19:15 by OpenAPI Generator Team

PSSailpoint.NERM - the PowerShell module for NERM API

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.Workflows](https://www.powershellgallery.com/Packages/PSSailpoint.Workflows/2.1.111) | 2.1.111

### Published: 12/28/2026 08:19:11 by OpenAPI Generator Team

PSSailpoint.Workflows - the PowerShell module for SailPoint Identity Security API - Workflows

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.UiPlugins](https://www.powershellgallery.com/Packages/PSSailpoint.UiPlugins/2.1.111) | 2.1.111

### Published: 12/28/2026 08:19:02 by OpenAPI Generator Team

PSSailpoint.UiPlugins - the PowerShell module for SailPoint Identity Security API - UI Plugins

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.UiMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.UiMetadata/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:59 by OpenAPI Generator Team

PSSailpoint.UiMetadata - the PowerShell module for SailPoint Identity Security API - UI Metadata

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Triggers](https://www.powershellgallery.com/Packages/PSSailpoint.Triggers/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:56 by OpenAPI Generator Team

PSSailpoint.Triggers - the PowerShell module for SailPoint Identity Security API - Triggers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Transforms](https://www.powershellgallery.com/Packages/PSSailpoint.Transforms/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:52 by OpenAPI Generator Team

PSSailpoint.Transforms - the PowerShell module for SailPoint Identity Security API - Transforms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TenantContext](https://www.powershellgallery.com/Packages/PSSailpoint.TenantContext/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:49 by OpenAPI Generator Team

PSSailpoint.TenantContext - the PowerShell module for SailPoint Identity Security API - Tenant Context

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Tenant](https://www.powershellgallery.com/Packages/PSSailpoint.Tenant/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:46 by OpenAPI Generator Team

PSSailpoint.Tenant - the PowerShell module for SailPoint Identity Security API - Tenant

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TaskManagement](https://www.powershellgallery.com/Packages/PSSailpoint.TaskManagement/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:43 by OpenAPI Generator Team

PSSailpoint.TaskManagement - the PowerShell module for SailPoint Identity Security API - Task Management

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Tags](https://www.powershellgallery.com/Packages/PSSailpoint.Tags/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:40 by OpenAPI Generator Team

PSSailpoint.Tags - the PowerShell module for SailPoint Identity Security API - Tags

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.TaggedObjects](https://www.powershellgallery.com/Packages/PSSailpoint.TaggedObjects/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:37 by OpenAPI Generator Team

PSSailpoint.TaggedObjects - the PowerShell module for SailPoint Identity Security API - Tagged Objects

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SuggestedEntitlementDescription](https://www.powershellgallery.com/Packages/PSSailpoint.SuggestedEntitlementDescription/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:34 by OpenAPI Generator Team

PSSailpoint.SuggestedEntitlementDescription - the PowerShell module for SailPoint Identity Security API - Suggested Entitlement Description

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SpConfig](https://www.powershellgallery.com/Packages/PSSailpoint.SpConfig/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:31 by OpenAPI Generator Team

PSSailpoint.SpConfig - the PowerShell module for SailPoint Identity Security API - SP-Config

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SourceUsages](https://www.powershellgallery.com/Packages/PSSailpoint.SourceUsages/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:24 by OpenAPI Generator Team

PSSailpoint.SourceUsages - the PowerShell module for SailPoint Identity Security API - Source Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SodViolations](https://www.powershellgallery.com/Packages/PSSailpoint.SodViolations/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:21 by OpenAPI Generator Team

PSSailpoint.SodViolations - the PowerShell module for SailPoint Identity Security API - SOD Violations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.SodPolicies/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:18 by OpenAPI Generator Team

PSSailpoint.SodPolicies - the PowerShell module for SailPoint Identity Security API - SOD Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodControls](https://www.powershellgallery.com/Packages/PSSailpoint.SodControls/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:15 by OpenAPI Generator Team

PSSailpoint.SodControls - the PowerShell module for SailPoint Identity Security API - SOD Controls

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.SimIntegrations](https://www.powershellgallery.com/Packages/PSSailpoint.SimIntegrations/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:12 by OpenAPI Generator Team

PSSailpoint.SimIntegrations - the PowerShell module for SailPoint Identity Security API - SIM Integrations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SharedSignalsFrameworkSsf](https://www.powershellgallery.com/Packages/PSSailpoint.SharedSignalsFrameworkSsf/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:09 by OpenAPI Generator Team

PSSailpoint.SharedSignalsFrameworkSsf - the PowerShell module for SailPoint Identity Security API - Shared Signals Framework (SSF)

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ServiceDeskIntegration](https://www.powershellgallery.com/Packages/PSSailpoint.ServiceDeskIntegration/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:05 by OpenAPI Generator Team

PSSailpoint.ServiceDeskIntegration - the PowerShell module for SailPoint Identity Security API - Service Desk Integration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Segments](https://www.powershellgallery.com/Packages/PSSailpoint.Segments/2.1.111) | 2.1.111

### Published: 12/28/2026 08:18:02 by OpenAPI Generator Team

PSSailpoint.Segments - the PowerShell module for SailPoint Identity Security API - Segments

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SearchAttributeConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.SearchAttributeConfiguration/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:59 by OpenAPI Generator Team

PSSailpoint.SearchAttributeConfiguration - the PowerShell module for SailPoint Identity Security API - Search Attribute Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Search](https://www.powershellgallery.com/Packages/PSSailpoint.Search/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:56 by OpenAPI Generator Team

PSSailpoint.Search - the PowerShell module for SailPoint Identity Security API - Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ScheduledSearch](https://www.powershellgallery.com/Packages/PSSailpoint.ScheduledSearch/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:52 by OpenAPI Generator Team

PSSailpoint.ScheduledSearch - the PowerShell module for SailPoint Identity Security API - Scheduled Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SavedSearch](https://www.powershellgallery.com/Packages/PSSailpoint.SavedSearch/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:48 by OpenAPI Generator Team

PSSailpoint.SavedSearch - the PowerShell module for SailPoint Identity Security API - Saved Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Roles](https://www.powershellgallery.com/Packages/PSSailpoint.Roles/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:45 by OpenAPI Generator Team

PSSailpoint.Roles - the PowerShell module for SailPoint Identity Security API - Roles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RolePropagation](https://www.powershellgallery.com/Packages/PSSailpoint.RolePropagation/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:42 by OpenAPI Generator Team

PSSailpoint.RolePropagation - the PowerShell module for SailPoint Identity Security API - Role Propagation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RoleInsights](https://www.powershellgallery.com/Packages/PSSailpoint.RoleInsights/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:39 by OpenAPI Generator Team

PSSailpoint.RoleInsights - the PowerShell module for SailPoint Identity Security API - Role Insights

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RequestableObjects](https://www.powershellgallery.com/Packages/PSSailpoint.RequestableObjects/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:36 by OpenAPI Generator Team

PSSailpoint.RequestableObjects - the PowerShell module for SailPoint Identity Security API - Requestable Objects

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReportsDataExtraction](https://www.powershellgallery.com/Packages/PSSailpoint.ReportsDataExtraction/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:33 by OpenAPI Generator Team

PSSailpoint.ReportsDataExtraction - the PowerShell module for SailPoint Identity Security API - Reports Data Extraction

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReminderEscalations](https://www.powershellgallery.com/Packages/PSSailpoint.ReminderEscalations/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:30 by OpenAPI Generator Team

PSSailpoint.ReminderEscalations - the PowerShell module for SailPoint Identity Security API - Reminder Escalations

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicMachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicMachineIdentities/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:27 by OpenAPI Generator Team

PSSailpoint.PublicMachineIdentities - the PowerShell module for SailPoint Identity Security API - Public Machine Identities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicIdentitiesConfig](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentitiesConfig/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:24 by OpenAPI Generator Team

PSSailpoint.PublicIdentitiesConfig - the PowerShell module for SailPoint Identity Security API - Public Identities Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PublicIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentities/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:20 by OpenAPI Generator Team

PSSailpoint.PublicIdentities - the PowerShell module for SailPoint Identity Security API - Public Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PrivilegeCriteriaConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.PrivilegeCriteriaConfiguration/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:16 by OpenAPI Generator Team

PSSailpoint.PrivilegeCriteriaConfiguration - the PowerShell module for SailPoint Identity Security API - Privilege Criteria Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PrivilegeCriteria](https://www.powershellgallery.com/Packages/PSSailpoint.PrivilegeCriteria/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:13 by OpenAPI Generator Team

PSSailpoint.PrivilegeCriteria - the PowerShell module for SailPoint Identity Security API - Privilege Criteria

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordSyncGroups](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordSyncGroups/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:06 by OpenAPI Generator Team

PSSailpoint.PasswordSyncGroups - the PowerShell module for SailPoint Identity Security API - Password Sync Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordPolicies/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:03 by OpenAPI Generator Team

PSSailpoint.PasswordPolicies - the PowerShell module for SailPoint Identity Security API - Password Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordManagement](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordManagement/2.1.111) | 2.1.111

### Published: 12/28/2026 08:17:00 by OpenAPI Generator Team

PSSailpoint.PasswordManagement - the PowerShell module for SailPoint Identity Security API - Password Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordConfiguration/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:54 by OpenAPI Generator Team

PSSailpoint.PasswordConfiguration - the PowerShell module for SailPoint Identity Security API - Password Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ParameterStorage](https://www.powershellgallery.com/Packages/PSSailpoint.ParameterStorage/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:51 by OpenAPI Generator Team

PSSailpoint.ParameterStorage - the PowerShell module for SailPoint Identity Security API - Parameter Storage

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.OrgConfig](https://www.powershellgallery.com/Packages/PSSailpoint.OrgConfig/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:48 by OpenAPI Generator Team

PSSailpoint.OrgConfig - the PowerShell module for SailPoint Identity Security API - Org Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Notifications](https://www.powershellgallery.com/Packages/PSSailpoint.Notifications/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:42 by OpenAPI Generator Team

PSSailpoint.Notifications - the PowerShell module for SailPoint Identity Security API - Notifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.NonEmployeeLifecycleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.NonEmployeeLifecycleManagement/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:39 by OpenAPI Generator Team

PSSailpoint.NonEmployeeLifecycleManagement - the PowerShell module for SailPoint Identity Security API - Non-Employee Lifecycle Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MultiHostIntegration](https://www.powershellgallery.com/Packages/PSSailpoint.MultiHostIntegration/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:35 by OpenAPI Generator Team

PSSailpoint.MultiHostIntegration - the PowerShell module for SailPoint Identity Security API - Multi-Host Integration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusters](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusters/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:29 by OpenAPI Generator Team

PSSailpoint.ManagedClusters - the PowerShell module for SailPoint Identity Security API - Managed Clusters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusterTypes](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusterTypes/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:26 by OpenAPI Generator Team

PSSailpoint.ManagedClusterTypes - the PowerShell module for SailPoint Identity Security API - Managed Cluster Types

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClients](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClients/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:22 by OpenAPI Generator Team

PSSailpoint.ManagedClients - the PowerShell module for SailPoint Identity Security API - Managed Clients

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineMappingMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineMappingMetadata/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:19 by OpenAPI Generator Team

PSSailpoint.MachineMappingMetadata - the PowerShell module for SailPoint Identity Security API - Machine Mapping Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentityMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentityMetadata/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:16 by OpenAPI Generator Team

PSSailpoint.MachineIdentityMetadata - the PowerShell module for SailPoint Identity Security API - Machine Identity Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentitiesLifecycleActions](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentitiesLifecycleActions/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:12 by OpenAPI Generator Team

PSSailpoint.MachineIdentitiesLifecycleActions - the PowerShell module for SailPoint Identity Security API - Machine Identity Lifecycle Actions

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentities/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:08 by OpenAPI Generator Team

PSSailpoint.MachineIdentities - the PowerShell module for SailPoint Identity Security API - Machine Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineClassificationConfig](https://www.powershellgallery.com/Packages/PSSailpoint.MachineClassificationConfig/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:05 by OpenAPI Generator Team

PSSailpoint.MachineClassificationConfig - the PowerShell module for SailPoint Identity Security API - Machine Classification Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccounts](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccounts/2.1.111) | 2.1.111

### Published: 12/28/2026 08:16:02 by OpenAPI Generator Team

PSSailpoint.MachineAccounts - the PowerShell module for SailPoint Identity Security API - Machine Accounts

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountSubtypes/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:59 by OpenAPI Generator Team

PSSailpoint.MachineAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Machine Account Subtypes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountRecommendation](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountRecommendation/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:55 by OpenAPI Generator Team

PSSailpoint.MachineAccountRecommendation - the PowerShell module for SailPoint Identity Security API - Machine Account Recommendation

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineAccountMappings](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountMappings/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:52 by OpenAPI Generator Team

PSSailpoint.MachineAccountMappings - the PowerShell module for SailPoint Identity Security API - Machine Account Mappings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountCreationRequest](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountCreationRequest/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:49 by OpenAPI Generator Team

PSSailpoint.MachineAccountCreationRequest - the PowerShell module for SailPoint Identity Security API - Machine Account Creation Request

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountClassify](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountClassify/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:46 by OpenAPI Generator Team

PSSailpoint.MachineAccountClassify - the PowerShell module for SailPoint Identity Security API - Machine Account Classify

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.LifecycleStates](https://www.powershellgallery.com/Packages/PSSailpoint.LifecycleStates/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:43 by OpenAPI Generator Team

PSSailpoint.LifecycleStates - the PowerShell module for SailPoint Identity Security API - Lifecycle States

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivations](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivations/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:34 by OpenAPI Generator Team

PSSailpoint.JitActivations - the PowerShell module for SailPoint Identity Security API - JIT Activations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitAccess](https://www.powershellgallery.com/Packages/PSSailpoint.JitAccess/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:25 by OpenAPI Generator Team

PSSailpoint.JitAccess - the PowerShell module for SailPoint Identity Security API - JIT Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Intelligence](https://www.powershellgallery.com/Packages/PSSailpoint.Intelligence/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:21 by OpenAPI Generator Team

PSSailpoint.Intelligence - the PowerShell module for SailPoint Identity Security API - Intelligence

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.IdentityProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityProfiles/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:18 by OpenAPI Generator Team

PSSailpoint.IdentityProfiles - the PowerShell module for SailPoint Identity Security API - Identity Profiles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IdentityHistory](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityHistory/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:15 by OpenAPI Generator Team

PSSailpoint.IdentityHistory - the PowerShell module for SailPoint Identity Security API - Identity History

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Icons](https://www.powershellgallery.com/Packages/PSSailpoint.Icons/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:03 by OpenAPI Generator Team

PSSailpoint.Icons - the PowerShell module for SailPoint Identity Security API - Icons

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRoleMining](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRoleMining/2.1.111) | 2.1.111

### Published: 12/28/2026 08:15:00 by OpenAPI Generator Team

PSSailpoint.IaiRoleMining - the PowerShell module for SailPoint Identity Security API - IAI Role Mining

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiOutliers](https://www.powershellgallery.com/Packages/PSSailpoint.IaiOutliers/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:50 by OpenAPI Generator Team

PSSailpoint.IaiOutliers - the PowerShell module for SailPoint Identity Security API - IAI Outliers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiCommonAccess](https://www.powershellgallery.com/Packages/PSSailpoint.IaiCommonAccess/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:47 by OpenAPI Generator Team

PSSailpoint.IaiCommonAccess - the PowerShell module for SailPoint Identity Security API - IAI Common Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiAccessRequestRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiAccessRequestRecommendations/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:43 by OpenAPI Generator Team

PSSailpoint.IaiAccessRequestRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Access Request Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.HumanAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountSubtypes/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:38 by OpenAPI Generator Team

PSSailpoint.HumanAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Human Account Subtypes

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.HumanAccountRequests](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountRequests/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:35 by OpenAPI Generator Team

PSSailpoint.HumanAccountRequests - the PowerShell module for SailPoint Identity Security API - Human Account Requests

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GovernanceGroups](https://www.powershellgallery.com/Packages/PSSailpoint.GovernanceGroups/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:33 by OpenAPI Generator Team

PSSailpoint.GovernanceGroups - the PowerShell module for SailPoint Identity Security API - Governance Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.GenericRequestApprovalConfig](https://www.powershellgallery.com/Packages/PSSailpoint.GenericRequestApprovalConfig/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:23 by OpenAPI Generator Team

PSSailpoint.GenericRequestApprovalConfig - the PowerShell module for SailPoint Identity Security API - Generic Request Approval Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Generic](https://www.powershellgallery.com/Packages/PSSailpoint.Generic/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:20 by OpenAPI Generator Team

PSSailpoint.Generic - the PowerShell module for SailPoint Identity Security API - Generic

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Entitlements](https://www.powershellgallery.com/Packages/PSSailpoint.Entitlements/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:17 by OpenAPI Generator Team

PSSailpoint.Entitlements - the PowerShell module for SailPoint Identity Security API - Entitlements

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.EntitlementConnections](https://www.powershellgallery.com/Packages/PSSailpoint.EntitlementConnections/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:14 by OpenAPI Generator Team

PSSailpoint.EntitlementConnections - the PowerShell module for SailPoint Identity Security API - Entitlement Connections

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Devices](https://www.powershellgallery.com/Packages/PSSailpoint.Devices/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:06 by OpenAPI Generator Team

PSSailpoint.Devices - the PowerShell module for SailPoint Identity Security API - Devices

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.DeclassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.DeclassifySource/2.1.111) | 2.1.111

### Published: 12/28/2026 08:14:02 by OpenAPI Generator Team

PSSailpoint.DeclassifySource - the PowerShell module for SailPoint Identity Security API - Declassify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataSegmentation](https://www.powershellgallery.com/Packages/PSSailpoint.DataSegmentation/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:59 by OpenAPI Generator Team

PSSailpoint.DataSegmentation - the PowerShell module for SailPoint Identity Security API - Data Segmentation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataAccessSecurity](https://www.powershellgallery.com/Packages/PSSailpoint.DataAccessSecurity/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:55 by OpenAPI Generator Team

PSSailpoint.DataAccessSecurity - the PowerShell module for SailPoint Identity Security API - Data Access Security

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomUserLevels](https://www.powershellgallery.com/Packages/PSSailpoint.CustomUserLevels/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:51 by OpenAPI Generator Team

PSSailpoint.CustomUserLevels - the PowerShell module for SailPoint Identity Security API - Custom User Levels

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomForms](https://www.powershellgallery.com/Packages/PSSailpoint.CustomForms/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:43 by OpenAPI Generator Team

PSSailpoint.CustomForms - the PowerShell module for SailPoint Identity Security API - Custom Forms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Credentials](https://www.powershellgallery.com/Packages/PSSailpoint.Credentials/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:39 by OpenAPI Generator Team

PSSailpoint.Credentials - the PowerShell module for SailPoint Identity Security API - Credentials

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Connectors](https://www.powershellgallery.com/Packages/PSSailpoint.Connectors/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:35 by OpenAPI Generator Team

PSSailpoint.Connectors - the PowerShell module for SailPoint Identity Security API - Connectors

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorRuleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorRuleManagement/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:32 by OpenAPI Generator Team

PSSailpoint.ConnectorRuleManagement - the PowerShell module for SailPoint Identity Security API - Connector Rule Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorCustomizers](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorCustomizers/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:27 by OpenAPI Generator Team

PSSailpoint.ConnectorCustomizers - the PowerShell module for SailPoint Identity Security API - Connector Customizers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConfigurationHub](https://www.powershellgallery.com/Packages/PSSailpoint.ConfigurationHub/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:24 by OpenAPI Generator Team

PSSailpoint.ConfigurationHub - the PowerShell module for SailPoint Identity Security API - Configuration Hub

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ClassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.ClassifySource/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:20 by OpenAPI Generator Team

PSSailpoint.ClassifySource - the PowerShell module for SailPoint Identity Security API - Classify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationSummaries](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationSummaries/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:12 by OpenAPI Generator Team

PSSailpoint.CertificationSummaries - the PowerShell module for SailPoint Identity Security API - Certification Summaries

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationCampaignFilters](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationCampaignFilters/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:04 by OpenAPI Generator Team

PSSailpoint.CertificationCampaignFilters - the PowerShell module for SailPoint Identity Security API - Certification Campaign Filters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Capabilities](https://www.powershellgallery.com/Packages/PSSailpoint.Capabilities/2.1.111) | 2.1.111

### Published: 12/28/2026 08:13:00 by OpenAPI Generator Team

PSSailpoint.Capabilities - the PowerShell module for SailPoint Identity Security API - Capabilities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.BusinessApplications](https://www.powershellgallery.com/Packages/PSSailpoint.BusinessApplications/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:56 by OpenAPI Generator Team

PSSailpoint.BusinessApplications - the PowerShell module for SailPoint Identity Security API - Business Applications

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Branding](https://www.powershellgallery.com/Packages/PSSailpoint.Branding/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:51 by OpenAPI Generator Team

PSSailpoint.Branding - the PowerShell module for SailPoint Identity Security API - Branding

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthUsers](https://www.powershellgallery.com/Packages/PSSailpoint.AuthUsers/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:47 by OpenAPI Generator Team

PSSailpoint.AuthUsers - the PowerShell module for SailPoint Identity Security API - Auth Users

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthProfile](https://www.powershellgallery.com/Packages/PSSailpoint.AuthProfile/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:44 by OpenAPI Generator Team

PSSailpoint.AuthProfile - the PowerShell module for SailPoint Identity Security API - Auth Profile

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Apps](https://www.powershellgallery.com/Packages/PSSailpoint.Apps/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:40 by OpenAPI Generator Team

PSSailpoint.Apps - the PowerShell module for SailPoint Identity Security API - Apps

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Approvals](https://www.powershellgallery.com/Packages/PSSailpoint.Approvals/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:36 by OpenAPI Generator Team

PSSailpoint.Approvals - the PowerShell module for SailPoint Identity Security API - Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApplicationDiscovery](https://www.powershellgallery.com/Packages/PSSailpoint.ApplicationDiscovery/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:32 by OpenAPI Generator Team

PSSailpoint.ApplicationDiscovery - the PowerShell module for SailPoint Identity Security API - Application Discovery

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApiUsage](https://www.powershellgallery.com/Packages/PSSailpoint.ApiUsage/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:29 by OpenAPI Generator Team

PSSailpoint.ApiUsage - the PowerShell module for SailPoint Identity Security API - Api Usage

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Accounts](https://www.powershellgallery.com/Packages/PSSailpoint.Accounts/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:25 by OpenAPI Generator Team

PSSailpoint.Accounts - the PowerShell module for SailPoint Identity Security API - Accounts

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountUsages](https://www.powershellgallery.com/Packages/PSSailpoint.AccountUsages/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:21 by OpenAPI Generator Team

PSSailpoint.AccountUsages - the PowerShell module for SailPoint Identity Security API - Account Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountRequestConfig](https://www.powershellgallery.com/Packages/PSSailpoint.AccountRequestConfig/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:17 by OpenAPI Generator Team

PSSailpoint.AccountRequestConfig - the PowerShell module for SailPoint Identity Security API - Account Request Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.AccountDeletionRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccountDeletionRequests/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:14 by OpenAPI Generator Team

PSSailpoint.AccountDeletionRequests - the PowerShell module for SailPoint Identity Security API - Account Deletion Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountAggregations](https://www.powershellgallery.com/Packages/PSSailpoint.AccountAggregations/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:10 by OpenAPI Generator Team

PSSailpoint.AccountAggregations - the PowerShell module for SailPoint Identity Security API - Account Aggregations

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountActivities](https://www.powershellgallery.com/Packages/PSSailpoint.AccountActivities/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:07 by OpenAPI Generator Team

PSSailpoint.AccountActivities - the PowerShell module for SailPoint Identity Security API - Account Activities

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequests/2.1.111) | 2.1.111

### Published: 12/28/2026 08:12:03 by OpenAPI Generator Team

PSSailpoint.AccessRequests - the PowerShell module for SailPoint Identity Security API - Access Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestIdentityMetrics](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestIdentityMetrics/2.1.111) | 2.1.111

### Published: 12/28/2026 08:11:57 by OpenAPI Generator Team

PSSailpoint.AccessRequestIdentityMetrics - the PowerShell module for SailPoint Identity Security API - Access Request Identity Metrics

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestApprovals](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestApprovals/2.1.111) | 2.1.111

### Published: 12/28/2026 08:11:53 by OpenAPI Generator Team

PSSailpoint.AccessRequestApprovals - the PowerShell module for SailPoint Identity Security API - Access Request Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.AccessProfiles/2.1.111) | 2.1.111

### Published: 12/28/2026 08:11:47 by OpenAPI Generator Team

PSSailpoint.AccessProfiles - the PowerShell module for SailPoint Identity Security API - Access Profiles

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessModelMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.AccessModelMetadata/2.1.111) | 2.1.111

### Published: 12/28/2026 08:11:42 by OpenAPI Generator Team

PSSailpoint.AccessModelMetadata - the PowerShell module for SailPoint Identity Security API - Access Model Metadata

__Downloads__: 8 | __Repository__: 

## [Mailozaurr](https://www.powershellgallery.com/Packages/Mailozaurr/4.0.0) | 4.0.0

### Published: 12/28/2026 07:32:23 by Przemyslaw Klys

PowerShell email toolkit for SMTP, IMAP, POP3, Microsoft Graph, Gmail, SendGrid, Mailgun, and Amazon SES, with message-file, PST/OST archive, signing, and encryption workflows.

__Downloads__: 1,245,739 | __Repository__: https://github.com/EvotecIT/MailoZaurr

## [Wharfkey](https://www.powershellgallery.com/Packages/Wharfkey/2.2.0) | 2.2.0

### Published: 12/28/2026 07:16:50 by Junaid Ahmed

One local page for your Podman, Docker and Kubernetes apps: start, stop, open, manage images and compose projects, and find test logins. Start it with Start-Wharfkey.

__Downloads__: 0 | __Repository__: https://github.com/jahmed-cloud/wharfkey

## [EndpointComplianceScan](https://www.powershellgallery.com/Packages/EndpointComplianceScan/1.3.2) | 1.3.2

### Published: 12/28/2026 04:38:25 by Riff Millar

A read-only scanner that checks a Windows workstation or server against compliance frameworks chosen at run time (CMMC, NIST SP 800-171 and 800-53, DISA STIGs, CIS Controls, NIST CSF, PCI DSS, HIPAA, SOX IT general controls) and reports a result with evidence for each requirement. Includes a roll-up across machines and a scheduled-scan installer.

__Downloads__: 0 | __Repository__: https://github.com/riffmillar-itadmin/endpoint-compliance-scan

## [WeBlocker](https://www.powershellgallery.com/Packages/WeBlocker/0.1.1) | 0.1.1

### Published: 12/28/2026 03:32:39 by Moehammad Keanu Alfarel

Simple CLI App To Block Web Title Or Even Search Query.

__Downloads__: 0 | __Repository__: https://github.com/kenn-project/WeBlocker

## [EmailValidation.Sdk](https://www.powershellgallery.com/Packages/EmailValidation.Sdk/1.0.0) | 1.0.0

### Published: 12/28/2026 02:59:55 by email-validation.org

Official PowerShell SDK for the email-validation.org API: validate addresses, read credits, usage and status, run bulk jobs and verify webhooks.

__Downloads__: 0 | __Repository__: https://email-validation.org/docs/sdks/powershell/

## [365TUNE](https://www.powershellgallery.com/Packages/365TUNE/2.4.2) | 2.4.2

### Published: 12/28/2026 02:32:13 by Metawise Consulting LLC

365TUNE Security & Compliance Connector. Grants, checks and removes the access the 365TUNE assessment needs across Azure, Exchange Online, Teams, Microsoft Graph, Security & Compliance, SharePoint Online and Copilot Studio (Dataverse).

__Downloads__: 445 | __Repository__: https://365tune.com/

## [DriverAutomationToolCore](https://www.powershellgallery.com/Packages/DriverAutomationToolCore/10.5.10) | 10.5.10

### Published: 12/28/2026 02:15:15 by Maurice Daly

Driver Automation Tool core module: the function library behind the Driver Automation Tool, which downloads, extracts and packages OEM driver and BIOS updates for Configuration Manager and Intune. For scripting; install DriverAutomationTool-Official for the full tool with its UI. Settings, logs and downloads are kept in %ProgramData%\Driver Automation Tool.

__Downloads__: 0 | __Repository__: https://github.com/maurice-daly/DriverAutomationTool

## [DriverAutomationTool](https://www.powershellgallery.com/Packages/DriverAutomationTool/10.5.10) | 10.5.10

### Published: 12/28/2026 02:15:05 by Maurice Daly

Driver Automation Tool: downloads, extracts and packages OEM driver and BIOS updates (Dell, HP, Lenovo, Microsoft Surface, Acer, Panasonic, Fujitsu) for Configuration Manager and Intune. Run Start-DriverAutomationTool from an elevated PowerShell to open the tool, or Start-DATHeadlessBuild for unattended builds. Settings, logs and downloads are kept in %ProgramData%\Driver Automation Tool.

__Downloads__: 66 | __Repository__: https://github.com/maurice-daly/DriverAutomationTool

## [PSAutoFix](https://www.powershellgallery.com/Packages/PSAutoFix/0.1.0) | 0.1.0

### Published: 12/28/2026 02:02:13 by Doug Finke

Turn PowerShell errors into AI-suggested commands you can run, edit, copy, or dismiss right at the prompt.

__Downloads__: 0 | __Repository__: https://github.com/dfinke/PSAutoFix

## [Shmuelie.Copilot](https://www.powershellgallery.com/Packages/Shmuelie.Copilot/0.11.0) | 0.11.0

### Published: 12/28/2026 00:35:56 by Shmueli Englard

GitHub Copilot CLI session, plugin, marketplace, and MCP helpers.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.Tui](https://www.powershellgallery.com/Packages/Shmuelie.Tui/0.1.0) | 0.1.0

### Published: 12/28/2026 00:35:12 by Shmueli Englard

Cross-platform zero-dependency VT/ANSI interactive filterable TUI selector for PowerShell 7.4+.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.DevTunnel](https://www.powershellgallery.com/Packages/Shmuelie.DevTunnel/0.2.1) | 0.2.1

### Published: 12/28/2026 00:35:09 by Shmueli Englard

PowerShell wrappers for the Microsoft devtunnel CLI.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.PackageManagement](https://www.powershellgallery.com/Packages/Shmuelie.PackageManagement/0.4.0) | 0.4.0

### Published: 12/28/2026 00:32:33 by Shmueli Englard

Provider-neutral package update orchestration with eight optional integrations, per-target confirmation, and typed outcomes.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.Windows](https://www.powershellgallery.com/Packages/Shmuelie.Windows/0.4.1) | 0.4.1

### Published: 12/28/2026 00:32:32 by Shmueli Englard

Windows-only developer utilities: installed applications, Windows Terminal, Windows Performance Recorder, service host processes, and app-installer packages.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.DotNet](https://www.powershellgallery.com/Packages/Shmuelie.DotNet/0.3.1) | 0.3.1

### Published: 12/28/2026 00:31:19 by Shmueli Englard

User-local .NET SDK installation and .NET tool management helpers.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.Dsc](https://www.powershellgallery.com/Packages/Shmuelie.Dsc/0.5.3) | 0.5.3

### Published: 12/28/2026 00:30:40 by Shmueli Englard

Class-based DSC v3 resources for developer machine setup (directories, file copies, symlinks, PowerShell modules/repositories, VS Code/Visual Studio/Edge/npm/Claude/Copilot/uv/Python/NuGet tooling, Chocolatey, scheduled tasks, local groups, registry JSON) plus dsc CLI wrapper cmdlets with native Write-Progress.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.Git](https://www.powershellgallery.com/Packages/Shmuelie.Git/0.13.1) | 0.13.1

### Published: 12/28/2026 00:29:25 by Shmueli Englard

Git repository, worktree, completion, status, and PSReadLine prediction helpers.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.Node](https://www.powershellgallery.com/Packages/Shmuelie.Node/0.2.1) | 0.2.1

### Published: 12/28/2026 00:28:52 by Shmueli Englard

Node.js, nvm-windows, npm package, and Azure DevOps npm credential helpers.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [chplib](https://www.powershellgallery.com/Packages/chplib/0.0.19) | 0.0.19

### Published: 12/28/2026 00:14:30 by chrishenn

Chris Pwsh Lib

__Downloads__: 123 | __Repository__: 

## [AdNoctem.Substrate.PowerShell](https://www.powershellgallery.com/Packages/AdNoctem.Substrate.PowerShell/0.5.6) | 0.5.6

### Published: 12/27/2026 23:16:13 by MVProwess

Reusable Windows administration APIs with PowerShell commands for registry, networking, security, packages, Office and system operations.

__Downloads__: 0 | __Repository__: https://github.com/adnoctem/substrate

## [UnmanagedLayersAnalyser](https://www.powershellgallery.com/Packages/UnmanagedLayersAnalyser/2.0.0) | 2.0.0

### Published: 12/27/2026 21:26:31 by PowerThomas

Finds, compares and removes unmanaged layers in Power Platform / Dataverse managed solutions. Guided or in a pipeline, signed in through Azure CLI, without an app registration.

__Downloads__: 0 | __Repository__: https://github.com/PowerThomas/unmanaged-layers-analyser

## [Trex](https://www.powershellgallery.com/Packages/Trex/0.5.0) | 0.5.0

### Published: 12/27/2026 21:06:53 by Mark Newton

TREX (Token Regular EXpression) is a regex-shaped pattern language over typed tokens. The lexer reads the input once into typed tokens and a pattern matches over them: a whole number, word, quoted string, IP address, URL, email address, timestamp, version and 17 more kinds are one atom each, and the whitespace between tokens is never written. A pattern can save a text under a name and require it again later, a balanced bracket group matches whole, and matching does not backtrack. Seventeen property axes measure the input at each position, and a pattern can use most of them as a condition.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/trex

## [PSWriteOffice](https://www.powershellgallery.com/Packages/PSWriteOffice/4.1.0) | 4.1.0

### Published: 12/27/2026 21:05:17 by Przemyslaw Klys

PowerShell document automation for Office, PDF, Project, Access, EPUB, iWork, OneNote, Jupyter notebooks, OpenDocument, email, and text formats. Create, edit, inspect, and convert through OfficeIMO without Microsoft Office installed.

__Downloads__: 158,661 | __Repository__: https://github.com/EvotecIT/OfficeIMO

## [PatchPaladin](https://www.powershellgallery.com/Packages/PatchPaladin/1.0.0) | 1.0.0

### Published: 12/27/2026 20:07:53 by Donna Ryan

Finds and downloads x64 Windows 10, Windows 11 and Windows Server updates for offline image servicing, using the Microsoft Update Catalog and Microsoft CDN as the source of truth. Replaces OSDSUS / OSDUpdate.

__Downloads__: 0 | __Repository__: https://github.com/thenotoriousdrr/PatchPaladin

## [Zstd](https://www.powershellgallery.com/Packages/Zstd/0.3.1) | 0.3.1

### Published: 12/27/2026 19:25:57 by Mark Newton

Zstandard (zstd) compression for PowerShell. PowerShell has no zstd command of its own. .NET 11, under PowerShell 7.7, adds a zstd stream class; Windows PowerShell 5.1 and PowerShell 7.6 have neither. This module adds Compress-Zstd, Expand-Zstd and New-ZstdDictionary. They use libzstd 1.6.0, the reference implementation, which is part of the module. They work with files and with bytes in the pipeline, at levels 1 to 22, with up to 256 worker threads and with trained dictionaries. Every output has a checksum, and -MaxMemory limits the memory that a command uses. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlets are the library, not a wrapper over a command line. The module runs on Windows x64 and Arm64, in PowerShell 7.4 or later and in Windows PowerShell 5.1. It does not need the Visual C++ Redistributable. Source and issues: https://github.com/Variably-Constant/Zstd. PoWerRuSt: https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/Zstd

## [GenXdev.PWA](https://www.powershellgallery.com/Packages/GenXdev.PWA/3.46.0) | 3.46.0

### Published: 12/27/2026 19:14:07 by genXdev

A PowerShell module for creating Progressive Web Applications.

__Downloads__: 0 | __Repository__: https://powershell.genxdev.net/#GenXdev.PWA

## [GenXdev](https://www.powershellgallery.com/Packages/GenXdev/3.46.0) | 3.46.0

### Published: 12/27/2026 19:12:50 by genXdev

An all-in-one PowerShell toolkit combining AI, browser automation, media control, databases, and Windows utilities into one module.

__Downloads__: 883 | __Repository__: https://powershell.genxdev.net/#GenXdev

## [Flynnel](https://www.powershellgallery.com/Packages/Flynnel/0.8.0) | 0.8.0

### Published: 12/27/2026 19:07:28 by Mark Newton

Commands that run work on all the processors of your computer. They calculate with arrays, read and check many files, and search and change text. You give a command a whole array or a list of files in one call, and the command divides the work between the processors. Other commands run functions that you compile to WebAssembly, run programs on a graphics card, calculate with many matrices in one call, send items between runspaces, and show how long the parts of a call took. The commands call the Rust library Flynnel directly. Every command also has a shorter name with the prefix Fly. The module runs on Windows x64 and Linux x64. It needs PowerShell 7.4 or later, or Windows PowerShell 5.1. The documentation is at https://wiki.variablyconstant.com/flynnel/. The source code is at https://github.com/Variably-Constant/Flynnel. The module is made with PoWerRuSt, https://github.com/Variably-Constant/PWRS.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/Flynnel

## [OSDStage](https://www.powershellgallery.com/Packages/OSDStage/1.1.1) | 1.1.1

### Published: 12/27/2026 17:09:55 by Rory Vossepoel

Stage apps, Windows updates and device configuration in WinPE for execution during SetupComplete before OOBE. Supports OSDCloud integration, repository packages, optional USB caching and deployment reports.

__Downloads__: 0 | __Repository__: https://github.com/roryvossepoel/OSDStage

## [FogSdk.V2](https://www.powershellgallery.com/Packages/FogSdk.V2/1.0.0) | 1.0.0

### Published: 12/27/2026 16:13:47 by FOG Project

PowerShell client for the FOG Project API v2.

__Downloads__: 0 | __Repository__: https://github.com/FOGProject/fog-sdk

## [FogSdk](https://www.powershellgallery.com/Packages/FogSdk/0.3.0) | 0.3.0

### Published: 12/27/2026 16:13:45 by FOG Project

PowerShell client for the FOG Project API v1, one cmdlet for each operation, with a credential store.

__Downloads__: 0 | __Repository__: https://github.com/FOGProject/fog-sdk

## [PSYamlTUI](https://www.powershellgallery.com/Packages/PSYamlTUI/1.10.1) | 1.10.1

### Published: 12/27/2026 15:57:04 by Dan Metzler

YAML-powered terminal UI menus for PowerShell. Define once, navigate anywhere - with recursive submenus, automatic terminal detection, and safe script execution built in.

__Downloads__: 90 | __Repository__: https://github.com/dan-metzler/PSYamlTUI

## [SHIRDoctor](https://www.powershellgallery.com/Packages/SHIRDoctor/2.35.8) | 2.35.8

### Published: 12/27/2026 15:09:45 by AShakerQA

Generate daily HTML, JSON and Markdown health reports for Azure Data Factory self-hosted integration runtimes (SHIR). Check node status, queues, VM metrics, pipeline failures, copy throughput and capacity.

__Downloads__: 0 | __Repository__: https://github.com/AShakerQA/shir-doctor

## [AdminByRequest](https://www.powershellgallery.com/Packages/AdminByRequest/1.5.0) | 1.5.0

### Published: 12/27/2026 15:00:20 by Jarno Colombeen

Module to interact with the Admin by Request APIs

__Downloads__: 1,689 | __Repository__: https://github.com/colombeen/AdminByRequest

## [ConsoleQR](https://www.powershellgallery.com/Packages/ConsoleQR/1.0.0) | 1.0.0

### Published: 12/27/2026 14:43:51 by saturnus25

Render QR codes offline in the console using pure PowerShell. Includes Spanish and English help.

__Downloads__: 0 | __Repository__: https://github.com/saturnus25/ConsoleQR-PowerShell-Module

## [MyPSFunctions](https://www.powershellgallery.com/Packages/MyPSFunctions/4.0.0) | 4.0.0

### Published: 12/27/2026 13:28:52 by John@MyPSFunctions.com

This Module has been created to provide a repository of my Daily Functions. - This module is provided as is without any support. Please be aware you are using this module as your own risks without any responsabilities from us.

__Downloads__: 665 | __Repository__: 

## [HGPM](https://www.powershellgallery.com/Packages/HGPM/0.5.1) | 0.5.1

### Published: 12/27/2026 12:55:10 by JM2K69 NicolasBn

Consoles like GPMC and Active Directory Users and Computers for Samba AD and Windows AD, on Windows and Linux (PowerShell 7 and Avalonia): the GPOs of a domain, their links, settings (administrative templates, security settings, preferences), security filtering, backups, recycle bin, templates, drift from their approved version, and an approval workflow built on the rights of the domain; its users, groups and computers, LAPS, password policies, delegation by roles, DNS, DHCP and sites.

__Downloads__: 0 | __Repository__: https://jm2k69.github.io/PSGPOTools/

## [LibPhoneNumber.PWSH](https://www.powershellgallery.com/Packages/LibPhoneNumber.PWSH/0.0.3) | 0.0.3

### Published: 12/27/2026 11:42:26 by Craig Chamberlain

Exposes libphonenumber-csharp package itself ported from google's libphonenumber java package. Includes some helper Cmdlets

__Downloads__: 0 | __Repository__: https://github.com/CraigChamberlain/LibPhoneNumber.PWSH

## [JobSweep](https://www.powershellgallery.com/Packages/JobSweep/2.0.1) | 2.0.1

### Published: 12/27/2026 09:47:11 by Riff Millar

Reads the public job boards employers run themselves (Greenhouse, Lever, Workday, iCIMS, Ashby, SmartRecruiters, Oracle, Taleo and more), screens the postings against your own title, location, pay, degree, clearance and travel rules, and reports only the ones you have not seen before. Also finds employers near you and the job boards they use. Start with Initialize-JobSweep.

__Downloads__: 0 | __Repository__: https://github.com/riffmillar-itadmin/jobsweep

## [PSKeepAChangelogTools](https://www.powershellgallery.com/Packages/PSKeepAChangelogTools/0.3.0) | 0.3.0

### Published: 12/27/2026 08:27:51 by Takatoshi Kuriyama

A PowerShell module for parsing, validating, and synchronizing Keep a Changelog style changelogs.

__Downloads__: 195 | __Repository__: https://github.com/krymtkts/PSKeepAChangelogTools

## [MSCKite.Azure.Platform](https://www.powershellgallery.com/Packages/MSCKite.Azure.Platform/8.1.0) | 8.1.0

### Published: 12/27/2026 08:25:38 by Martin Swinkels

Lightweight automation for Azure platform engineering, developer enablement, and cloud operations.

__Downloads__: 0 | __Repository__: https://github.com/msckite/az-platform-kite

## [autographps](https://www.powershellgallery.com/Packages/autographps/0.46.0) | 0.46.0

### Published: 12/27/2026 07:27:02 by Adam Edwards

The friendly, scriptable Graph Explorer CLI for automating the Microsoft Graph

__Downloads__: 9,643 | __Repository__: https://github.com/adamedx/autographps

## [autographps-sdk](https://www.powershellgallery.com/Packages/autographps-sdk/0.34.0) | 0.34.0

### Published: 12/27/2026 06:10:30 by Adam Edwards

PowerShell SDK for Microsoft Graph automation

__Downloads__: 19,153 | __Repository__: https://github.com/adamedx/autographps-sdk

## [Nitpick](https://www.powershellgallery.com/Packages/Nitpick/0.0.3) | 0.0.3

### Published: 12/27/2026 05:22:42 by Riverheart

A module for performing static code analysis and linting in PowerShell.

__Downloads__: 0 | __Repository__: https://github.com/RiverHeart/PowershellStuff/tree/main/src/modules/Nitpick

## [PSychic](https://www.powershellgallery.com/Packages/PSychic/0.1.0) | 0.1.0

### Published: 12/27/2026 02:18:29 by Marcus Markiewicz

Read-only previews at the PowerShell prompt.

__Downloads__: 0 | __Repository__: https://github.com/supermem613/psychic

## [Deck](https://www.powershellgallery.com/Packages/Deck/2026.12.270134) | 2026.12.270134

### Published: 12/27/2026 01:34:54 by Jake Hildreth

Deck makes terminal presentations easy!

__Downloads__: 416 | __Repository__: 

## [ToolFault](https://www.powershellgallery.com/Packages/ToolFault/0.3.2) | 0.3.2

### Published: 12/26/2026 23:40:33 by Jeffrey Snover

PowerShell module (Windows PowerShell 5.1 and PowerShell 7) that treats a missing command as a page fault: resolves a catalog or index recipe, prompts for consent, installs dependencies and the tool, refreshes PATH, verifies the binary, and resumes execution.

__Downloads__: 0 | __Repository__: 

## [OZOLogger](https://www.powershellgallery.com/Packages/OZOLogger/1.2.2) | 1.2.2

### Published: 12/26/2026 22:40:20 by Andy Lievertz <alievertz@onezeroone.dev>

Provides a simple way to log to the Windows Event Log from PowerShell scripts.

__Downloads__: 156 | __Repository__: https://github.com/onezeroone-dev/OZOLogger-PowerShell-Module

## [PSCertHelper](https://www.powershellgallery.com/Packages/PSCertHelper/1.0.1) | 1.0.1

### Published: 12/26/2026 22:02:07 by Steven Wight

Read-only certificate inspection and renewal guidance for Windows.

__Downloads__: 0 | __Repository__: https://github.com/SWight-UK/PSCertHelper

## [WoL](https://www.powershellgallery.com/Packages/WoL/26.3.36) | 26.3.36

### Published: 12/26/2026 21:46:50 by Lenzeff (https://github.com/lenzeff)

Wake-on-LAN module: sends magic packets to wake a sleeping device over the network.

__Downloads__: 0 | __Repository__: https://github.com/lenzeff/WoL-PowerShell

## [ProjectSteward.Build](https://www.powershellgallery.com/Packages/ProjectSteward.Build/1.0.31) | 1.0.31

### Published: 12/26/2026 21:36:39 by rupus56

The shared build, commit checks and CI steps for projects made from the ProjectSteward template: InvokeBuild tasks for PowerShell and .NET, gitleaks rules and scans, and Office and PDF metadata checks.

__Downloads__: 0 | __Repository__: 

## [ChocoLogParse](https://www.powershellgallery.com/Packages/ChocoLogParse/1.1.1) | 1.1.1

### Published: 12/26/2026 21:09:00 by Gilbert Sanchez

Parses Chocolatey logs into easy to use objects.

__Downloads__: 1,608 | __Repository__: https://github.com/HeyItsGilbert/ChocoLogParse/

## [ClipOut](https://www.powershellgallery.com/Packages/ClipOut/0.7.0) | 0.7.0

### Published: 12/26/2026 19:29:05 by Arth

Copies the output of the last command (or of the whole session) to the clipboard without running anything again. Type cot, or press Alt+C. Formerly ClipLast.

__Downloads__: 0 | __Repository__: https://github.com/4i8/ClipOut

## [SchoolLab](https://www.powershellgallery.com/Packages/SchoolLab/2.0.0) | 2.0.0

### Published: 12/26/2026 17:46:26 by tarqez

A PowerShell module for managing Windows 10 and 11 computer labs on a local network (LAN) from a single admin workstation, with no Active Directory required.

Key Features:
- Manage multiple named labs from the CLI
- Power on computers via Wake-on-LAN, restart, shut down, check WinRM connectivity, and sync clocks via NTP
- Create, update, disconnect, and cleanly remove shared local accounts and profiles
- Run ad-hoc PowerShell script blocks or local .ps1 scripts across all lab computers (Invoke-LabCommand / lab)
- Configure a dedicated lab prompt and terminal title (Initialize-LabShell)

__Downloads__: 0 | __Repository__: https://github.com/tarqez/SchoolLab

## [Glaass](https://www.powershellgallery.com/Packages/Glaass/1.0.18153) | 1.0.18153

### Published: 12/26/2026 17:24:23 by Tom Burger

A PowerShell module that helps to interface with Glaass Pro.

__Downloads__: 39 | __Repository__: 

## [XurrentHelpers](https://www.powershellgallery.com/Packages/XurrentHelpers/0.9.0) | 0.9.0

### Published: 12/26/2026 16:21:59 by Ing. Fabian Steiner BSc.

A PowerShell Module by techwork data GmbH containing cmdlets making Xurrent adminstration easier and more efficient

__Downloads__: 57 | __Repository__: https://github.com/fasteiner/Xurrent-Helpers

## [Devdeer.Caf](https://www.powershellgallery.com/Packages/Devdeer.Caf/1.0.1) | 1.0.1

### Published: 12/26/2026 14:59:04 by DEVDEER

This package contains functionality to prepare and manage Microsoft Azure Tenants aligned to Microsoft Cloud Adoption Framework.

__Downloads__: 5,746 | __Repository__: https://docs.devdeer.io/caf/devdeer-caf-overview.html

## [praxo-core-ps](https://www.powershellgallery.com/Packages/praxo-core-ps/0.20.0) | 0.20.0

### Published: 12/26/2026 14:13:45 by AxisVela

PRAXO-CORE (praxocore) for PowerShell is an embeddable, policy-governed agent execution
kernel for PowerShell 7.4+ on .NET 8. It wraps the C# PRAXO-CORE agent loop.

Features:
  - Native PowerShell cmdlets for the agent loop, tools, sessions, and options.
  - Policy hooks, explicit tool scope, final-argument reauthorization, and
    human-in-the-loop approve, edit, reject, and respond decisions.
  - Typed events, memory, checkpoints, context budgets, middleware, JSON Schema,
    and plugin manifests.
  - MCP, OpenTelemetry, retriever, delegation, and KELIVELA sandbox helpers over the C# Core.
  - Public native 0.4.0 governance, portable configuration/MCP, and governed delegation wrappers.
  - Deterministic consumer starter with allow/deny checks.

Install:
  Install-Module praxo-core-ps

Quickstart:
  $model = New-PraxoStaticModel -Content 'hello'
  $options = New-PraxoAgentOptions -Model $model
  $agent = New-PraxoAgent -Options $options
  $session = New-PraxoSession -Id 'demo'
  (Invoke-PraxoAgent -Agent $agent -Session $session -Prompt 'hello').Output

Starter (allow/deny):
  https://github.com/axisvela/praxo-core/tree/main/language/powershell/examples/consumer

Examples:
  - consumer: published Core runtime with a deterministic model and allow/deny policy checks.
  - live-model: OpenAI-compatible adapter wired through PRAXO_BASE_URL with a get_time tool.
  - structured-output: JSON Schema validation with a deterministic valid/invalid check.
  - mcp: transport-neutral MCP client boundary over a caller-owned transport.
  - representative-chain: deterministic MCP, policy, delegation, OTel/Harmovela, and edited-denial chain.
  - advanced-delegation: application-level governance negative checks for delegated child agents.
  - service: transport-neutral request handler with health, principal, and run cases.
  - provider-fallback: fallback model after a primary failure, with a deterministic check.
  - event-sink: lifecycle and tool events through sink composition and filtering.
  - streaming: delta reconstruction with a deterministic check.
  - checkpoint: application-owned checkpoint storage with allowlisted payload encoding.
  - session-checkpoint: multi-turn history save, reload, and continue.
  - retry: retry transient failures with bounded attempts and a deterministic check.
  - identity-policy: bind a trusted principal to policy and reject effects before execution.
  - hitl: approve a write, then edit it to a denied value and verify reauthorization stops the effect.
  Examples source: https://github.com/axisvela/praxo-core/tree/main/language/powershell/examples

Scenario tutorials:
  - Windows diagnostics: read-only service and disk checks, native PowerShell commands, scoped tools, and a structured report.
    https://github.com/axisvela/praxo-core/tree/main/language/powershell/Tutorial/windows-diagnostics
  - FinOps review: bounded cloud cost review that selects the highest-cost underused resource and drafts a review-only action; no cloud API or termination.
    https://github.com/axisvela/praxo-core/tree/main/language/powershell/Tutorial/finops-review

Reference applications:
  - No accepted end-to-end reference application yet.
    Candidate goals: https://axisvela.github.io/praxo-core/project/roadmap/#reference-application-portfolio

Community:
  https://github.com/axisvela/praxo-core/discussions
  https://x.com/axisvela
  https://www.linkedin.com/company/axisvela/

Limits:
  - Not a hosted model, identity provider, workflow engine, or production
    sandbox.
  - Checkpoints are recovery hints, not transactions; no exactly-once effects.
  - Provider credentials, retries, and durable state remain application-owned.
  - The module shares the C# Core; it is not a separate agent-loop runtime.

Documentation:
  https://axisvela.github.io/praxo-core/languages/powershell/

Source and license (MIT):
  https://github.com/axisvela/praxo-core

__Downloads__: 0 | __Repository__: https://github.com/axisvela/praxo-core

## [ITOpsKit](https://www.powershellgallery.com/Packages/ITOpsKit/1.0.4) | 1.0.4

### Published: 12/26/2026 12:24:10 by Ahmed Samir

Three read-only Windows checks a support engineer runs first: a machine health snapshot, an event log digest grouped by source, and a pending-reboot test that says which check proved it. No writes, no dependencies, no telemetry. This is the free part of the ITOpsKit packs. The full Windows Maintenance, Active Directory and File Server Access Audit packs are at https://samirwave838.gumroad.com

__Downloads__: 0 | __Repository__: https://samirwave838.gumroad.com/

## [DastaExcelInspector](https://www.powershellgallery.com/Packages/DastaExcelInspector/0.1.0) | 0.1.0

### Published: 12/26/2026 12:21:53 by DASTA GmbH

Check local XLSX exports for hidden sheets, columns, rows and cell notes. Returns per-file counts and incomplete checks. Requires Python 3.10+ and dasta-excel-inspector 0.1.0.

__Downloads__: 0 | __Repository__: https://www.dasta-gmbh.de/en/insights/excel-inspector/#powershell

## [TheColdWorld.PowerShell.Wslc](https://www.powershellgallery.com/Packages/TheColdWorld.PowerShell.Wslc/1.0.0) | 1.0.0

### Published: 12/26/2026 09:37:07 by TheColdWorld

PowerShell-style session, image, and container commands around the WSLC SDK (Microsoft.WSL.Containers).

__Downloads__: 0 | __Repository__: https://github.com/TheColdWorld/TheColdWorld.PowerShell.Wslc

## [TechToolbox](https://www.powershellgallery.com/Packages/TechToolbox/3.6.1) | 3.6.1

### Published: 12/26/2026 07:33:26 by Dan Damit

A technician-grade toolbox for automation, diagnostics, and enterprise workflows. Invoke-TechAgent now supports OpenAI API key usage for cloud-based inference, allowing operators to leverage the TechAgent workflows without local inference requirements. First time users should start with Get-TechToolboxConfig and Get-ToolboxHelp.

__Downloads__: 173 | __Repository__: https://github.com/dan-damit/TechToolbox

## [PowerShellUniversal.Component.Gantt.Demo](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Gantt.Demo/0.1.0) | 0.1.0

### Published: 12/26/2026 06:38:13 by eizedev

Showcase app for PowerShellUniversal.Component.Gantt (docs: https://powershell-universal-components.eize.dev/gantt/demo/): a change in days, a server migration to edit, a rollout in rings and a roadmap, all with generated data.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/gantt/demo/

## [PowerShellUniversal.Component.Gantt](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Gantt/0.1.0) | 0.1.0

### Published: 12/26/2026 06:33:13 by eizedev

A Gantt chart and roadmap for PowerShell Universal apps (docs: https://powershell-universal-components.eize.dev/gantt/): tasks, milestones and dependencies from SQL, REST or PowerShell, with a detail panel, search, export and editing that reports to PowerShell.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/gantt/

## [DscResource.Authoring](https://www.powershellgallery.com/Packages/DscResource.Authoring/0.3.0) | 0.3.0

### Published: 12/26/2026 02:26:47 by dsccommunity

DSC resources authoring module aimed for Microsoft DSC and PowerShell DSC community.

__Downloads__: 29 | __Repository__: 

## [MaesterCloud](https://www.powershellgallery.com/Packages/MaesterCloud/0.2.64) | 0.2.64

### Published: 12/26/2026 00:42:07 by Maester Cloud Team

Deploys and configures Maester Cloud self-hosted, and sends Maester reports to it.

__Downloads__: 0 | __Repository__: https://maester.cloud/

## [DataAgent](https://www.powershellgallery.com/Packages/DataAgent/0.13.1) | 0.13.1

### Published: 12/25/2026 22:53:52 by Roy Ashbrook

Run a configured source, formatter, and destination using existing PowerShell tools.

__Downloads__: 0 | __Repository__: https://github.com/royashbrook/DataAgent

## [Jax](https://www.powershellgallery.com/Packages/Jax/0.1.29) | 0.1.29

### Published: 12/25/2026 21:46:40 by Sergey Novikov <sergey@novik.fr>

Repository-independent PowerShell task and environment runner.

__Downloads__: 0 | __Repository__: https://github.com/serrnovik/jax

## [PwshLocalFoundry](https://www.powershellgallery.com/Packages/PwshLocalFoundry/0.3.0) | 0.3.0

### Published: 12/25/2026 21:19:00 by Olivier Miossec

PowerShell module to interact with Azure AI Foundry local CLI and SDK

__Downloads__: 0 | __Repository__: https://github.com/omiossec/pwsh-foundry

## [PSParseHTML](https://www.powershellgallery.com/Packages/PSParseHTML/4.0.1) | 4.0.1

### Published: 12/25/2026 20:15:41 by Przemyslaw Klys

Module that allows to manipulate, parse, format and optimize HTML, JavaScript and CSS

__Downloads__: 244,953 | __Repository__: https://github.com/EvotecIT/HtmlTinkerX

## [PwshAzureFoundry](https://www.powershellgallery.com/Packages/PwshAzureFoundry/0.2.0) | 0.2.0

### Published: 12/25/2026 18:57:34 by Olivier Miossec

Call, list, deploy and locate models on an Azure AI Foundry resource from PowerShell.

__Downloads__: 0 | __Repository__: https://github.com/omiossec/pwsh-azurefoundry

## [PowerShellUniversal.Component.Tour.Demo](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Tour.Demo/0.1.0) | 0.1.0

### Published: 12/25/2026 18:57:01 by eizedev

Showcase app for PowerShellUniversal.Component.Tour (docs: https://powershell-universal-components.eize.dev/tour/demo/): a machine portal that explains itself with a tour, a guided first order, hints and a checklist, all with invented data.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/tour/demo/

## [PowerShellUniversal.Component.Tour](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Tour/0.1.0) | 0.1.0

### Published: 12/25/2026 18:51:44 by eizedev

Guided tours for PowerShell Universal apps (docs: https://powershell-universal-components.eize.dev/tour/): steps that explain the page or wait until the reader did them, highlights, hints and a checklist of first steps.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/tour/

## [PSPreworkout](https://www.powershellgallery.com/Packages/PSPreworkout/3.0.0) | 3.0.0

### Published: 12/25/2026 18:09:24 by Sam Erde

A special mix of tools to help jump start your PowerShell session!

__Downloads__: 1,610 | __Repository__: https://github.com/SamErde/PSPreworkout

## [PSDataRepository](https://www.powershellgallery.com/Packages/PSDataRepository/0.10.0) | 0.10.0

### Published: 12/25/2026 16:30:56 by Ondrej Kracmar

A PowerShell module for working with data repositories (FileSystem, AzureBlob, AzureQueue, AzureKeyVault, etc.) in a session-based approach.

__Downloads__: 105 | __Repository__: https://github.com/ondrejkracmar/PSDataRepository

## [M365-Assess](https://www.powershellgallery.com/Packages/M365-Assess/3.3.1) | 3.3.1

### Published: 12/25/2026 14:08:18 by Galvnyz

Read-only security checks for Microsoft 365. Run M365 Assess in PowerShell to generate an offline HTML report with evidence, compliance mappings and prioritized fixes.

__Downloads__: 1,220 | __Repository__: https://galvnyz.com/tools/m365-assess

## [PSDataRepository.Formatters.Mermaid](https://www.powershellgallery.com/Packages/PSDataRepository.Formatters.Mermaid/1.0.2) | 1.0.2

### Published: 12/25/2026 11:21:56 by i-System

Mermaid (.mmd) class-diagram formatter extension for the PSDataRepository PowerShell module. Delivery package: install it, then run Install-PSDataRepositoryExtension -FromModule PSDataRepository.Formatters.Mermaid.

__Downloads__: 0 | __Repository__: https://github.com/ondrejkracmar/PSDataRepository

## [EdtWorktree](https://www.powershellgallery.com/Packages/EdtWorktree/5.0.0) | 5.0.0

### Published: 12/25/2026 11:13:43 by Balter

Управление рабочими областями 1C:EDT для git worktree: прогрев эталона, клонирование, синхронизация, запуск IDE.

__Downloads__: 0 | __Repository__: https://github.com/gidragir/edt-worktree

## [PSDataRepository.Providers.MongoDB](https://www.powershellgallery.com/Packages/PSDataRepository.Providers.MongoDB/1.1.0) | 1.1.0

### Published: 12/25/2026 11:10:07 by i-System

MongoDB collection storage provider extension for the PSDataRepository PowerShell module. Delivery package: install it, then run Install-PSDataRepositoryExtension -FromModule PSDataRepository.Providers.MongoDB.

__Downloads__: 0 | __Repository__: https://github.com/ondrejkracmar/PSDataRepository

## [SnapshotVM](https://www.powershellgallery.com/Packages/SnapshotVM/1.0.1) | 1.0.1

### Published: 12/25/2026 10:09:03 by Abdoulaye Ndao

Snapshot every disk (OS and data) of an Azure VM in a few steps, from a window or the console. Finds the VM in every visible subscription with Azure Resource Graph, names each snapshot consistently, copies and computes tags from configurable rules, disables network access by default, asks for confirmation and writes a CSV report. Supports -WhatIf. Not a backup solution: for scheduled or multi-disk consistent backups, use Azure Backup or VM restore points.

__Downloads__: 0 | __Repository__: https://github.com/abdoulayendao007/azure-vm-snapshot

## [PSDataRepository.Formatters.Xlsx](https://www.powershellgallery.com/Packages/PSDataRepository.Formatters.Xlsx/1.1.2) | 1.1.2

### Published: 12/25/2026 09:08:11 by i-System

Microsoft Excel (.xlsx) formatter extension for the PSDataRepository PowerShell module. Delivery package: install it, then run Install-PSDataRepositoryExtension -FromModule PSDataRepository.Formatters.Xlsx.

__Downloads__: 0 | __Repository__: https://github.com/ondrejkracmar/PSDataRepository

## [PSDataRepository.Formatters.Markdown](https://www.powershellgallery.com/Packages/PSDataRepository.Formatters.Markdown/1.0.2) | 1.0.2

### Published: 12/25/2026 09:07:14 by i-System

GitHub-Flavored Markdown (.md) table formatter extension for the PSDataRepository PowerShell module. Delivery package: install it, then run Install-PSDataRepositoryExtension -FromModule PSDataRepository.Formatters.Markdown.

__Downloads__: 0 | __Repository__: https://github.com/ondrejkracmar/PSDataRepository

## [PSJobCanAttendance](https://www.powershellgallery.com/Packages/PSJobCanAttendance/1.4.0) | 1.4.0

### Published: 12/25/2026 07:46:50 by Takatoshi Kuriyama

Simple automation for JobCan Attendance.

__Downloads__: 136 | __Repository__: https://github.com/krymtkts/PSJobCanAttendance

## [LibreDevOpsHelpers](https://www.powershellgallery.com/Packages/LibreDevOpsHelpers/3.9.0) | 3.9.0

### Published: 12/25/2026 07:01:16 by Craig Thacker

Enterprise grade PowerShell helpers for Azure, Terraform, Microsoft Graph, and DevOps tooling. All commands use the Ldo prefix.

__Downloads__: 678 | __Repository__: https://github.com/libre-devops/powershell-helpers

## [OSDCloudBoot](https://www.powershellgallery.com/Packages/OSDCloudBoot/26.12.25.1) | 26.12.25.1

### Published: 12/25/2026 06:41:32 by David Segura

Build your OSDCloud WinPE boot images, ISOs, and USB drives with a few clicks instead of a pile of DISM commands.
Point and click to add drivers, apps, PowerShell modules, and OSDCloud WinPE profiles, then let it do the heavy lifting.
Builds amd64 and arm64, and is ready for the Windows UEFI CA 2023 Secure Boot certificate change.
Just bring PowerShell 7.4-7.6 and the Windows ADK with the WinPE add-on.
https://www.recastsoftware.com/

__Downloads__: 0 | __Repository__: https://github.com/OSDeploy/RecastOSDCloudBoot

## [OSDCloud](https://www.powershellgallery.com/Packages/OSDCloud/26.12.25.1) | 26.12.25.1

### Published: 12/25/2026 06:41:25 by David Segura

Recast OSDCloud PowerShell module for Windows deployment automation.
Provides guided and command-line deployment workflows, operating system and driver catalogs,
device information, and WinpeStartup automation for Windows PE.
Supports Windows 11 26H2 deployments on amd64 and arm64 devices.

__Downloads__: 117,370 | __Repository__: https://github.com/RecastSoftware/RecastOSDCloud

## [PowerShellUniversal.Component.Media.Demo](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Media.Demo/0.1.0) | 0.1.0

### Published: 12/25/2026 02:02:19 by eizedev

Showcase app for PowerShellUniversal.Component.Media (docs: https://powershell-universal-components.eize.dev/media/demo/): key figures, carousels, galleries, before and after, and a video, all with drawings that come with the module.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/media/demo/

## [PowerShellUniversal.Component.Media](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Media/0.1.0) | 0.1.0

### Published: 12/25/2026 01:55:13 by eizedev

Carousels, galleries, videos and key figures for PowerShell Universal apps (docs: https://powershell-universal-components.eize.dev/media/): slides of pictures or PSU components, pictures in full size, before and after, a video player, and numbers that roll to their value.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/media/

## [PowerShellUniversal.Component.EventCalendar.Demo](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.EventCalendar.Demo/0.1.2) | 0.1.2

### Published: 12/25/2026 00:27:34 by eizedev

Showcase app for PowerShellUniversal.Component.EventCalendar (docs: https://powershell-universal-components.eize.dev/eventcalendar/demo/): operations with patch windows, changes and backups, a team calendar and room booking, all with generated data.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/eventcalendar/demo/

## [EzPy](https://www.powershellgallery.com/Packages/EzPy/0.1) | 0.1

### Published: 12/24/2026 23:13:04 by James Brundage

Easy Python in PowerShell

__Downloads__: 0 | __Repository__: https://github.com/StartAutomating/EzPy

## [Bsn.SystemManagement](https://www.powershellgallery.com/Packages/Bsn.SystemManagement/0.3.1) | 0.3.1

### Published: 12/24/2026 22:36:34 by BSVN

Cross-platform system management cmdlets that fill the gaps left by the built-in PowerShell modules, starting with Suspend-Computer (sleep/hibernate) as requested in https://github.com/PowerShell/PowerShell/issues/28164.

__Downloads__: 0 | __Repository__: https://github.com/BSVN/Lmt.Commons

## [Bsn.Host](https://www.powershellgallery.com/Packages/Bsn.Host/0.3.1) | 0.3.1

### Published: 12/24/2026 22:36:29 by BSVN

Interactive terminal session recording for PowerShell hosts: records commands - including full-screen TUI applications - to replayable asciicast v2 files, with in-console playback, text transcript and structured audit log export (NDJSON, RFC 5424 syslog, Splunk HEC) and optional video rendering.

__Downloads__: 0 | __Repository__: https://github.com/BSVN/Lmt.Commons

## [Bsn.Core](https://www.powershellgallery.com/Packages/Bsn.Core/0.2.0) | 0.2.0

### Published: 12/24/2026 22:36:24 by BSVN

Get-Help in a chosen UI culture: wraps the native Get-Help cmdlet and adds -UICulture to show the help a module or script ships for another language.

__Downloads__: 0 | __Repository__: https://github.com/BSVN/Lmt.Commons

## [PowerShellUniversal.Component.Pivot](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Pivot/0.20.0) | 0.20.0

### Published: 12/24/2026 22:14:48 by eizedev

Pivot report builder for PowerShell Universal apps (docs: https://powershell-universal-components.eize.dev/pivot/): readers drag fields into rows, columns, values and filters and get a table or a chart, with date grouping, drill-down to the source rows, templates, undo, Excel, CSV, PNG, SVG and HTML export and the reader's own CSV, JSON and Excel files read in the browser; light and dark theme, English and German, fed straight from SQL DataTables, REST results and PowerShell objects.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/pivot/

## [Office365-Scoutnet-synk](https://www.powershellgallery.com/Packages/Office365-Scoutnet-synk/3.3.1) | 3.3.1

### Published: 12/24/2026 20:47:22 by Karl Thorén <karl.thoren@scouterna.se>

Funktioner för att synkronisera Scoutnet med Microsoft 365.

För mer information, se dokumentationen: https://github.com/Scouterna/Office365-Scoutnet-synk/wiki

Uppgradering från tidigare versioner: https://github.com/Scouterna/Office365-Scoutnet-synk/wiki/Ny-version

__Downloads__: 495 | __Repository__: https://github.com/Scouterna/Office365-Scoutnet-synk

## [SqlServerCveReport](https://www.powershellgallery.com/Packages/SqlServerCveReport/1.0.1) | 1.0.1

### Published: 12/24/2026 19:19:25 by Louis Tochon

Classifies the SQL Server CVEs of a Patch Tuesday by Microsoft's Exploitability Index and writes an offline HTML report, a CSV and a log.

__Downloads__: 0 | __Repository__: https://github.com/Ltochon/sqlserver-CVE-report

## [IPv4Toolbox](https://www.powershellgallery.com/Packages/IPv4Toolbox/0.10.0) | 0.10.0

### Published: 12/24/2026 17:09:24 by Robert M. Toups Jr.

Module to assist in the manipulation of IPv4 Addresses and Subnets.

__Downloads__: 33,804 | __Repository__: https://github.com/roberttoups/IPv4Toolbox

## [HyperShell](https://www.powershellgallery.com/Packages/HyperShell/0.1.4.1) | 0.1.4.1

### Published: 12/24/2026 17:02:47 by SoftIron

HyperShell

__Downloads__: 51 | __Repository__: 

*Updated: Tuesday, 29 December 2026 04:03:09 UTC*
