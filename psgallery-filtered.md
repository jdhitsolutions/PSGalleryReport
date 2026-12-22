# Latest from the PowerShell Gallery Filtered
![PS](images/powershell-emoji.png)

These are the latest 250 modules published to the [PowerShell Gallery](https://powershellgallery.org). Azure and AWS modules published by Microsoft and Amazon have been __excluded__ from this report. The newest modules are listed first. Use `Import-Module` to install them or check the online repository for more information.

## [EmpowSec](https://www.powershellgallery.com/Packages/EmpowSec/0.1.1) | 0.1.1

### Published: 12/22/2026 17:07:11 by empowsec Corporation

Cmdlets for the empowsec Partner API and Company API: manage client companies, seats and users, import users in bulk, pull training, phishing, risk score and mail-security governance reports, manage SIEM connectors and download evidence exports. For IT administrators and MSPs. Works on Windows PowerShell 5.1 and PowerShell 7 on Windows, Linux and macOS.

__Downloads__: 0 | __Repository__: https://github.com/empowsec/empowsec-powershell

## [RDAP](https://www.powershellgallery.com/Packages/RDAP/1.1.0) | 1.1.0

### Published: 12/22/2026 17:00:51 by P6g9YHK6

PowerShell module for RDAP lookups, the modern replacement for whois: domains, IP addresses and AS numbers.

__Downloads__: 0 | __Repository__: https://github.com/P6g9YHK6/rdap-ps

## [macss-devops](https://www.powershellgallery.com/Packages/macss-devops/10.1.0) | 10.1.0

### Published: 12/22/2026 16:58:30 by ccisne.dev

Automation and deployment toolkit for DevOps workflows across Flutter, Node.js, Dart, SQL Server, PostgreSQL, Cloud Run, and repository governance.

__Downloads__: 74 | __Repository__: https://github.com/ccisnedev/PSDevOps

## [PsBash](https://www.powershellgallery.com/Packages/PsBash/0.15.13) | 0.15.13

### Published: 12/22/2026 16:56:22 by Andy Brummer

Real bash commands for PowerShell with typed objects. 76 commands (ls, grep, sort, awk, sed, jq, find, ps, du, tar, etc.) that accept real bash flags and return structured PowerShell objects while producing identical text output. Pipeline bridge pattern preserves typed objects through grep, sort, head, tail.

__Downloads__: 759 | __Repository__: https://github.com/standardbeagle/ps-bash

## [DA.Library](https://www.powershellgallery.com/Packages/DA.Library/0.0.13) | 0.0.13

### Published: 12/22/2026 16:41:40 by Michael S. Clark

Wrapper and utility library for app and API endpoints for Dundee and Angus College Azure App Services

__Downloads__: 0 | __Repository__: 

## [Compex.NewRelic](https://www.powershellgallery.com/Packages/Compex.NewRelic/2.8.0) | 2.8.0

### Published: 12/22/2026 16:28:20 by Mark Studer and Shaun Titus

Module for working with NewRelic

__Downloads__: 6,251 | __Repository__: https://bitbucket.org/compexlegal/newrelic.ps/src/

## [PSWriteOffice](https://www.powershellgallery.com/Packages/PSWriteOffice/4.0.1) | 4.0.1

### Published: 12/22/2026 15:50:36 by Przemyslaw Klys

PowerShell document automation for Office, PDF, Project, Access, EPUB, iWork, OneNote, Jupyter notebooks, OpenDocument, email, and text formats. Create, edit, inspect, and convert through OfficeIMO without Microsoft Office installed.

__Downloads__: 158,661 | __Repository__: https://github.com/EvotecIT/OfficeIMO

## [GenXdev.PWA](https://www.powershellgallery.com/Packages/GenXdev.PWA/3.43.0) | 3.43.0

### Published: 12/22/2026 15:07:26 by genXdev

A PowerShell module for creating Progressive Web Applications.

__Downloads__: 0 | __Repository__: https://powershell.genxdev.net/#GenXdev.PWA

## [GenXdev](https://www.powershellgallery.com/Packages/GenXdev/3.43.0) | 3.43.0

### Published: 12/22/2026 15:05:58 by genXdev

An all-in-one PowerShell toolkit combining AI, browser automation, media control, databases, and Windows utilities into one module.

__Downloads__: 883 | __Repository__: https://powershell.genxdev.net/#GenXdev

## [MergeHashtable](https://www.powershellgallery.com/Packages/MergeHashtable/0.4.0) | 0.4.0

### Published: 12/22/2026 14:24:10 by florian.von.bracht@apteco.de

Apteco PS Modules - PowerShell merge Hashtable

SUPERSEDED: Merge-Hashtable is now part of the module MergePSCustomObject (0.4.0 and later).
This module contains no code anymore and only installs/imports MergePSCustomObject, so existing
scripts that install or import MergeHashtable keep working. For new scripts use MergePSCustomObject directly.

This module merges two hashtables into one. It is able to handle nested structures like hashtables, arrays and PSCustomObjects. Please see the examples below.

Just use

```PowerShell
$left = [hashtable]@{
    "firstname" = "Florian"
    "lastname" = "Friedrichs"
    "address" = [hashtable]@{
        "Street" = "Kaiserstraße 35"
    }
    "tags" = [Array]@("nice","company")
    "product" = [PSCustomObject]@{
        "name" = "Orbit"
        "owner" = "Apteco Ltd."
    }
}

$right = [hashtable]@{
    "lastname" = "von Bracht"
    "Street" = "Schaumainkai 87"
    "address" = [hashtable]@{
        "Street" = "Schaumainkai 87"
        "Postcode" = 60596
    }
    "tags" = [Array]@("wow")
    "product" = [PSCustomObject]@{
        "sprint" = 106
    }
}


Merge-Hashtable -Left $left -right $right -AddKeysFromRight -MergeArrays -MergePSCustomObjects -MergeHashtables

```

to merge two nested hashtables into one where the "right" will overwrite existing values from "left".

__Downloads__: 485 | __Repository__: https://github.com/Apteco/AptecoPSModules/tree/main/MergeHashtable

## [MergePSCustomObject](https://www.powershellgallery.com/Packages/MergePSCustomObject/0.4.0) | 0.4.0

### Published: 12/22/2026 14:22:53 by florian.von.bracht@apteco.de

Apteco PS Modules - PowerShell merge PSCustomObject

This module merges two PSCustomObjects (Merge-PSCustomObject) or two hashtables (Merge-Hashtable) into one. It is able to handle nested structures like hashtables, arrays and PSCustomObjects. Please see the examples below.

Just use

```PowerShell
$left = [PSCustomObject]@{
    "firstname" = "Florian"
    "lastname" = "Friedrichs"
    "address" = [hashtable]@{
        "Street" = "Kaiserstraße 35"
    }
    "tags" = [Array]@("nice","company")
    "product" = [PSCustomObject]@{
        "name" = "Orbit"
        "owner" = "Apteco Ltd."
    }
}

$right = [PSCustomObject]@{
    "lastname" = "von Bracht"
    "Street" = "Schaumainkai 87"
    "address" = [hashtable]@{
        "Street" = "Schaumainkai 87"
        "Postcode" = 60596
    }
    "tags" = [Array]@("wow")
    "product" = [PSCustomObject]@{
        "sprint" = 106
    }
}

Merge-PSCustomObject -Left $left -right $right -AddPropertiesFromRight -MergeArrays -MergePSCustomObjects -MergeHashtables

```

to merge two nested PSCustomObjects into one where the "right" will overwrite existing values from "left".

__Downloads__: 238 | __Repository__: https://github.com/Apteco/AptecoPSModules/tree/main/MergePSCustomObject

## [PSNotify](https://www.powershellgallery.com/Packages/PSNotify/0.4.1) | 0.4.1

### Published: 12/22/2026 13:48:51 by florian.von.bracht@apteco.de

Apteco PS Modules - PowerShell Notify

This module allows you to trigger messages via email, Telegram, Slack, Teams, generic webhooks
and a local Mock channel for testing. You can use the channels separated from each other or
combined as a group, when you want to inform via multiple different channels.

Have a look at the GitHub repository for more information: https://github.com/Apteco/AptecoPSModules/tree/main/PSNotify

__Downloads__: 234 | __Repository__: https://github.com/Apteco/AptecoPSModules/tree/main/PSNotify

## [EDCA](https://www.powershellgallery.com/Packages/EDCA/1.0.4.0) | 1.0.4.0

### Published: 12/22/2026 13:38:45 by Michel de Rooij

Exchange Deployment & Compliance Assessment — collects configuration data from Exchange 2016, Exchange 2019, and Exchange SE, evaluates against best-practice and compliance controls, and produces an interactive HTML report.

__Downloads__: 80 | __Repository__: https://github.com/michelderooij/EDCA

## [RelaxedIT.Update](https://www.powershellgallery.com/Packages/RelaxedIT.Update/0.1.13) | 0.1.13

### Published: 12/22/2026 13:33:08 by Josef Lahmer

relaxed IT Update

__Downloads__: 1,763 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.ConsoleMenu](https://www.powershellgallery.com/Packages/RelaxedIT.ConsoleMenu/0.1.13) | 0.1.13

### Published: 12/22/2026 13:33:02 by Josef Lahmer

Cursor console menu with gray selection line, hotkeys and semantic RelaxedNight colors. Fallback to text prompt when redirected or NO_COLOR.

__Downloads__: 0 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.Search](https://www.powershellgallery.com/Packages/RelaxedIT.Search/0.1.13) | 0.1.13

### Published: 12/22/2026 13:32:58 by Josef Lahmer

relaxed IT Search: local scripted search (Markdown brain, big CSV exports, PowerShell commands) that returns only the relevant hits, so an LLM context stays small. No AI, runs offline.

__Downloads__: 0 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.EnergySaver](https://www.powershellgallery.com/Packages/RelaxedIT.EnergySaver/0.1.13) | 0.1.13

### Published: 12/22/2026 13:32:53 by Josef Lahmer

relaxed IT EnergySaver

__Downloads__: 1,756 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.3rdParty](https://www.powershellgallery.com/Packages/RelaxedIT.3rdParty/0.1.13) | 0.1.13

### Published: 12/22/2026 13:32:47 by Josef Lahmer

relaxed IT 3rdParty

__Downloads__: 1,333 | __Repository__: 

## [RelaxedIT.AzLog](https://www.powershellgallery.com/Packages/RelaxedIT.AzLog/0.1.13) | 0.1.13

### Published: 12/22/2026 13:32:41 by Josef Lahmer

RelaxedIT AzLog - Azure Data Tables Logging

__Downloads__: 1,508 | __Repository__: 

## [RelaxedIT.Tools](https://www.powershellgallery.com/Packages/RelaxedIT.Tools/0.1.13) | 0.1.13

### Published: 12/22/2026 13:32:35 by Josef Lahmer

relaxed IT Tools

__Downloads__: 1,548 | __Repository__: 

## [RelaxedIT](https://www.powershellgallery.com/Packages/RelaxedIT/0.1.13) | 0.1.13

### Published: 12/22/2026 13:32:29 by Josef Lahmer

relaxed IT client management scripts

__Downloads__: 3,245 | __Repository__: https://github.com/josy1024/RelaxedIT

## [MSCKite.Azure.Platform](https://www.powershellgallery.com/Packages/MSCKite.Azure.Platform/8.0.0) | 8.0.0

### Published: 12/22/2026 13:31:13 by Martin Swinkels

Lightweight automation for Azure platform engineering, developer enablement, and cloud operations.

__Downloads__: 0 | __Repository__: https://github.com/msckite/az-platform-kite

## [PSPing](https://www.powershellgallery.com/Packages/PSPing/0.0.1.0) | 0.0.1.0

### Published: 12/22/2026 13:08:30 by Matthew Dowst

PSPing is a PowerShell module that provides tools for network diagnostics and performance testing, including ping, traceroute, and DNS lookup functionality.

__Downloads__: 0 | __Repository__: https://github.com/mdowst/PSPing

## [Fortytwo.Collections.Criteria](https://www.powershellgallery.com/Packages/Fortytwo.Collections.Criteria/2.0.0) | 2.0.0

### Published: 12/22/2026 12:49:08 by Fortytwo

Client for the Fortytwo Galaxy Collections Criteria API, which allows you to create and manage collection criteria for various applications and services.

__Downloads__: 156 | __Repository__: 

## [TcXaeMgmt](https://www.powershellgallery.com/Packages/TcXaeMgmt/7.0.276) | 7.0.276

### Published: 12/22/2026 12:43:44 by Beckhoff

Cmdlets for Twincat ADS and device management for Powershell Core and Windows Powershell

__Downloads__: 61,710 | __Repository__: https://infosys.beckhoff.com/content/1033/tc3_ads_ps_tcxaemgmt/index.html

## [Deck](https://www.powershellgallery.com/Packages/Deck/2026.12.221211) | 2026.12.221211

### Published: 12/22/2026 12:11:31 by Jake Hildreth

Deck makes terminal presentations easy!

__Downloads__: 416 | __Repository__: 

## [PSPublishModule](https://www.powershellgallery.com/Packages/PSPublishModule/3.0.212) | 3.0.212

### Published: 12/22/2026 12:03:54 by Przemyslaw Klys

Build, test, version, sign, and publish PowerShell modules with reusable PowerForge pipelines.

__Downloads__: 17,213 | __Repository__: https://github.com/EvotecIT/PSPublishModule

## [ps12exe](https://www.powershellgallery.com/Packages/ps12exe/0.6.13) | 0.6.13

### Published: 12/22/2026 11:09:03 by steve02081504

better pwsh code 2 exe repo:
- Use `ps12exe a.ps1` to convert `a.ps1` into `a.exe`;
- Use `ps12exeGUI` for a graphical interface that simplifies compilation;
- Use `Set-ps12exeIntegration` to set up the right-click menu, the Agent Skill and the VS Code extension in one go (use `-Skip` to leave any of them out);
- Use `Start-ps12exeWebServer` to launch a web server that allows users to compile scripts online;
- Use `Enter-ps12exeInteract` to enter an interactive mode for compiling scripts without parameters;
- Use `exe21sp` to extract the PowerShell script from a ps12exe-generated executable back into a `.ps1` script.
All commands in this module support the `-help` option for detailed assistance in your language.

__Downloads__: 22,486 | __Repository__: https://github.com/steve02081504/ps12exe

## [AzureCAF](https://www.powershellgallery.com/Packages/AzureCAF/0.13.0) | 0.13.0

### Published: 12/22/2026 11:02:33 by Mark Wragg

A PowerShell module for generating Azure Resource names per the Cloud Adoption Framework naming recommendations

__Downloads__: 0 | __Repository__: https://github.com/markwragg/PowerShell-AzureCAF

## [FortigateManager](https://www.powershellgallery.com/Packages/FortigateManager/3.2.0) | 3.2.0

### Published: 12/22/2026 09:54:44 by Sascha Spiekermann

A module to interact with a Fortinet Manager appliance for Fortigate Firewalls

__Downloads__: 823 | __Repository__: https://github.com/Callidus2000/FortiManager/

## [AdminToolbox](https://www.powershellgallery.com/Packages/AdminToolbox/12.1.0.51) | 12.1.0.51

### Published: 12/22/2026 09:47:22 by Taylor Lee

Master module for a collection of modules. These modules are varied in their tasks. The overall purpose of them being to provide a powerfull Toolset to improve IT Admin workflows.

__Downloads__: 134,695 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox

## [AdminToolbox.SecOps](https://www.powershellgallery.com/Packages/AdminToolbox.SecOps/1.6.0.51) | 1.6.0.51

### Published: 12/22/2026 09:45:59 by Taylor Lee

Functions for Security Operations and Investigations

__Downloads__: 9,998 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.FortiWizard](https://www.powershellgallery.com/Packages/AdminToolbox.FortiWizard/2.23.0.51) | 2.23.0.51

### Published: 12/22/2026 09:45:53 by Taylor Lee

Functions that generate configuration scripts and manage FortiOS.

__Downloads__: 121,521 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.VMWareAutomate](https://www.powershellgallery.com/Packages/AdminToolbox.VMWareAutomate/4.10.0.51) | 4.10.0.51

### Published: 12/22/2026 09:44:41 by Taylor Lee

Functions to Automate Bulk VMWare Tasks

__Downloads__: 130,324 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.Remoting](https://www.powershellgallery.com/Packages/AdminToolbox.Remoting/1.11.0.51) | 1.11.0.51

### Published: 12/22/2026 09:44:33 by Taylor Lee

Functions for remote management and access.

__Downloads__: 129,818 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.Office365](https://www.powershellgallery.com/Packages/AdminToolbox.Office365/5.5.1.45) | 5.5.1.45

### Published: 12/22/2026 09:44:24 by Taylor Lee

Functions for working with Office365 and Azure modules

__Downloads__: 143,651 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.Networking](https://www.powershellgallery.com/Packages/AdminToolbox.Networking/2.25.1.31) | 2.25.1.31

### Published: 12/22/2026 09:44:17 by Taylor Lee

Network Troubleshooting Functions

__Downloads__: 422,586 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.MSGraph](https://www.powershellgallery.com/Packages/AdminToolbox.MSGraph/1.6.0.51) | 1.6.0.51

### Published: 12/22/2026 09:44:09 by Taylor Lee

Microsoft Graph interactive API Functions

__Downloads__: 114,860 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.FileManagement](https://www.powershellgallery.com/Packages/AdminToolbox.FileManagement/1.21.0.34) | 1.21.0.34

### Published: 12/22/2026 09:44:01 by Taylor Lee

File Management Functions

__Downloads__: 163,147 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.FFTools](https://www.powershellgallery.com/Packages/AdminToolbox.FFTools/4.18.0.51) | 4.18.0.51

### Published: 12/22/2026 09:43:53 by Taylor Lee

Expedite simple ffmpeg actions

__Downloads__: 235,988 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.Exchange](https://www.powershellgallery.com/Packages/AdminToolbox.Exchange/1.11.0.51) | 1.11.0.51

### Published: 12/22/2026 09:43:45 by Taylor Lee

Functions for Exchange Management

__Downloads__: 195,060 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.EndpointManagement](https://www.powershellgallery.com/Packages/AdminToolbox.EndpointManagement/4.16.0.51) | 4.16.0.51

### Published: 12/22/2026 09:43:38 by Taylor Lee

Functions for management of endpoints

__Downloads__: 183,440 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.ActiveDirectory](https://www.powershellgallery.com/Packages/AdminToolbox.ActiveDirectory/1.14.0.38) | 1.14.0.38

### Published: 12/22/2026 09:43:29 by Taylor Lee

Functions for Active Directory

__Downloads__: 200,737 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [pscodebeamer](https://www.powershellgallery.com/Packages/pscodebeamer/1.3.8) | 1.3.8

### Published: 12/22/2026 08:50:52 by Krzysztof Brandowski

PSCodeBeamer is a comprehensive PowerShell module for automating and integrating with the Codebeamer ALM platform via its REST API (https://codebeamer.com/cb/wiki/11375767). It enables users to manage projects, trackers, items, users, baselines, and more directly from PowerShell scripts or the command line.

__Downloads__: 144 | __Repository__: 

## [PSSailpoint](https://www.powershellgallery.com/Packages/PSSailpoint/2.1.107) | 2.1.107

### Published: 12/22/2026 08:21:18 by Sailpoint Developer Relations

PSSailpoint - the PowerShell module for IdentityNow

__Downloads__: 28,212 | __Repository__: 

## [PSSailpoint.NERMV2025](https://www.powershellgallery.com/Packages/PSSailpoint.NERMV2025/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:51 by OpenAPI Generator Team

PSSailpoint.NERMV2025 - the PowerShell module for NERM API v2025

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.NERM](https://www.powershellgallery.com/Packages/PSSailpoint.NERM/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:47 by OpenAPI Generator Team

PSSailpoint.NERM - the PowerShell module for NERM API

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.Workflows](https://www.powershellgallery.com/Packages/PSSailpoint.Workflows/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:42 by OpenAPI Generator Team

PSSailpoint.Workflows - the PowerShell module for SailPoint Identity Security API - Workflows

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.WorkReassignment](https://www.powershellgallery.com/Packages/PSSailpoint.WorkReassignment/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:37 by OpenAPI Generator Team

PSSailpoint.WorkReassignment - the PowerShell module for SailPoint Identity Security API - Work Reassignment

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.WorkItems](https://www.powershellgallery.com/Packages/PSSailpoint.WorkItems/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:33 by OpenAPI Generator Team

PSSailpoint.WorkItems - the PowerShell module for SailPoint Identity Security API - Work Items

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.UiPlugins](https://www.powershellgallery.com/Packages/PSSailpoint.UiPlugins/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:29 by OpenAPI Generator Team

PSSailpoint.UiPlugins - the PowerShell module for SailPoint Identity Security API - UI Plugins

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.UiMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.UiMetadata/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:26 by OpenAPI Generator Team

PSSailpoint.UiMetadata - the PowerShell module for SailPoint Identity Security API - UI Metadata

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Triggers](https://www.powershellgallery.com/Packages/PSSailpoint.Triggers/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:22 by OpenAPI Generator Team

PSSailpoint.Triggers - the PowerShell module for SailPoint Identity Security API - Triggers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Transforms](https://www.powershellgallery.com/Packages/PSSailpoint.Transforms/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:18 by OpenAPI Generator Team

PSSailpoint.Transforms - the PowerShell module for SailPoint Identity Security API - Transforms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TenantContext](https://www.powershellgallery.com/Packages/PSSailpoint.TenantContext/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:14 by OpenAPI Generator Team

PSSailpoint.TenantContext - the PowerShell module for SailPoint Identity Security API - Tenant Context

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Tenant](https://www.powershellgallery.com/Packages/PSSailpoint.Tenant/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:10 by OpenAPI Generator Team

PSSailpoint.Tenant - the PowerShell module for SailPoint Identity Security API - Tenant

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TaskManagement](https://www.powershellgallery.com/Packages/PSSailpoint.TaskManagement/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:06 by OpenAPI Generator Team

PSSailpoint.TaskManagement - the PowerShell module for SailPoint Identity Security API - Task Management

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Tags](https://www.powershellgallery.com/Packages/PSSailpoint.Tags/2.1.107) | 2.1.107

### Published: 12/22/2026 08:19:02 by OpenAPI Generator Team

PSSailpoint.Tags - the PowerShell module for SailPoint Identity Security API - Tags

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.TaggedObjects](https://www.powershellgallery.com/Packages/PSSailpoint.TaggedObjects/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:58 by OpenAPI Generator Team

PSSailpoint.TaggedObjects - the PowerShell module for SailPoint Identity Security API - Tagged Objects

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SuggestedEntitlementDescription](https://www.powershellgallery.com/Packages/PSSailpoint.SuggestedEntitlementDescription/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:54 by OpenAPI Generator Team

PSSailpoint.SuggestedEntitlementDescription - the PowerShell module for SailPoint Identity Security API - Suggested Entitlement Description

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SpConfig](https://www.powershellgallery.com/Packages/PSSailpoint.SpConfig/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:50 by OpenAPI Generator Team

PSSailpoint.SpConfig - the PowerShell module for SailPoint Identity Security API - SP-Config

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Sources](https://www.powershellgallery.com/Packages/PSSailpoint.Sources/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:46 by OpenAPI Generator Team

PSSailpoint.Sources - the PowerShell module for SailPoint Identity Security API - Sources

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodViolations](https://www.powershellgallery.com/Packages/PSSailpoint.SodViolations/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:37 by OpenAPI Generator Team

PSSailpoint.SodViolations - the PowerShell module for SailPoint Identity Security API - SOD Violations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.SodPolicies/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:33 by OpenAPI Generator Team

PSSailpoint.SodPolicies - the PowerShell module for SailPoint Identity Security API - SOD Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodControls](https://www.powershellgallery.com/Packages/PSSailpoint.SodControls/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:29 by OpenAPI Generator Team

PSSailpoint.SodControls - the PowerShell module for SailPoint Identity Security API - SOD Controls

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.SimIntegrations](https://www.powershellgallery.com/Packages/PSSailpoint.SimIntegrations/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:25 by OpenAPI Generator Team

PSSailpoint.SimIntegrations - the PowerShell module for SailPoint Identity Security API - SIM Integrations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SharedSignalsFrameworkSsf](https://www.powershellgallery.com/Packages/PSSailpoint.SharedSignalsFrameworkSsf/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:21 by OpenAPI Generator Team

PSSailpoint.SharedSignalsFrameworkSsf - the PowerShell module for SailPoint Identity Security API - Shared Signals Framework (SSF)

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ServiceDeskIntegration](https://www.powershellgallery.com/Packages/PSSailpoint.ServiceDeskIntegration/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:17 by OpenAPI Generator Team

PSSailpoint.ServiceDeskIntegration - the PowerShell module for SailPoint Identity Security API - Service Desk Integration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Segments](https://www.powershellgallery.com/Packages/PSSailpoint.Segments/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:13 by OpenAPI Generator Team

PSSailpoint.Segments - the PowerShell module for SailPoint Identity Security API - Segments

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SearchAttributeConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.SearchAttributeConfiguration/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:09 by OpenAPI Generator Team

PSSailpoint.SearchAttributeConfiguration - the PowerShell module for SailPoint Identity Security API - Search Attribute Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Search](https://www.powershellgallery.com/Packages/PSSailpoint.Search/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:05 by OpenAPI Generator Team

PSSailpoint.Search - the PowerShell module for SailPoint Identity Security API - Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ScheduledSearch](https://www.powershellgallery.com/Packages/PSSailpoint.ScheduledSearch/2.1.107) | 2.1.107

### Published: 12/22/2026 08:18:01 by OpenAPI Generator Team

PSSailpoint.ScheduledSearch - the PowerShell module for SailPoint Identity Security API - Scheduled Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SavedSearch](https://www.powershellgallery.com/Packages/PSSailpoint.SavedSearch/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:57 by OpenAPI Generator Team

PSSailpoint.SavedSearch - the PowerShell module for SailPoint Identity Security API - Saved Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Roles](https://www.powershellgallery.com/Packages/PSSailpoint.Roles/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:53 by OpenAPI Generator Team

PSSailpoint.Roles - the PowerShell module for SailPoint Identity Security API - Roles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RolePropagation](https://www.powershellgallery.com/Packages/PSSailpoint.RolePropagation/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:48 by OpenAPI Generator Team

PSSailpoint.RolePropagation - the PowerShell module for SailPoint Identity Security API - Role Propagation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RoleInsights](https://www.powershellgallery.com/Packages/PSSailpoint.RoleInsights/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:44 by OpenAPI Generator Team

PSSailpoint.RoleInsights - the PowerShell module for SailPoint Identity Security API - Role Insights

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RequestableObjects](https://www.powershellgallery.com/Packages/PSSailpoint.RequestableObjects/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:40 by OpenAPI Generator Team

PSSailpoint.RequestableObjects - the PowerShell module for SailPoint Identity Security API - Requestable Objects

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReportsDataExtraction](https://www.powershellgallery.com/Packages/PSSailpoint.ReportsDataExtraction/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:36 by OpenAPI Generator Team

PSSailpoint.ReportsDataExtraction - the PowerShell module for SailPoint Identity Security API - Reports Data Extraction

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PublicMachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicMachineIdentities/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:28 by OpenAPI Generator Team

PSSailpoint.PublicMachineIdentities - the PowerShell module for SailPoint Identity Security API - Public Machine Identities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicIdentitiesConfig](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentitiesConfig/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:24 by OpenAPI Generator Team

PSSailpoint.PublicIdentitiesConfig - the PowerShell module for SailPoint Identity Security API - Public Identities Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PublicIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentities/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:20 by OpenAPI Generator Team

PSSailpoint.PublicIdentities - the PowerShell module for SailPoint Identity Security API - Public Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PrivilegeCriteriaConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.PrivilegeCriteriaConfiguration/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:15 by OpenAPI Generator Team

PSSailpoint.PrivilegeCriteriaConfiguration - the PowerShell module for SailPoint Identity Security API - Privilege Criteria Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PrivilegeCriteria](https://www.powershellgallery.com/Packages/PSSailpoint.PrivilegeCriteria/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:11 by OpenAPI Generator Team

PSSailpoint.PrivilegeCriteria - the PowerShell module for SailPoint Identity Security API - Privilege Criteria

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordSyncGroups](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordSyncGroups/2.1.107) | 2.1.107

### Published: 12/22/2026 08:17:03 by OpenAPI Generator Team

PSSailpoint.PasswordSyncGroups - the PowerShell module for SailPoint Identity Security API - Password Sync Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordPolicies/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:59 by OpenAPI Generator Team

PSSailpoint.PasswordPolicies - the PowerShell module for SailPoint Identity Security API - Password Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordDictionary](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordDictionary/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:51 by OpenAPI Generator Team

PSSailpoint.PasswordDictionary - the PowerShell module for SailPoint Identity Security API - Password Dictionary

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordConfiguration/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:47 by OpenAPI Generator Team

PSSailpoint.PasswordConfiguration - the PowerShell module for SailPoint Identity Security API - Password Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ParameterStorage](https://www.powershellgallery.com/Packages/PSSailpoint.ParameterStorage/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:43 by OpenAPI Generator Team

PSSailpoint.ParameterStorage - the PowerShell module for SailPoint Identity Security API - Parameter Storage

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.OauthClients](https://www.powershellgallery.com/Packages/PSSailpoint.OauthClients/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:35 by OpenAPI Generator Team

PSSailpoint.OauthClients - the PowerShell module for SailPoint Identity Security API - OAuth Clients

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Notifications](https://www.powershellgallery.com/Packages/PSSailpoint.Notifications/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:31 by OpenAPI Generator Team

PSSailpoint.Notifications - the PowerShell module for SailPoint Identity Security API - Notifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.NonEmployeeLifecycleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.NonEmployeeLifecycleManagement/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:26 by OpenAPI Generator Team

PSSailpoint.NonEmployeeLifecycleManagement - the PowerShell module for SailPoint Identity Security API - Non-Employee Lifecycle Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MfaConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.MfaConfiguration/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:18 by OpenAPI Generator Team

PSSailpoint.MfaConfiguration - the PowerShell module for SailPoint Identity Security API - MFA Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusters](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusters/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:14 by OpenAPI Generator Team

PSSailpoint.ManagedClusters - the PowerShell module for SailPoint Identity Security API - Managed Clusters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusterTypes](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusterTypes/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:10 by OpenAPI Generator Team

PSSailpoint.ManagedClusterTypes - the PowerShell module for SailPoint Identity Security API - Managed Cluster Types

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClients](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClients/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:06 by OpenAPI Generator Team

PSSailpoint.ManagedClients - the PowerShell module for SailPoint Identity Security API - Managed Clients

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineMappingMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineMappingMetadata/2.1.107) | 2.1.107

### Published: 12/22/2026 08:16:02 by OpenAPI Generator Team

PSSailpoint.MachineMappingMetadata - the PowerShell module for SailPoint Identity Security API - Machine Mapping Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentityMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentityMetadata/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:58 by OpenAPI Generator Team

PSSailpoint.MachineIdentityMetadata - the PowerShell module for SailPoint Identity Security API - Machine Identity Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentitiesLifecycleActions](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentitiesLifecycleActions/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:54 by OpenAPI Generator Team

PSSailpoint.MachineIdentitiesLifecycleActions - the PowerShell module for SailPoint Identity Security API - Machine Identity Lifecycle Actions

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentities/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:49 by OpenAPI Generator Team

PSSailpoint.MachineIdentities - the PowerShell module for SailPoint Identity Security API - Machine Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineClassificationConfig](https://www.powershellgallery.com/Packages/PSSailpoint.MachineClassificationConfig/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:45 by OpenAPI Generator Team

PSSailpoint.MachineClassificationConfig - the PowerShell module for SailPoint Identity Security API - Machine Classification Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccounts](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccounts/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:41 by OpenAPI Generator Team

PSSailpoint.MachineAccounts - the PowerShell module for SailPoint Identity Security API - Machine Accounts

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountSubtypes/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:36 by OpenAPI Generator Team

PSSailpoint.MachineAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Machine Account Subtypes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountRecommendation](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountRecommendation/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:32 by OpenAPI Generator Team

PSSailpoint.MachineAccountRecommendation - the PowerShell module for SailPoint Identity Security API - Machine Account Recommendation

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineAccountMappings](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountMappings/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:28 by OpenAPI Generator Team

PSSailpoint.MachineAccountMappings - the PowerShell module for SailPoint Identity Security API - Machine Account Mappings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountCreationRequest](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountCreationRequest/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:24 by OpenAPI Generator Team

PSSailpoint.MachineAccountCreationRequest - the PowerShell module for SailPoint Identity Security API - Machine Account Creation Request

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Launchers](https://www.powershellgallery.com/Packages/PSSailpoint.Launchers/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:12 by OpenAPI Generator Team

PSSailpoint.Launchers - the PowerShell module for SailPoint Identity Security API - Launchers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivations](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivations/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:08 by OpenAPI Generator Team

PSSailpoint.JitActivations - the PowerShell module for SailPoint Identity Security API - JIT Activations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivationConvert](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivationConvert/2.1.107) | 2.1.107

### Published: 12/22/2026 08:15:04 by OpenAPI Generator Team

PSSailpoint.JitActivationConvert - the PowerShell module for SailPoint Identity Security API - JIT Activation Convert

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.JitAccess](https://www.powershellgallery.com/Packages/PSSailpoint.JitAccess/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:59 by OpenAPI Generator Team

PSSailpoint.JitAccess - the PowerShell module for SailPoint Identity Security API - JIT Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Intelligence](https://www.powershellgallery.com/Packages/PSSailpoint.Intelligence/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:55 by OpenAPI Generator Team

PSSailpoint.Intelligence - the PowerShell module for SailPoint Identity Security API - Intelligence

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.IdentityProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityProfiles/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:49 by OpenAPI Generator Team

PSSailpoint.IdentityProfiles - the PowerShell module for SailPoint Identity Security API - Identity Profiles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IdentityAttributes](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityAttributes/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:40 by OpenAPI Generator Team

PSSailpoint.IdentityAttributes - the PowerShell module for SailPoint Identity Security API - Identity Attributes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Identities](https://www.powershellgallery.com/Packages/PSSailpoint.Identities/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:36 by OpenAPI Generator Team

PSSailpoint.Identities - the PowerShell module for SailPoint Identity Security API - Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRoleMining](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRoleMining/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:28 by OpenAPI Generator Team

PSSailpoint.IaiRoleMining - the PowerShell module for SailPoint Identity Security API - IAI Role Mining

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRecommendations/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:24 by OpenAPI Generator Team

PSSailpoint.IaiRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiPeerGroupStrategies](https://www.powershellgallery.com/Packages/PSSailpoint.IaiPeerGroupStrategies/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:20 by OpenAPI Generator Team

PSSailpoint.IaiPeerGroupStrategies - the PowerShell module for SailPoint Identity Security API - IAI Peer Group Strategies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiAccessRequestRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiAccessRequestRecommendations/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:07 by OpenAPI Generator Team

PSSailpoint.IaiAccessRequestRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Access Request Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.HumanAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountSubtypes/2.1.107) | 2.1.107

### Published: 12/22/2026 08:14:03 by OpenAPI Generator Team

PSSailpoint.HumanAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Human Account Subtypes

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GovernanceGroups](https://www.powershellgallery.com/Packages/PSSailpoint.GovernanceGroups/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:56 by OpenAPI Generator Team

PSSailpoint.GovernanceGroups - the PowerShell module for SailPoint Identity Security API - Governance Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.GovCertification](https://www.powershellgallery.com/Packages/PSSailpoint.GovCertification/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:52 by OpenAPI Generator Team

PSSailpoint.GovCertification - the PowerShell module for SailPoint Identity Security API - Next Generation Certification Campaigns

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GlobalTenantSecuritySettings](https://www.powershellgallery.com/Packages/PSSailpoint.GlobalTenantSecuritySettings/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:47 by OpenAPI Generator Team

PSSailpoint.GlobalTenantSecuritySettings - the PowerShell module for SailPoint Identity Security API - Global Tenant Security Settings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.EntitlementConnections](https://www.powershellgallery.com/Packages/PSSailpoint.EntitlementConnections/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:31 by OpenAPI Generator Team

PSSailpoint.EntitlementConnections - the PowerShell module for SailPoint Identity Security API - Entitlement Connections

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Dimensions](https://www.powershellgallery.com/Packages/PSSailpoint.Dimensions/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:26 by OpenAPI Generator Team

PSSailpoint.Dimensions - the PowerShell module for SailPoint Identity Security API - Dimensions

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataSegmentation](https://www.powershellgallery.com/Packages/PSSailpoint.DataSegmentation/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:14 by OpenAPI Generator Team

PSSailpoint.DataSegmentation - the PowerShell module for SailPoint Identity Security API - Data Segmentation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataAccessSecurity](https://www.powershellgallery.com/Packages/PSSailpoint.DataAccessSecurity/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:10 by OpenAPI Generator Team

PSSailpoint.DataAccessSecurity - the PowerShell module for SailPoint Identity Security API - Data Access Security

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomUserLevels](https://www.powershellgallery.com/Packages/PSSailpoint.CustomUserLevels/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:04 by OpenAPI Generator Team

PSSailpoint.CustomUserLevels - the PowerShell module for SailPoint Identity Security API - Custom User Levels

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomPasswordInstructions](https://www.powershellgallery.com/Packages/PSSailpoint.CustomPasswordInstructions/2.1.107) | 2.1.107

### Published: 12/22/2026 08:13:00 by OpenAPI Generator Team

PSSailpoint.CustomPasswordInstructions - the PowerShell module for SailPoint Identity Security API - Custom Password Instructions

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomForms](https://www.powershellgallery.com/Packages/PSSailpoint.CustomForms/2.1.107) | 2.1.107

### Published: 12/22/2026 08:12:55 by OpenAPI Generator Team

PSSailpoint.CustomForms - the PowerShell module for SailPoint Identity Security API - Custom Forms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Connectors](https://www.powershellgallery.com/Packages/PSSailpoint.Connectors/2.1.107) | 2.1.107

### Published: 12/22/2026 08:12:47 by OpenAPI Generator Team

PSSailpoint.Connectors - the PowerShell module for SailPoint Identity Security API - Connectors

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorCustomizers](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorCustomizers/2.1.107) | 2.1.107

### Published: 12/22/2026 08:12:37 by OpenAPI Generator Team

PSSailpoint.ConnectorCustomizers - the PowerShell module for SailPoint Identity Security API - Connector Customizers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConfigurationHub](https://www.powershellgallery.com/Packages/PSSailpoint.ConfigurationHub/2.1.107) | 2.1.107

### Published: 12/22/2026 08:12:32 by OpenAPI Generator Team

PSSailpoint.ConfigurationHub - the PowerShell module for SailPoint Identity Security API - Configuration Hub

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Certifications](https://www.powershellgallery.com/Packages/PSSailpoint.Certifications/2.1.107) | 2.1.107

### Published: 12/22/2026 08:12:23 by OpenAPI Generator Team

PSSailpoint.Certifications - the PowerShell module for SailPoint Identity Security API - Certifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationSummaries](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationSummaries/2.1.107) | 2.1.107

### Published: 12/22/2026 08:12:19 by OpenAPI Generator Team

PSSailpoint.CertificationSummaries - the PowerShell module for SailPoint Identity Security API - Certification Summaries

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationCampaigns](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationCampaigns/2.1.107) | 2.1.107

### Published: 12/22/2026 08:12:14 by OpenAPI Generator Team

PSSailpoint.CertificationCampaigns - the PowerShell module for SailPoint Identity Security API - Certification Campaigns

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Branding](https://www.powershellgallery.com/Packages/PSSailpoint.Branding/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:57 by OpenAPI Generator Team

PSSailpoint.Branding - the PowerShell module for SailPoint Identity Security API - Branding

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthProfile](https://www.powershellgallery.com/Packages/PSSailpoint.AuthProfile/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:48 by OpenAPI Generator Team

PSSailpoint.AuthProfile - the PowerShell module for SailPoint Identity Security API - Auth Profile

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Apps](https://www.powershellgallery.com/Packages/PSSailpoint.Apps/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:43 by OpenAPI Generator Team

PSSailpoint.Apps - the PowerShell module for SailPoint Identity Security API - Apps

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Approvals](https://www.powershellgallery.com/Packages/PSSailpoint.Approvals/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:39 by OpenAPI Generator Team

PSSailpoint.Approvals - the PowerShell module for SailPoint Identity Security API - Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApplicationDiscovery](https://www.powershellgallery.com/Packages/PSSailpoint.ApplicationDiscovery/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:35 by OpenAPI Generator Team

PSSailpoint.ApplicationDiscovery - the PowerShell module for SailPoint Identity Security API - Application Discovery

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApiUsage](https://www.powershellgallery.com/Packages/PSSailpoint.ApiUsage/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:31 by OpenAPI Generator Team

PSSailpoint.ApiUsage - the PowerShell module for SailPoint Identity Security API - Api Usage

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Accounts](https://www.powershellgallery.com/Packages/PSSailpoint.Accounts/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:26 by OpenAPI Generator Team

PSSailpoint.Accounts - the PowerShell module for SailPoint Identity Security API - Accounts

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountUsages](https://www.powershellgallery.com/Packages/PSSailpoint.AccountUsages/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:21 by OpenAPI Generator Team

PSSailpoint.AccountUsages - the PowerShell module for SailPoint Identity Security API - Account Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountRequestConfig](https://www.powershellgallery.com/Packages/PSSailpoint.AccountRequestConfig/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:17 by OpenAPI Generator Team

PSSailpoint.AccountRequestConfig - the PowerShell module for SailPoint Identity Security API - Account Request Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.AccountDeletionRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccountDeletionRequests/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:12 by OpenAPI Generator Team

PSSailpoint.AccountDeletionRequests - the PowerShell module for SailPoint Identity Security API - Account Deletion Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountAggregations](https://www.powershellgallery.com/Packages/PSSailpoint.AccountAggregations/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:08 by OpenAPI Generator Team

PSSailpoint.AccountAggregations - the PowerShell module for SailPoint Identity Security API - Account Aggregations

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountActivities](https://www.powershellgallery.com/Packages/PSSailpoint.AccountActivities/2.1.107) | 2.1.107

### Published: 12/22/2026 08:11:03 by OpenAPI Generator Team

PSSailpoint.AccountActivities - the PowerShell module for SailPoint Identity Security API - Account Activities

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequests/2.1.107) | 2.1.107

### Published: 12/22/2026 08:10:59 by OpenAPI Generator Team

PSSailpoint.AccessRequests - the PowerShell module for SailPoint Identity Security API - Access Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestIdentityMetrics](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestIdentityMetrics/2.1.107) | 2.1.107

### Published: 12/22/2026 08:10:53 by OpenAPI Generator Team

PSSailpoint.AccessRequestIdentityMetrics - the PowerShell module for SailPoint Identity Security API - Access Request Identity Metrics

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestApprovals](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestApprovals/2.1.107) | 2.1.107

### Published: 12/22/2026 08:10:48 by OpenAPI Generator Team

PSSailpoint.AccessRequestApprovals - the PowerShell module for SailPoint Identity Security API - Access Request Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.AccessProfiles/2.1.107) | 2.1.107

### Published: 12/22/2026 08:10:42 by OpenAPI Generator Team

PSSailpoint.AccessProfiles - the PowerShell module for SailPoint Identity Security API - Access Profiles

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessModelMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.AccessModelMetadata/2.1.107) | 2.1.107

### Published: 12/22/2026 08:10:38 by OpenAPI Generator Team

PSSailpoint.AccessModelMetadata - the PowerShell module for SailPoint Identity Security API - Access Model Metadata

__Downloads__: 8 | __Repository__: 

## [EntraAuth](https://www.powershellgallery.com/Packages/EntraAuth/2.1.103) | 2.1.103

### Published: 12/22/2026 08:02:10 by Friedrich Weinmann

Get Tokens from Entra ID

__Downloads__: 51,777 | __Repository__: https://github.com/FriedrichWeinmann/EntraAuth

## [PSImmich](https://www.powershellgallery.com/Packages/PSImmich/4.0.0) | 4.0.0

### Published: 12/22/2026 07:34:13 by Hannes Palmquist

Powershell wrapper for the Immich API

__Downloads__: 1,603 | __Repository__: https://getps.dev/modules/PSImmich/getstarted

## [Trex](https://www.powershellgallery.com/Packages/Trex/0.4.1) | 0.4.1

### Published: 12/22/2026 07:22:25 by Mark Newton

TREX (Token Regular EXpression) is a regex-shaped pattern language over typed tokens. The lexer reads the input once into typed tokens and a pattern matches over them: a whole number, word, quoted string, IP address, URL, email address, timestamp, version and 17 more kinds are one atom each, and the whitespace between tokens is never written. A capture binds a named register that a later token must equal, a balanced bracket group matches whole, and matching does not backtrack. Seventeen property axes read what the input does at each position, and a pattern can ask any of them there.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/trex

## [OZORegistry](https://www.powershellgallery.com/Packages/OZORegistry/1.2.0) | 1.2.0

### Published: 12/22/2026 06:37:47 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One registry management functions.

__Downloads__: 43 | __Repository__: https://github.com/onezeroone-dev/OZORegistry-PowerShell-Module

## [RiverMeadow.Development.Migrate](https://www.powershellgallery.com/Packages/RiverMeadow.Development.Migrate/1.0.135.886) | 1.0.135.886

### Published: 12/22/2026 05:42:40 by RiverMeadow Engineering Team

Provides cmdlets for starting migration of applications to supported clouds using the RiverMeadow platform.

__Downloads__: 3,776 | __Repository__: https://migrate.rivermeadow.com/

## [HtmlToMarkdown](https://www.powershellgallery.com/Packages/HtmlToMarkdown/1.2.21) | 1.2.21

### Published: 12/22/2026 05:05:14 by Brian Lalonde

Converts HTML to Markdown/CommonMark.

__Downloads__: 24,011 | __Repository__: https://github.com/brianary/HtmlToMarkdown/

## [SqlServerTools](https://www.powershellgallery.com/Packages/SqlServerTools/3.9.0.0) | 3.9.0.0

### Published: 12/22/2026 04:46:25 by Robert Eder

Module provides SQL Server Client and SQL Management Object (SMO) functions.

__Downloads__: 351 | __Repository__: https://github.com/netsec4u/SqlServerTools

## [VSAT](https://www.powershellgallery.com/Packages/VSAT/3.1.0) | 3.1.0

### Published: 12/22/2026 04:22:44 by Efi Jeremiah

Read-only security audit for VMware vSphere, NSX, Hyper-V and KVM. Run: vsat -Demo

__Downloads__: 0 | __Repository__: https://github.com/NextSecurity/VSAT

## [pwshify](https://www.powershellgallery.com/Packages/pwshify/0.4.2) | 0.4.2

### Published: 12/22/2026 04:11:19 by Sehar Ahmed

Paste bash commands into PowerShell. pwshify converts them and lets you review before running.

__Downloads__: 0 | __Repository__: https://github.com/itsseharahmed/pwshify

## [PSWSMan](https://www.powershellgallery.com/Packages/PSWSMan/3.1.0) | 3.1.0

### Published: 12/22/2026 03:16:01 by Jordan Borean

Cross platform module that implements the WSMan connection plugin for remoting.`nSee https://github.com/jborean93/PSWSMan for more info

__Downloads__: 5,548,143 | __Repository__: https://github.com/jborean93/PSWSMan

## [LISSTech.Billboard](https://www.powershellgallery.com/Packages/LISSTech.Billboard/26.352.1) | 26.352.1

### Published: 12/22/2026 01:14:47 by LISS Consulting Corp.

Rich WPF notifications for Windows endpoints — toast and modal layouts, Arabic and RTL text, safe rich links and remote artwork, optional user input, and light, dark, and painting-inspired themes. Builder cmdlets compose notifications from buttons, branding, input, and deferral options. Show-Billboard fires and forgets; Request-Billboard blocks and returns the user's choice. Works in user sessions via direct DLL calls or from SYSTEM context via ServiceUI. Designed for RMM, MDM, and endpoint management scripts.

__Downloads__: 24 | __Repository__: https://github.com/LISSConsulting/LISSTech.Billboard

## [JIM](https://www.powershellgallery.com/Packages/JIM/1.1.0) | 1.1.0

### Published: 12/22/2026 01:09:20 by Tetron

PowerShell module for administering JIM (Junctional Identity Manager). Provides cmdlets for managing Connected Systems, Synchronisation Rules, Run Profiles, Metaverse Objects, Activities, API Keys, Certificates, and more. Supports both interactive (SSO) and non-interactive (API Key) authentication.

__Downloads__: 110 | __Repository__: https://github.com/TetronIO/JIM

## [ChatGPS](https://www.powershellgallery.com/Packages/ChatGPS/0.4.0) | 0.4.0

### Published: 12/22/2026 00:55:18 by Adam Edwards (adamedx)

Access language models in your scripts and terminal, build AI agents with PowerShell.

__Downloads__: 105 | __Repository__: https://github.com/adamedx/ChatGPS

## [DynamicComObject](https://www.powershellgallery.com/Packages/DynamicComObject/1.0.2) | 1.0.2

### Published: 12/22/2026 00:33:01 by Eric Pooch

Provides a dynamic late-binding proxy for COM Automation objects with
Dispatch members that are not correctly exposed through PowerShell's
normal COM binding. Specifically, it enables normal PowerShell
access to Adobe Acrobat's GetJSObject() interface.

__Downloads__: 0 | __Repository__: 

## [OZO](https://www.powershellgallery.com/Packages/OZO/1.11.0) | 1.11.0

### Published: 12/21/2026 23:23:05 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One custom functions with few (or no) dependencies that do not fit into a more specific module. Windows only: Windows PowerShell 5.1 and PowerShell 7.

__Downloads__: 215 | __Repository__: https://github.com/onezeroone-dev/OZO-PowerShell-Module

## [PSWriteHTML](https://www.powershellgallery.com/Packages/PSWriteHTML/1.47.0) | 1.47.0

### Published: 12/21/2026 22:35:00 by Przemyslaw Klys

PSWriteHTML is PowerShell Module to generate beautiful HTML reports, pages, emails without any knowledge of HTML, CSS or JavaScript. To get started basics PowerShell knowledge is required.

__Downloads__: 7,576,901 | __Repository__: https://github.com/EvotecIT/PSWriteHTML

## [JBUtils](https://www.powershellgallery.com/Packages/JBUtils/1.15.0) | 1.15.0

### Published: 12/21/2026 22:33:20 by Justin Beeson

A module with functions for various basic/low-level tasks.

__Downloads__: 2,899 | __Repository__: https://github.com/thisjustin816/JBUtils

## [Fun](https://www.powershellgallery.com/Packages/Fun/0.2) | 0.2

### Published: 12/21/2026 22:23:02 by James Brundage

A Fun Functional PowerShell Server

__Downloads__: 16 | __Repository__: https://github.com/PoshWeb/Fun

## [Turtle](https://www.powershellgallery.com/Packages/Turtle/0.2.3) | 0.2.3

### Published: 12/21/2026 22:22:54 by James Brundage

Turtle Graphics in PowerShell

__Downloads__: 8,619 | __Repository__: https://github.com/PoshWeb/Turtle

## [Wave](https://www.powershellgallery.com/Packages/Wave/0.2) | 0.2

### Published: 12/21/2026 22:22:39 by James Brundage

Make Waves with PowerShell

__Downloads__: 0 | __Repository__: https://github.com/PoshWeb/Wave

## [PowerShellUniversal.Apps.HerdManager](https://www.powershellgallery.com/Packages/PowerShellUniversal.Apps.HerdManager/2.4.0) | 2.4.0

### Published: 12/21/2026 21:15:09 by Stephen Valdinger

PowerShell Universal dashboard application for cattle herd management, including weight tracking, rate of gain calculations, health records, feed records with dynamic recipe management, and invoicing capabilities.

__Downloads__: 133 | __Repository__: https://github.com/steviecoaster/PowerShellUniversal.Apps.HerdMgr

## [IntuneDebug](https://www.powershellgallery.com/Packages/IntuneDebug/4.2.0) | 4.2.0

### Published: 12/21/2026 20:30:37 by Jonas Ohmsen

Module for Intune MDM policy reporting and debugging

__Downloads__: 3,456 | __Repository__: https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/gpresult-like-tool-for-intune/4437008

## [ConsoleMonster](https://www.powershellgallery.com/Packages/ConsoleMonster/3.2.2) | 3.2.2

### Published: 12/21/2026 19:59:39 by Przemyslaw Klys

Readable output for the commands you already run, and tables, trees, charts, live runs, dashboards, menus and forms when you need more. One engine for Windows PowerShell 5.1, PowerShell 7 and .NET, with no extra modules to install and plain text when output is redirected.

__Downloads__: 2,849 | __Repository__: https://consolemonster.dev/

## [PSPreworkout](https://www.powershellgallery.com/Packages/PSPreworkout/2.2.1) | 2.2.1

### Published: 12/21/2026 19:50:08 by Sam Erde

A special mix of tools to help jump start your PowerShell session!

__Downloads__: 1,610 | __Repository__: https://github.com/SamErde/PSPreworkout

## [OSDCloudBoot](https://www.powershellgallery.com/Packages/OSDCloudBoot/26.12.21.1) | 26.12.21.1

### Published: 12/21/2026 19:42:51 by David Segura

Build your OSDCloud WinPE boot images, ISOs, and USB drives with a few clicks instead of a pile of DISM commands.
Point and click to add drivers, apps, PowerShell modules, and OSDCloud WinPE profiles, then let it do the heavy lifting.
Builds amd64 and arm64, and is ready for the Windows UEFI CA 2023 Secure Boot certificate change.
Just bring PowerShell 7.4-7.6 and the Windows ADK with the WinPE add-on.
https://www.recastsoftware.com/

__Downloads__: 0 | __Repository__: https://github.com/OSDeploy/RecastOSDCloudBoot

## [BrowserBox-Installer](https://www.powershellgallery.com/Packages/BrowserBox-Installer/21.1.10) | 21.1.10

### Published: 12/21/2026 18:26:05 by DOSAYGO

Official Windows installer for BrowserBox remote browser isolation. Requires a license key from https://browserbox.io/go/pkg-psgallery?to=evaluate

__Downloads__: 7,048 | __Repository__: https://browserbox.io/go/pkg-psgallery?to=evaluate

## [LISSTech.StandardLogging](https://www.powershellgallery.com/Packages/LISSTech.StandardLogging/26.12.1) | 26.12.1

### Published: 12/21/2026 18:14:28 by Marcin Wisniowski <mwisniowski@lisstech.com>

Structured logging for PowerShell with verbose stream, Windows Event Log, RFC 5424 Syslog over UDP, and Datadog log intake support.

__Downloads__: 14 | __Repository__: https://github.com/LISSConsulting/LISSTech.StandardLogging

## [PesterConverter](https://www.powershellgallery.com/Packages/PesterConverter/0.3.0) | 0.3.0

### Published: 12/21/2026 18:01:08 by Viscalyx

Commands to convert Pester tests.

__Downloads__: 965 | __Repository__: https://github.com/viscalyx/PesterConverter

## [ADCSTools](https://www.powershellgallery.com/Packages/ADCSTools/3.2) | 3.2

### Published: 12/21/2026 16:59:29 by Richard M. Hicks

PowerShell module for performing administrative tasks on Microsoft Active Directory Certificate Services (AD CS) servers.

__Downloads__: 985 | __Repository__: https://github.com/richardhicks/adcstools

## [psfdx](https://www.powershellgallery.com/Packages/psfdx/1.0.3) | 1.0.3

### Published: 12/21/2026 16:57:38 by Tony Ward

PowerShell commands for the Salesforce CLI (sf) that return PowerShell objects. The psfdx package installs every module: connection, users and permissions, APIs, data, metadata, logs, sandboxes and scratch orgs, development and tests, DevOps Center, packages, Agentforce and CLI plugins.

__Downloads__: 0 | __Repository__: https://github.com/tonygward/psfdx

## [WindmillClient](https://www.powershellgallery.com/Packages/WindmillClient/1.918.0) | 1.918.0

### Published: 12/21/2026 15:46:23 by Windmill Labs

Client for the Windmill platform.

__Downloads__: 17,324 | __Repository__: https://github.com/windmill-labs/windmill/tree/main/powershell-client

## [ExportAudit](https://www.powershellgallery.com/Packages/ExportAudit/1.0.0) | 1.0.0

### Published: 12/21/2026 14:50:29 by poyeshsoftware

Compare two CSV exports for missing columns, lost leading zeros, changes in observed field formats and increases in blank rates. Stream quoted multiline records and generate pipeline-friendly findings without including raw values.

__Downloads__: 0 | __Repository__: https://github.com/poyeshsoftware/ExportAudit

## [HPECOMCmdlets](https://www.powershellgallery.com/Packages/HPECOMCmdlets/1.0.30) | 1.0.30

### Published: 12/21/2026 14:25:13 by Lionel Jullien (HPE)

Automate HPE GreenLake and HPE Compute Ops Management from PowerShell without handling the REST APIs yourself. Manage workspaces, users and subscriptions, onboard iLOs at scale (direct, web proxy or HPE Secure Gateway), configure BIOS, storage, iLO and firmware settings, groups and policies, run and schedule firmware updates, and report on inventory, health and compliance. Supports HPE accounts with MFA and enterprise single sign-on (Okta, Microsoft Entra ID, Ping Identity).

__Downloads__: 1,582 | __Repository__: https://github.com/jullienl/HPE-COM-PowerShell-Library

## [FinOpsVMMetrics](https://www.powershellgallery.com/Packages/FinOpsVMMetrics/0.2.0) | 0.2.0

### Published: 12/21/2026 14:22:35 by FinCops / AIforFinOpsNavigator

Reads Azure VM and managed-disk utilisation from Azure Monitor platform metrics (no guest agent) and exports monthly rows for FinOps rightsizing: VMPerformance-compatible CPU and memory per VM, IOPS and throughput per disk.

__Downloads__: 34 | __Repository__: https://github.com/wellarchitectedch/AIforFinOpsNavigator

## [PSDcomTriage](https://www.powershellgallery.com/Packages/PSDcomTriage/1.1.1) | 1.1.1

### Published: 12/21/2026 13:32:57 by Zafer Balkan

Read-only triage, enrichment, and Event Viewer XML filter generator for Windows DCOM Event ID 10016.

__Downloads__: 0 | __Repository__: https://github.com/zbalkan/PSDcomTriage

## [DriverAutomationToolCore](https://www.powershellgallery.com/Packages/DriverAutomationToolCore/10.5.9) | 10.5.9

### Published: 12/21/2026 13:09:51 by Maurice Daly

Driver Automation Tool core module: the function library behind the Driver Automation Tool, which downloads, extracts and packages OEM driver and BIOS updates for Configuration Manager and Intune. For scripting; install DriverAutomationTool-Official for the full tool with its UI. Settings, logs and downloads are kept in %ProgramData%\Driver Automation Tool.

__Downloads__: 0 | __Repository__: https://github.com/maurice-daly/DriverAutomationTool

## [DriverAutomationTool-Official](https://www.powershellgallery.com/Packages/DriverAutomationTool-Official/10.5.9) | 10.5.9

### Published: 12/21/2026 13:09:48 by Maurice Daly

Driver Automation Tool: downloads, extracts and packages OEM driver and BIOS updates (Dell, HP, Lenovo, Microsoft Surface, Acer, Panasonic, Fujitsu) for Configuration Manager and Intune. Run Start-DriverAutomationTool from an elevated PowerShell to open the tool, or Start-DATHeadlessBuild for unattended builds. Settings, logs and downloads are kept in %ProgramData%\Driver Automation Tool.

__Downloads__: 0 | __Repository__: https://github.com/maurice-daly/DriverAutomationTool

## [DriverAutomationTool](https://www.powershellgallery.com/Packages/DriverAutomationTool/10.5.9) | 10.5.9

### Published: 12/21/2026 13:09:45 by Maurice Daly

Driver Automation Tool: downloads, extracts and packages OEM driver and BIOS updates (Dell, HP, Lenovo, Microsoft Surface, Acer, Panasonic, Fujitsu) for Configuration Manager and Intune. Run Start-DriverAutomationTool from an elevated PowerShell to open the tool, or Start-DATHeadlessBuild for unattended builds. Settings, logs and downloads are kept in %ProgramData%\Driver Automation Tool.

__Downloads__: 66 | __Repository__: https://github.com/maurice-daly/DriverAutomationTool

## [PureStorage.CBS.AVS](https://www.powershellgallery.com/Packages/PureStorage.CBS.AVS/1.1.506) | 1.1.506

### Published: 12/21/2026 12:51:56 by Pure Storage

Pure Storage FlashArray AVS Plugin.

__Downloads__: 3,670 | __Repository__: https://support.purestorage.com/Pure_Cloud_Block_Store/Azure_VMware_Solution_and_Cloud_Block_Store_Implementation_Guide

## [PSMicrosoftEntraID](https://www.powershellgallery.com/Packages/PSMicrosoftEntraID/2.1.0) | 2.1.0

### Published: 12/21/2026 11:23:54 by Ondrej Kracmar

Administer Microsoft Entra ID from PowerShell over Microsoft Graph: users and guests, groups and their members, administrative units, contacts, devices, organization and Message Center, licence assignment down to individual service plans, batched requests, and incremental (delta) reads with resumable sessions. Returns typed objects rather than raw JSON.

__Downloads__: 0 | __Repository__: https://github.com/ondrejkracmar/PSMicrosoftEntraID

## [UnipharLeaversManagement](https://www.powershellgallery.com/Packages/UnipharLeaversManagement/1.2.0) | 1.2.0

### Published: 12/21/2026 11:01:48 by Uniphar Security Team

Functions for managing employee leavers (disabling accounts, removing access, etc.)

__Downloads__: 338 | __Repository__: 

## [QlikCloudCLI](https://www.powershellgallery.com/Packages/QlikCloudCLI/2.2.6) | 2.2.6

### Published: 12/21/2026 10:58:06 by Marc Collins

Qlik Cloud REST and Engine PowerShell commands generated from the QlikCloud client catalog.

__Downloads__: 0 | __Repository__: https://github.com/Nillth/QlikCloudCLI

## [praxo-core-ps](https://www.powershellgallery.com/Packages/praxo-core-ps/0.18.0) | 0.18.0

### Published: 12/21/2026 09:07:44 by AxisVela

PRAXO-CORE (praxocore) for PowerShell is an embeddable, policy-governed agent execution
kernel for PowerShell 7.4+ on .NET 8. It wraps the C# PRAXO-CORE agent loop.

Features:
  - Native PowerShell cmdlets for the agent loop, tools, sessions, and options.
  - Policy hooks, explicit tool scope, final-argument reauthorization, and
    human-in-the-loop approve, edit, reject, and respond decisions.
  - Typed events, memory, checkpoints, context budgets, middleware, JSON Schema,
    and plugin manifests.
  - MCP, OpenTelemetry, retriever, delegation, and KELIVELA sandbox helpers over the C# Core.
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

## [OSDCloud](https://www.powershellgallery.com/Packages/OSDCloud/26.12.20.1) | 26.12.20.1

### Published: 12/21/2026 07:45:46 by David Segura

Recast OSDCloud PowerShell module for Windows deployment automation.
Provides guided and command-line deployment workflows, operating system and driver catalogs,
device information, and WinpeStartup automation for Windows PE.
Supports Windows 11 26H2 deployments on amd64 and arm64 devices.

__Downloads__: 117,370 | __Repository__: https://github.com/RecastSoftware/RecastOSDCloud

## [TaffarelJr.RequiredModules](https://www.powershellgallery.com/Packages/TaffarelJr.RequiredModules/0.1.0) | 0.1.0

### Published: 12/21/2026 07:15:42 by RJ Hollberg

Declares the PowerShell Gallery modules a script needs in a small manifest of its own, then checks them, installs what is missing or too old without a prompt, updates them to the newest version, and imports them, on a developer's machine and in CI alike.

__Downloads__: 0 | __Repository__: https://github.com/TaffarelJr/powershell-modules

## [TaffarelJr.TestRunner](https://www.powershellgallery.com/Packages/TaffarelJr.TestRunner/0.1.0) | 0.1.0

### Published: 12/21/2026 07:12:32 by RJ Hollberg

Runs a folder of PowerShell test files that report through TaffarelJr.TestKit, each in a process of its own and several at once, stops a file that runs too long, and shows every file's result as it ends followed by the totals.

__Downloads__: 0 | __Repository__: https://github.com/TaffarelJr/powershell-modules

## [D365FinOps.DevOnDocker](https://www.powershellgallery.com/Packages/D365FinOps.DevOnDocker/0.4.1) | 0.4.1

### Published: 12/21/2026 04:11:29 by celuxcwb

Local Dynamics 365 Finance & Operations development on Docker: AOS containers matched to your UDE version, from official Microsoft sources only (no Microsoft binaries are redistributed). Alpha.

__Downloads__: 0 | __Repository__: https://github.com/celuxcwb/D365FinOps-DevOnDocker

## [lazyps](https://www.powershellgallery.com/Packages/lazyps/0.2.1) | 0.2.1

### Published: 12/21/2026 01:38:57 by cocoalix

`lazyps` is delivery to you that behavior of lazy-load for PowerShell Modules

__Downloads__: 0 | __Repository__: 

## [TerminalStyles](https://www.powershellgallery.com/Packages/TerminalStyles/0.12.1) | 0.12.1

### Published: 12/21/2026 01:36:07 by Felipe Cremerius

Theme your terminal from PowerShell: 20 bundled color schemes with an arrow-key picker that previews each theme live in your current tab (Enter keeps, Esc reverts). Switch color scheme, cursor, font, opacity, and background image in one command, and install curated coding fonts (JetBrains Mono, Fira Code, Cascadia Code and more) straight from their official sources. Works on Windows Terminal, macOS Terminal.app, iTerm2, and any terminal that supports OSC color sequences -- and can style zsh and bash as well as PowerShell. Runs on PowerShell 7 and Windows PowerShell 5.1, on Windows, macOS, and Linux.

__Downloads__: 77 | __Repository__: https://github.com/fcreme/TerminalStyles

## [PowerShellUniversal.Apps.Cookbook](https://www.powershellgallery.com/Packages/PowerShellUniversal.Apps.Cookbook/1.7.0) | 1.7.0

### Published: 12/21/2026 01:25:43 by Stephen Valdinger

A cookbook app for PowerShell Universal

__Downloads__: 174 | __Repository__: https://github.com/steviecoaster/PowerShellUniversal.Apps.Cookbook

## [CliScrollMenu](https://www.powershellgallery.com/Packages/CliScrollMenu/2.0.1) | 2.0.1

### Published: 12/21/2026 00:47:23 by Thomas Southcott - @hotdog.studio

Easily build and edit CLI menus in Powershell

__Downloads__: 27 | __Repository__: https://github.com/hotdog-Studio/cliScrollMenu

## [PasskeyProviderAAGUIDs](https://www.powershellgallery.com/Packages/PasskeyProviderAAGUIDs/1.0.5) | 1.0.5

### Published: 12/21/2026 00:27:40 by Darren J Robinson

PowerShell Module to enable devops automation of AAGUID management of Passkey Providers. The FIDO2 specification requires each security key vendor to provide an Authenticator Attestation GUID (AAGUID) during registration. An AAGUID is a 128-bit identifier indicating the key type, such as the make and model. Passkey providers on desktop and mobile devices are also expected to provide an AAGUID during registration.

__Downloads__: 355 | __Repository__: https://github.com/darrenjrobinson/PasskeyProviderAAGUIDs

## [elm-toolbox](https://www.powershellgallery.com/Packages/elm-toolbox/1.0.53) | 1.0.53

### Published: 12/20/2026 22:41:46 by Elliott Marter

Elliotts Toolbox

__Downloads__: 276 | __Repository__: 

## [Flynnel](https://www.powershellgallery.com/Packages/Flynnel/0.7.1) | 0.7.1

### Published: 12/20/2026 22:36:54 by Mark Newton

A K-aware, NUMA-aware work-stealing scheduler as PowerShell cmdlets and objects. The host's NUMA topology, CPU facts and cache allocation; job plans that resolve a worker count, a leaf shape and an execution tier for this machine; the worker pool and its spin, split and IO dials; kernels over arrays, files and text that run on the scheduler's own threads; racing, where several implementations start together and the first tolerable answer wins; CPU-plus-GPU hybrid dispatch; the GPU as a shared-memory peer with lanes, waves and resident ops; work stealing across processes through memory-mapped deques; per-host calibration; and the dispatch trace, call sites and occupancy the scheduler measures about itself. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlets are the library, not a wrapper over a command line. Anything over many items is taken in one call, because the boundary is a hundred times cheaper amortized than per item. Every cmdlet answers to a shorter name with the Fly prefix. Windows x64 and Linux x64 in one module, on PowerShell 7 and Windows PowerShell 5.1. Source and issues at https://github.com/Variably-Constant/Flynnel; the binding framework at https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/Flynnel

## [PassGen2](https://www.powershellgallery.com/Packages/PassGen2/1.0.2) | 1.0.2

### Published: 12/20/2026 22:09:49 by Ray Smalley

PassGen2 is a public PowerShell module for generating random passwords, passphrases, and memorable password variants.

__Downloads__: 31 | __Repository__: https://github.com/415-Group/PassGen

## [MyJavaManager](https://www.powershellgallery.com/Packages/MyJavaManager/1.1.0) | 1.1.0

### Published: 12/20/2026 22:06:38 by Maxence Grymonprez

Install, update and switch between Java versions on Windows, from PowerShell.

__Downloads__: 2,438 | __Repository__: https://github.com/VouDoo/MyJavaManager

## [ProjectSteward.Build](https://www.powershellgallery.com/Packages/ProjectSteward.Build/1.0.25) | 1.0.25

### Published: 12/20/2026 21:54:09 by rupus56

The shared build, commit checks and CI steps for projects made from the ProjectSteward template: InvokeBuild tasks for PowerShell and .NET, gitleaks rules and scans, and Office and PDF metadata checks.

__Downloads__: 0 | __Repository__: 

## [PSSupernet](https://www.powershellgallery.com/Packages/PSSupernet/2.0.0) | 2.0.0

### Published: 12/20/2026 21:51:11 by Stewart L

PowerShell module for calculating supernets from subnets

__Downloads__: 0 | __Repository__: https://github.com/1stewart/pssupernet

## [PS.GitHub](https://www.powershellgallery.com/Packages/PS.GitHub/0.5.0) | 0.5.0

### Published: 12/20/2026 21:39:01 by Justin Johns

Portable PowerShell helpers wrapping the gh CLI and GitHub REST API. Targets stateful side-effect mistakes that author-time guidance cannot prevent: temp-body-file hygiene, missing OAuth scopes surfacing as opaque 404s, and tag-object-vs-commit-SHA confusion when pinning GitHub Actions.

__Downloads__: 0 | __Repository__: https://github.com/jjohns-dev/PS.GitHub

## [Testimo](https://www.powershellgallery.com/Packages/Testimo/0.0.96) | 0.0.96

### Published: 12/20/2026 21:28:06 by Przemyslaw Klys

Testimo is Powershell module that tests Active Directory against specific set of tests.

__Downloads__: 133,941 | __Repository__: https://github.com/EvotecIT/Testimo

## [ADEssentials](https://www.powershellgallery.com/Packages/ADEssentials/1.0.8) | 1.0.8

### Published: 12/20/2026 21:23:13 by Przemyslaw Klys

Helper module for Active Directory with lots of useful functions that simplify supporting Active Directory.

__Downloads__: 627,126 | __Repository__: https://github.com/EvotecIT/ADEssentials

## [VimTabCompletion](https://www.powershellgallery.com/Packages/VimTabCompletion/1.4.1) | 1.4.1

### Published: 12/20/2026 21:20:26 by John D. Fisher

Powershell Tab Completion for Vim

__Downloads__: 5,315 | __Repository__: https://github.com/jfishe/VimTabCompletion

## [PSSharedGoods](https://www.powershellgallery.com/Packages/PSSharedGoods/0.0.314) | 0.0.314

### Published: 12/20/2026 21:15:19 by Przemyslaw Klys

Module covering functions that are shared within multiple projects

__Downloads__: 670,687 | __Repository__: https://github.com/EvotecIT/PSSharedGoods

## [AdNoctem.Substrate.PowerShell](https://www.powershellgallery.com/Packages/AdNoctem.Substrate.PowerShell/0.5.4) | 0.5.4

### Published: 12/20/2026 20:55:41 by MVProwess

Reusable Windows administration APIs with PowerShell commands for registry, networking, security, packages, Office and system operations.

__Downloads__: 0 | __Repository__: https://github.com/adnoctem/substrate

## [Vaporup.Wsl](https://www.powershellgallery.com/Packages/Vaporup.Wsl/0.0.3) | 0.0.3

### Published: 12/20/2026 19:13:37 by Sven Wick <sven.wick@gmx.de>

Update all packages in your WSL instances with one command

__Downloads__: 0 | __Repository__: https://codeberg.org/vaporup/powershell-modules

## [adoscope](https://www.powershellgallery.com/Packages/adoscope/0.17.0) | 0.17.0

### Published: 12/20/2026 18:49:12 by Francesco Marotta

Read-only audit of an Azure DevOps Services organization: security, governance, hygiene and cost findings.

__Downloads__: 0 | __Repository__: https://github.com/cescomar/adoscope

## [365TUNE](https://www.powershellgallery.com/Packages/365TUNE/2.4.1) | 2.4.1

### Published: 12/20/2026 18:06:48 by Metawise Consulting LLC

365TUNE Security & Compliance Connector. Grants, checks and removes the access the 365TUNE assessment needs across Azure, Exchange Online, Teams, Microsoft Graph, Security & Compliance, SharePoint Online and Copilot Studio (Dataverse).

__Downloads__: 445 | __Repository__: https://365tune.com/

## [SubEtha](https://www.powershellgallery.com/Packages/SubEtha/0.7.1) | 0.7.1

### Published: 12/20/2026 15:23:26 by Mark Newton

Shared memory between processes, as PowerShell cmdlets and objects. Rings, queues, channels, locks, atomics, counters and shared collections that several processes on one machine read and write at the same time, each backed by a memory-mapped file that outlives the session that made it. A New- cmdlet makes one and an Open- cmdlet attaches to one another process has already made; the object either one returns carries the operations as methods, and Send-SubEthaItem and Receive-SubEthaItem move items through the pipeline. Bytes cross as byte[] pinned in place rather than copied, and a lock or a hold comes back as an object that releases on Release(), Dispose() or collection. Every cmdlet answers to a shorter name with the SE prefix. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlets are the library, not a wrapper over a command line. Windows x64, Linux x64 and macOS arm64 in one module, on PowerShell 7 and Windows PowerShell 5.1. Source and issues at https://github.com/Variably-Constant/SubEtha; the binding framework at https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/SubEtha

## [Terminal-Icons-Fast](https://www.powershellgallery.com/Packages/Terminal-Icons-Fast/1.1.0) | 1.1.0

### Published: 12/20/2026 14:58:02 by Josh Hills

A fork of Terminal-Icons by Brandon Olin that imports several times faster. Adds file and folder icons to the terminal based on name or extension. Use it in place of Terminal-Icons: do not import both.

__Downloads__: 0 | __Repository__: https://github.com/joshuahills/terminal-icons-fast

## [sqmSQLTool](https://www.powershellgallery.com/Packages/sqmSQLTool/1.9.272.0) | 1.9.272.0

### Published: 12/20/2026 11:02:55 by Uwe Janke

SQL Server administration toolkit built on dbatools. Provides reporting, health checks, maintenance automation and security auditing for SQL Server environments.

__Downloads__: 1,727 | __Repository__: https://github.com/JankeUwe/sqmSQLTool

## [TaffarelJr.ProcessInvocation](https://www.powershellgallery.com/Packages/TaffarelJr.ProcessInvocation/0.1.0) | 0.1.0

### Published: 12/20/2026 10:21:20 by RJ Hollberg

Runs external commands such as git with their output captured, optionally with an environment of their own and a time limit, throwing a clear error when one fails or returning the outcome instead, and hides URL credentials and secret values in what a message could leak.

__Downloads__: 0 | __Repository__: https://github.com/TaffarelJr/powershell-modules

## [TaffarelJr.TestKit](https://www.powershellgallery.com/Packages/TaffarelJr.TestKit/0.1.0) | 0.1.0

### Published: 12/20/2026 05:48:25 by RJ Hollberg

A small test kit for PowerShell test files written as plain scripts rather than Pester blocks: assertions that are counted and printed, a pass and fail count that becomes the file's exit code, and a way to skip a file on purpose.

__Downloads__: 0 | __Repository__: https://github.com/TaffarelJr/powershell-modules

## [MSGraphRestAPI](https://www.powershellgallery.com/Packages/MSGraphRestAPI/0.4.0) | 0.4.0

### Published: 12/20/2026 05:45:30 by Andy

Common Microsoft Graph commands (Entra users, groups, devices, Intune and Autopilot devices) built on plain REST calls through MSGraphRequest, without the Microsoft.Graph SDK.

__Downloads__: 0 | __Repository__: https://github.com/andyval/MSGraphRestAPI

## [PwrBuild](https://www.powershellgallery.com/Packages/PwrBuild/2.0.1) | 2.0.1

### Published: 12/20/2026 05:28:38 by Shoji Labs

Dev scripts to deal with build errors

__Downloads__: 0 | __Repository__: https://github.com/shoji-labs/PwrBuild

## [PwrCortex](https://www.powershellgallery.com/Packages/PwrCortex/0.11.0) | 0.11.0

### Published: 12/20/2026 05:04:23 by Shoji Labs

PwrCortex - Agentic LLM swarm engine for PowerShell. Environment-aware, pipeline-native, claude.md-driven.

__Downloads__: 59 | __Repository__: https://github.com/shoji-labs/PwrCortex

## [PwrSearch](https://www.powershellgallery.com/Packages/PwrSearch/1.2.2) | 1.2.2

### Published: 12/20/2026 05:02:31 by Shoji Labs

Fast directory and file search backed by a native SearchDir.dll, plus a go navigation command.

__Downloads__: 28 | __Repository__: https://github.com/shoji-labs/PwrSearch

## [SmbDoctor](https://www.powershellgallery.com/Packages/SmbDoctor/0.1.0) | 0.1.0

### Published: 12/20/2026 01:47:39 by AShakerQA

Read-only NAS and SMB folder diagnostics from Windows integration hosts.

__Downloads__: 0 | __Repository__: https://github.com/AShakerQA/smb-doctor

## [Persist](https://www.powershellgallery.com/Packages/Persist/0.2.0) | 0.2.0

### Published: 12/20/2026 01:40:41 by Riverheart

Persist provides per-user storage contexts and commands for reading, writing, and removing serialized items.

__Downloads__: 0 | __Repository__: https://github.com/RiverHeart/PowershellStuff/tree/main/src/modules/Persist

## [TaffarelJr.Tally](https://www.powershellgallery.com/Packages/TaffarelJr.Tally/0.2.0) | 0.2.0

### Published: 12/20/2026 01:40:20 by RJ Hollberg

Tagged counters for PowerShell scripts: add to the count of each tag you choose, read every count as a name and a value to sort, total, show or hand to another process, or clear them.

__Downloads__: 0 | __Repository__: https://github.com/TaffarelJr/powershell-modules

## [PwrSvg](https://www.powershellgallery.com/Packages/PwrSvg/1.1.1) | 1.1.1

### Published: 12/20/2026 01:17:46 by Shoji Labs

PowerShell module for rendering SVG files to raw image buffers using SkiaSharp, optimized for terminal and pipeline integration.

__Downloads__: 74 | __Repository__: https://github.com/shoji-labs/PwrSvg

## [ADOpsKit](https://www.powershellgallery.com/Packages/ADOpsKit/1.7.0) | 1.7.0

### Published: 12/20/2026 01:16:17 by K Shankar R Karanth

Active Directory and Entra ID operations toolkit - inventory, health checks, audit reports, and replication topology diagrams. No ADWS dependency for core functions; uses LDAP and repadmin.

__Downloads__: 25 | __Repository__: https://github.com/Karanth1992/ADOpsKit

## [pp2](https://www.powershellgallery.com/Packages/pp2/1.2.1) | 1.2.1

### Published: 12/19/2026 23:56:33 by JohnnRen

PowerShell-based service manager for managing background processes with dependency handling, auto-restart, and monitoring. Inspired by pm2.

__Downloads__: 0 | __Repository__: https://github.com/john-walks-slow/pp2

## [TaffarelJr.FileText](https://www.powershellgallery.com/Packages/TaffarelJr.FileText/0.1.1) | 0.1.1

### Published: 12/19/2026 21:51:05 by RJ Hollberg

Reads a text file with its encoding and line ending, and writes text back in the encoding the file already had. Replaces a token in one file, or in the contents and names under a folder.

__Downloads__: 0 | __Repository__: https://github.com/TaffarelJr/powershell-modules

## [TaffarelJr.ConsoleOutput](https://www.powershellgallery.com/Packages/TaffarelJr.ConsoleOutput/0.1.1) | 0.1.1

### Published: 12/19/2026 21:44:33 by RJ Hollberg

Indent-aware console output for PowerShell scripts: banners, headers, name and value lines, progress lines that end with how it went, and status lines such as failure, success and warning.

__Downloads__: 0 | __Repository__: https://github.com/TaffarelJr/powershell-modules

## [PDS](https://www.powershellgallery.com/Packages/PDS/0.26.11) | 0.26.11

### Published: 12/19/2026 21:02:38 by itmvha

Personal Deploy Script

__Downloads__: 932 | __Repository__: 

## [ElektoCronPosh](https://www.powershellgallery.com/Packages/ElektoCronPosh/1.0.0) | 1.0.0

### Published: 12/19/2026 19:41:36 by JP Negri

A small job scheduler for PowerShell, driven by one XML file with cron expressions. One Task Scheduler task or crontab line runs all the jobs, with timeouts, retries, overlap protection, catch-up after downtime, failure notices, run history, daily logs and business-day calendars. Windows and Linux.

__Downloads__: 0 | __Repository__: https://github.com/elekto-com-br/ElektoCronPosh

## [Office365-Scoutnet-synk](https://www.powershellgallery.com/Packages/Office365-Scoutnet-synk/3.2.1) | 3.2.1

### Published: 12/19/2026 18:58:51 by Karl Thorén <karl.thoren@scouterna.se>

Funktioner för att synkronisera Scoutnet med Microsoft 365.

För mer information, se dokumentationen: https://github.com/Scouterna/Office365-Scoutnet-synk/wiki

Uppgradering från tidigare versioner: https://github.com/Scouterna/Office365-Scoutnet-synk/wiki/Ny-version

__Downloads__: 495 | __Repository__: https://github.com/Scouterna/Office365-Scoutnet-synk

## [ImportDotEnv](https://www.powershellgallery.com/Packages/ImportDotEnv/1.0.2) | 1.0.2

### Published: 12/19/2026 18:14:23 by Daniel de Souza

Hierarchical .env file management for PowerShell with directory-aware loading/unloading

__Downloads__: 350 | __Repository__: https://github.com/CosmicDNA/ImportDotEnv

## [ModuleManager](https://www.powershellgallery.com/Packages/ModuleManager/1.2.0) | 1.2.0

### Published: 12/19/2026 17:43:32 by Mark Wragg

Understand and manage your installed PowerShell modules from the command line or a cross-platform terminal UI (modman). See every installed version and where it lives, check for updates in parallel, and update, uninstall or clean up old versions. Dependency-aware: it will not remove versions other modules need (such as those the Az rollup pins), updates dependencies first, and warns when a loaded module is too old. Works with PSResourceGet or PowerShellGet on Windows PowerShell 5.1 and PowerShell 7 on Windows, Linux and macOS.

__Downloads__: 0 | __Repository__: https://github.com/markwragg/PowerShell-ModuleManager

## [Posh-ACME.net46](https://www.powershellgallery.com/Packages/Posh-ACME.net46/4.37.1) | 4.37.1

### Published: 12/19/2026 16:28:51 by Ryan Bolger

ACME protocol client for obtaining certificates using Let''s Encrypt (or other ACME compliant CA)
This is a custom build intended allow compatibility with .NET 4.6.1. It should not be used with PowerShell Core and you should only attempt to use RSA based key options.

__Downloads__: 7,708 | __Repository__: https://github.com/rmbolger/Posh-ACME

## [Posh-ACME](https://www.powershellgallery.com/Packages/Posh-ACME/4.37.1) | 4.37.1

### Published: 12/19/2026 16:27:30 by Ryan Bolger

ACME protocol client for obtaining certificates using Let's Encrypt (or other ACME compliant CA)

__Downloads__: 3,436,205 | __Repository__: https://github.com/rmbolger/Posh-ACME

## [Bylaw](https://www.powershellgallery.com/Packages/Bylaw/1.4.0) | 1.4.0

### Published: 12/19/2026 15:29:22 by Mark Wragg

A Pester-style PowerShell DSL that compiles desired-state policy descriptions to Azure Policy definition JSON (EPAC-compatible).

__Downloads__: 0 | __Repository__: https://github.com/markwragg/PowerShell-Bylaw

## [WindowsFever](https://www.powershellgallery.com/Packages/WindowsFever/1.3.1) | 1.3.1

### Published: 12/19/2026 15:27:52 by Claudio Spizzi

PowerShell Module with additional custom functions and cmdlets related to Windows.

__Downloads__: 1,299 | __Repository__: https://github.com/claudiospizzi/WindowsFever

## [MSAL.Essentials](https://www.powershellgallery.com/Packages/MSAL.Essentials/1.5.2) | 1.5.2

### Published: 12/19/2026 14:30:15 by Hitboo

Lightweight wrapper around the Microsoft Authentication Library (MSAL.NET) to get Microsoft Entra ID access tokens in Windows PowerShell 5.1 and PowerShell 7.

__Downloads__: 0 | __Repository__: https://github.com/Hitboo/MSAL.Essentials

## [GliderUI.Server.linux-arm64](https://www.powershellgallery.com/Packages/GliderUI.Server.linux-arm64/0.8.0) | 0.8.0

### Published: 12/19/2026 12:04:52 by mdgrs-mei

Server binaries for GliderUI module

__Downloads__: 0 | __Repository__: https://github.com/mdgrs-mei/GliderUI

## [GliderUI.Server.linux-x64](https://www.powershellgallery.com/Packages/GliderUI.Server.linux-x64/0.8.0) | 0.8.0

### Published: 12/19/2026 12:04:43 by mdgrs-mei

Server binaries for GliderUI module

__Downloads__: 0 | __Repository__: https://github.com/mdgrs-mei/GliderUI

## [GliderUI.Server.osx-arm64](https://www.powershellgallery.com/Packages/GliderUI.Server.osx-arm64/0.8.0) | 0.8.0

### Published: 12/19/2026 12:04:34 by mdgrs-mei

Server binaries for GliderUI module

__Downloads__: 0 | __Repository__: https://github.com/mdgrs-mei/GliderUI

## [GliderUI.Server.win-arm64](https://www.powershellgallery.com/Packages/GliderUI.Server.win-arm64/0.8.0) | 0.8.0

### Published: 12/19/2026 12:04:24 by mdgrs-mei

Server binaries for GliderUI module

__Downloads__: 0 | __Repository__: https://github.com/mdgrs-mei/GliderUI

## [GliderUI.Server.win-x64](https://www.powershellgallery.com/Packages/GliderUI.Server.win-x64/0.8.0) | 0.8.0

### Published: 12/19/2026 12:04:15 by mdgrs-mei

Server binaries for GliderUI module

__Downloads__: 0 | __Repository__: https://github.com/mdgrs-mei/GliderUI

*Updated: Tuesday, 22 December 2026 17:16:19 UTC*
