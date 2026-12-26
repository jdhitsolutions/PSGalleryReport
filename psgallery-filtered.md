# Latest from the PowerShell Gallery Filtered
![PS](images/powershell-emoji.png)

These are the latest 250 modules published to the [PowerShell Gallery](https://powershellgallery.org). Azure and AWS modules published by Microsoft and Amazon have been __excluded__ from this report. The newest modules are listed first. Use `Import-Module` to install them or check the online repository for more information.

## [Devdeer.Caf](https://www.powershellgallery.com/Packages/Devdeer.Caf/1.0.1) | 1.0.1

### Published: 12/26/2026 14:59:04 by DEVDEER

This package contains functionality to prepare and manage Microsoft Azure Tenants aligned to Microsoft Cloud Adoption Framework.

__Downloads__: 5,746 | __Repository__: https://docs.devdeer.io/caf/devdeer-caf-overview.html

## [HGPM](https://www.powershellgallery.com/Packages/HGPM/0.5.0) | 0.5.0

### Published: 12/26/2026 14:16:48 by JM2K69 NicolasBn

Consoles like GPMC and Active Directory Users and Computers for Samba AD and Windows AD, on Windows and Linux (PowerShell 7 and Avalonia): the GPOs of a domain, their links, settings (administrative templates, security settings, preferences), security filtering, backups, recycle bin, templates, drift from their approved version, and an approval workflow built on the rights of the domain; its users, groups and computers, LAPS, password policies, delegation by roles, DNS, DHCP and sites.

__Downloads__: 0 | __Repository__: https://jm2k69.github.io/PSGPOTools/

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

## [DnsClientX](https://www.powershellgallery.com/Packages/DnsClientX/2.3.4) | 2.3.4

### Published: 12/26/2026 14:02:40 by Przemyslaw Klys

DnsClientX is PowerShell module that allows you to query DNS servers for information. It supports DNS over UDP, TCP and DNS over HTTPS (DoH) and DNS over TLS (DoT). It supports multiple types of DNS queries and can be used to query public DNS servers, private DNS servers and has built-in DNS Providers.

__Downloads__: 946 | __Repository__: https://github.com/EvotecIT/DnsClientX

## [ClipOut](https://www.powershellgallery.com/Packages/ClipOut/0.6.0) | 0.6.0

### Published: 12/26/2026 14:00:46 by Arth

Copies the output of the last command (or of the whole session) to the clipboard without running anything again. Type cot, or press Alt+C. Formerly ClipLast.

__Downloads__: 0 | __Repository__: https://github.com/4i8/ClipOut

## [ITOpsKit](https://www.powershellgallery.com/Packages/ITOpsKit/1.0.4) | 1.0.4

### Published: 12/26/2026 12:24:10 by Ahmed Samir

Three read-only Windows checks a support engineer runs first: a machine health snapshot, an event log digest grouped by source, and a pending-reboot test that says which check proved it. No writes, no dependencies, no telemetry. This is the free part of the ITOpsKit packs. The full Windows Maintenance, Active Directory and File Server Access Audit packs are at https://samirwave838.gumroad.com

__Downloads__: 0 | __Repository__: https://samirwave838.gumroad.com/

## [DastaExcelInspector](https://www.powershellgallery.com/Packages/DastaExcelInspector/0.1.0) | 0.1.0

### Published: 12/26/2026 12:21:53 by DASTA GmbH

Check local XLSX exports for hidden sheets, columns, rows and cell notes. Returns per-file counts and incomplete checks. Requires Python 3.10+ and dasta-excel-inspector 0.1.0.

__Downloads__: 0 | __Repository__: https://www.dasta-gmbh.de/en/insights/excel-inspector/#powershell

## [DA.Library](https://www.powershellgallery.com/Packages/DA.Library/0.0.23) | 0.0.23

### Published: 12/26/2026 11:25:18 by Michael S. Clark

Wrapper and utility library for app and API endpoints for Dundee and Angus College Azure App Services

__Downloads__: 0 | __Repository__: 

## [TheColdWorld.PowerShell.Wslc](https://www.powershellgallery.com/Packages/TheColdWorld.PowerShell.Wslc/1.0.0) | 1.0.0

### Published: 12/26/2026 09:37:07 by TheColdWorld

PowerShell-style session, image, and container commands around the WSLC SDK (Microsoft.WSL.Containers).

__Downloads__: 0 | __Repository__: https://github.com/TheColdWorld/TheColdWorld.PowerShell.Wslc

## [WindmillClient](https://www.powershellgallery.com/Packages/WindmillClient/1.921.2) | 1.921.2

### Published: 12/26/2026 09:15:04 by Windmill Labs

Client for the Windmill platform.

__Downloads__: 17,324 | __Repository__: https://github.com/windmill-labs/windmill/tree/main/powershell-client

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

## [DataAgent.Test](https://www.powershellgallery.com/Packages/DataAgent.Test/0.13.1) | 0.13.1

### Published: 12/25/2026 22:53:58 by Roy Ashbrook

Optional synthetic CSV exercise for DataAgent.

__Downloads__: 0 | __Repository__: https://github.com/royashbrook/DataAgent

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

## [PsBash](https://www.powershellgallery.com/Packages/PsBash/0.15.15) | 0.15.15

### Published: 12/25/2026 19:52:47 by Andy Brummer

Real bash commands for PowerShell with typed objects. 76 commands (ls, grep, sort, awk, sed, jq, find, ps, du, tar, etc.) that accept real bash flags and return structured PowerShell objects while producing identical text output. Pipeline bridge pattern preserves typed objects through grep, sort, head, tail.

__Downloads__: 759 | __Repository__: https://github.com/standardbeagle/ps-bash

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

## [PSDataRepository.Providers.MongoDB](https://www.powershellgallery.com/Packages/PSDataRepository.Providers.MongoDB/1.1.0) | 1.1.0

### Published: 12/25/2026 11:10:07 by i-System

MongoDB collection storage provider extension for the PSDataRepository PowerShell module. Delivery package: install it, then run Install-PSDataRepositoryExtension -FromModule PSDataRepository.Providers.MongoDB.

__Downloads__: 0 | __Repository__: https://github.com/ondrejkracmar/PSDataRepository

## [SnapshotVM](https://www.powershellgallery.com/Packages/SnapshotVM/1.0.1) | 1.0.1

### Published: 12/25/2026 10:09:03 by Abdoulaye Ndao

Snapshot every disk (OS and data) of an Azure VM in a few steps, from a window or the console. Finds the VM in every visible subscription with Azure Resource Graph, names each snapshot consistently, copies and computes tags from configurable rules, disables network access by default, asks for confirmation and writes a CSV report. Supports -WhatIf. Not a backup solution: for scheduled or multi-disk consistent backups, use Azure Backup or VM restore points.

__Downloads__: 0 | __Repository__: https://github.com/abdoulayendao007/azure-vm-snapshot

## [PSSailpoint](https://www.powershellgallery.com/Packages/PSSailpoint/2.1.110) | 2.1.110

### Published: 12/25/2026 08:19:35 by Sailpoint Developer Relations

PSSailpoint - the PowerShell module for IdentityNow

__Downloads__: 28,212 | __Repository__: 

## [PSSailpoint.NERMV2025](https://www.powershellgallery.com/Packages/PSSailpoint.NERMV2025/2.1.110) | 2.1.110

### Published: 12/25/2026 08:18:15 by OpenAPI Generator Team

PSSailpoint.NERMV2025 - the PowerShell module for NERM API v2025

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.NERM](https://www.powershellgallery.com/Packages/PSSailpoint.NERM/2.1.110) | 2.1.110

### Published: 12/25/2026 08:18:12 by OpenAPI Generator Team

PSSailpoint.NERM - the PowerShell module for NERM API

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.Workflows](https://www.powershellgallery.com/Packages/PSSailpoint.Workflows/2.1.110) | 2.1.110

### Published: 12/25/2026 08:18:08 by OpenAPI Generator Team

PSSailpoint.Workflows - the PowerShell module for SailPoint Identity Security API - Workflows

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.WorkReassignment](https://www.powershellgallery.com/Packages/PSSailpoint.WorkReassignment/2.1.110) | 2.1.110

### Published: 12/25/2026 08:18:05 by OpenAPI Generator Team

PSSailpoint.WorkReassignment - the PowerShell module for SailPoint Identity Security API - Work Reassignment

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.UiMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.UiMetadata/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:56 by OpenAPI Generator Team

PSSailpoint.UiMetadata - the PowerShell module for SailPoint Identity Security API - UI Metadata

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Triggers](https://www.powershellgallery.com/Packages/PSSailpoint.Triggers/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:53 by OpenAPI Generator Team

PSSailpoint.Triggers - the PowerShell module for SailPoint Identity Security API - Triggers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Transforms](https://www.powershellgallery.com/Packages/PSSailpoint.Transforms/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:49 by OpenAPI Generator Team

PSSailpoint.Transforms - the PowerShell module for SailPoint Identity Security API - Transforms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TenantContext](https://www.powershellgallery.com/Packages/PSSailpoint.TenantContext/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:46 by OpenAPI Generator Team

PSSailpoint.TenantContext - the PowerShell module for SailPoint Identity Security API - Tenant Context

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Tenant](https://www.powershellgallery.com/Packages/PSSailpoint.Tenant/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:43 by OpenAPI Generator Team

PSSailpoint.Tenant - the PowerShell module for SailPoint Identity Security API - Tenant

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TaskManagement](https://www.powershellgallery.com/Packages/PSSailpoint.TaskManagement/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:40 by OpenAPI Generator Team

PSSailpoint.TaskManagement - the PowerShell module for SailPoint Identity Security API - Task Management

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Tags](https://www.powershellgallery.com/Packages/PSSailpoint.Tags/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:37 by OpenAPI Generator Team

PSSailpoint.Tags - the PowerShell module for SailPoint Identity Security API - Tags

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.TaggedObjects](https://www.powershellgallery.com/Packages/PSSailpoint.TaggedObjects/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:34 by OpenAPI Generator Team

PSSailpoint.TaggedObjects - the PowerShell module for SailPoint Identity Security API - Tagged Objects

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SourceUsages](https://www.powershellgallery.com/Packages/PSSailpoint.SourceUsages/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:21 by OpenAPI Generator Team

PSSailpoint.SourceUsages - the PowerShell module for SailPoint Identity Security API - Source Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SodViolations](https://www.powershellgallery.com/Packages/PSSailpoint.SodViolations/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:18 by OpenAPI Generator Team

PSSailpoint.SodViolations - the PowerShell module for SailPoint Identity Security API - SOD Violations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.SodPolicies/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:15 by OpenAPI Generator Team

PSSailpoint.SodPolicies - the PowerShell module for SailPoint Identity Security API - SOD Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodControls](https://www.powershellgallery.com/Packages/PSSailpoint.SodControls/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:11 by OpenAPI Generator Team

PSSailpoint.SodControls - the PowerShell module for SailPoint Identity Security API - SOD Controls

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.SimIntegrations](https://www.powershellgallery.com/Packages/PSSailpoint.SimIntegrations/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:08 by OpenAPI Generator Team

PSSailpoint.SimIntegrations - the PowerShell module for SailPoint Identity Security API - SIM Integrations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SharedSignalsFrameworkSsf](https://www.powershellgallery.com/Packages/PSSailpoint.SharedSignalsFrameworkSsf/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:05 by OpenAPI Generator Team

PSSailpoint.SharedSignalsFrameworkSsf - the PowerShell module for SailPoint Identity Security API - Shared Signals Framework (SSF)

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ServiceDeskIntegration](https://www.powershellgallery.com/Packages/PSSailpoint.ServiceDeskIntegration/2.1.110) | 2.1.110

### Published: 12/25/2026 08:17:01 by OpenAPI Generator Team

PSSailpoint.ServiceDeskIntegration - the PowerShell module for SailPoint Identity Security API - Service Desk Integration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SearchAttributeConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.SearchAttributeConfiguration/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:53 by OpenAPI Generator Team

PSSailpoint.SearchAttributeConfiguration - the PowerShell module for SailPoint Identity Security API - Search Attribute Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Search](https://www.powershellgallery.com/Packages/PSSailpoint.Search/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:51 by OpenAPI Generator Team

PSSailpoint.Search - the PowerShell module for SailPoint Identity Security API - Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ScheduledSearch](https://www.powershellgallery.com/Packages/PSSailpoint.ScheduledSearch/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:47 by OpenAPI Generator Team

PSSailpoint.ScheduledSearch - the PowerShell module for SailPoint Identity Security API - Scheduled Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SavedSearch](https://www.powershellgallery.com/Packages/PSSailpoint.SavedSearch/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:44 by OpenAPI Generator Team

PSSailpoint.SavedSearch - the PowerShell module for SailPoint Identity Security API - Saved Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Roles](https://www.powershellgallery.com/Packages/PSSailpoint.Roles/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:41 by OpenAPI Generator Team

PSSailpoint.Roles - the PowerShell module for SailPoint Identity Security API - Roles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RolePropagation](https://www.powershellgallery.com/Packages/PSSailpoint.RolePropagation/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:38 by OpenAPI Generator Team

PSSailpoint.RolePropagation - the PowerShell module for SailPoint Identity Security API - Role Propagation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RoleInsights](https://www.powershellgallery.com/Packages/PSSailpoint.RoleInsights/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:35 by OpenAPI Generator Team

PSSailpoint.RoleInsights - the PowerShell module for SailPoint Identity Security API - Role Insights

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReportsDataExtraction](https://www.powershellgallery.com/Packages/PSSailpoint.ReportsDataExtraction/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:28 by OpenAPI Generator Team

PSSailpoint.ReportsDataExtraction - the PowerShell module for SailPoint Identity Security API - Reports Data Extraction

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReminderEscalations](https://www.powershellgallery.com/Packages/PSSailpoint.ReminderEscalations/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:25 by OpenAPI Generator Team

PSSailpoint.ReminderEscalations - the PowerShell module for SailPoint Identity Security API - Reminder Escalations

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicMachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicMachineIdentities/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:23 by OpenAPI Generator Team

PSSailpoint.PublicMachineIdentities - the PowerShell module for SailPoint Identity Security API - Public Machine Identities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicIdentitiesConfig](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentitiesConfig/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:19 by OpenAPI Generator Team

PSSailpoint.PublicIdentitiesConfig - the PowerShell module for SailPoint Identity Security API - Public Identities Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PublicIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentities/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:16 by OpenAPI Generator Team

PSSailpoint.PublicIdentities - the PowerShell module for SailPoint Identity Security API - Public Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PrivilegeCriteria](https://www.powershellgallery.com/Packages/PSSailpoint.PrivilegeCriteria/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:09 by OpenAPI Generator Team

PSSailpoint.PrivilegeCriteria - the PowerShell module for SailPoint Identity Security API - Privilege Criteria

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PersonalAccessTokens](https://www.powershellgallery.com/Packages/PSSailpoint.PersonalAccessTokens/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:06 by OpenAPI Generator Team

PSSailpoint.PersonalAccessTokens - the PowerShell module for SailPoint Identity Security API - Personal Access Tokens

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordSyncGroups](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordSyncGroups/2.1.110) | 2.1.110

### Published: 12/25/2026 08:16:03 by OpenAPI Generator Team

PSSailpoint.PasswordSyncGroups - the PowerShell module for SailPoint Identity Security API - Password Sync Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordManagement](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordManagement/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:56 by OpenAPI Generator Team

PSSailpoint.PasswordManagement - the PowerShell module for SailPoint Identity Security API - Password Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordDictionary](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordDictionary/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:53 by OpenAPI Generator Team

PSSailpoint.PasswordDictionary - the PowerShell module for SailPoint Identity Security API - Password Dictionary

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordConfiguration/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:50 by OpenAPI Generator Team

PSSailpoint.PasswordConfiguration - the PowerShell module for SailPoint Identity Security API - Password Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Notifications](https://www.powershellgallery.com/Packages/PSSailpoint.Notifications/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:38 by OpenAPI Generator Team

PSSailpoint.Notifications - the PowerShell module for SailPoint Identity Security API - Notifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.NonEmployeeLifecycleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.NonEmployeeLifecycleManagement/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:34 by OpenAPI Generator Team

PSSailpoint.NonEmployeeLifecycleManagement - the PowerShell module for SailPoint Identity Security API - Non-Employee Lifecycle Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusters](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusters/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:23 by OpenAPI Generator Team

PSSailpoint.ManagedClusters - the PowerShell module for SailPoint Identity Security API - Managed Clusters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClients](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClients/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:17 by OpenAPI Generator Team

PSSailpoint.ManagedClients - the PowerShell module for SailPoint Identity Security API - Managed Clients

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineMappingMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineMappingMetadata/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:14 by OpenAPI Generator Team

PSSailpoint.MachineMappingMetadata - the PowerShell module for SailPoint Identity Security API - Machine Mapping Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentities/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:04 by OpenAPI Generator Team

PSSailpoint.MachineIdentities - the PowerShell module for SailPoint Identity Security API - Machine Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineClassificationConfig](https://www.powershellgallery.com/Packages/PSSailpoint.MachineClassificationConfig/2.1.110) | 2.1.110

### Published: 12/25/2026 08:15:01 by OpenAPI Generator Team

PSSailpoint.MachineClassificationConfig - the PowerShell module for SailPoint Identity Security API - Machine Classification Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccounts](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccounts/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:58 by OpenAPI Generator Team

PSSailpoint.MachineAccounts - the PowerShell module for SailPoint Identity Security API - Machine Accounts

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountMappings](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountMappings/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:49 by OpenAPI Generator Team

PSSailpoint.MachineAccountMappings - the PowerShell module for SailPoint Identity Security API - Machine Account Mappings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountCreationRequest](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountCreationRequest/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:46 by OpenAPI Generator Team

PSSailpoint.MachineAccountCreationRequest - the PowerShell module for SailPoint Identity Security API - Machine Account Creation Request

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.LifecycleStates](https://www.powershellgallery.com/Packages/PSSailpoint.LifecycleStates/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:40 by OpenAPI Generator Team

PSSailpoint.LifecycleStates - the PowerShell module for SailPoint Identity Security API - Lifecycle States

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Launchers](https://www.powershellgallery.com/Packages/PSSailpoint.Launchers/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:36 by OpenAPI Generator Team

PSSailpoint.Launchers - the PowerShell module for SailPoint Identity Security API - Launchers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivations](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivations/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:33 by OpenAPI Generator Team

PSSailpoint.JitActivations - the PowerShell module for SailPoint Identity Security API - JIT Activations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivationConvert](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivationConvert/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:30 by OpenAPI Generator Team

PSSailpoint.JitActivationConvert - the PowerShell module for SailPoint Identity Security API - JIT Activation Convert

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.JitAccess](https://www.powershellgallery.com/Packages/PSSailpoint.JitAccess/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:25 by OpenAPI Generator Team

PSSailpoint.JitAccess - the PowerShell module for SailPoint Identity Security API - JIT Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Intelligence](https://www.powershellgallery.com/Packages/PSSailpoint.Intelligence/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:22 by OpenAPI Generator Team

PSSailpoint.Intelligence - the PowerShell module for SailPoint Identity Security API - Intelligence

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.IdentityAttributes](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityAttributes/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:13 by OpenAPI Generator Team

PSSailpoint.IdentityAttributes - the PowerShell module for SailPoint Identity Security API - Identity Attributes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Icons](https://www.powershellgallery.com/Packages/PSSailpoint.Icons/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:07 by OpenAPI Generator Team

PSSailpoint.Icons - the PowerShell module for SailPoint Identity Security API - Icons

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRecommendations/2.1.110) | 2.1.110

### Published: 12/25/2026 08:14:00 by OpenAPI Generator Team

PSSailpoint.IaiRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiPeerGroupStrategies](https://www.powershellgallery.com/Packages/PSSailpoint.IaiPeerGroupStrategies/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:56 by OpenAPI Generator Team

PSSailpoint.IaiPeerGroupStrategies - the PowerShell module for SailPoint Identity Security API - IAI Peer Group Strategies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiOutliers](https://www.powershellgallery.com/Packages/PSSailpoint.IaiOutliers/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:53 by OpenAPI Generator Team

PSSailpoint.IaiOutliers - the PowerShell module for SailPoint Identity Security API - IAI Outliers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiAccessRequestRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiAccessRequestRecommendations/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:46 by OpenAPI Generator Team

PSSailpoint.IaiAccessRequestRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Access Request Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.HumanAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountSubtypes/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:43 by OpenAPI Generator Team

PSSailpoint.HumanAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Human Account Subtypes

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.HumanAccountRequests](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountRequests/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:40 by OpenAPI Generator Team

PSSailpoint.HumanAccountRequests - the PowerShell module for SailPoint Identity Security API - Human Account Requests

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GovernanceGroups](https://www.powershellgallery.com/Packages/PSSailpoint.GovernanceGroups/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:38 by OpenAPI Generator Team

PSSailpoint.GovernanceGroups - the PowerShell module for SailPoint Identity Security API - Governance Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.GovCertification](https://www.powershellgallery.com/Packages/PSSailpoint.GovCertification/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:35 by OpenAPI Generator Team

PSSailpoint.GovCertification - the PowerShell module for SailPoint Identity Security API - Next Generation Certification Campaigns

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GlobalTenantSecuritySettings](https://www.powershellgallery.com/Packages/PSSailpoint.GlobalTenantSecuritySettings/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:32 by OpenAPI Generator Team

PSSailpoint.GlobalTenantSecuritySettings - the PowerShell module for SailPoint Identity Security API - Global Tenant Security Settings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.GenericRequestApprovalConfig](https://www.powershellgallery.com/Packages/PSSailpoint.GenericRequestApprovalConfig/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:29 by OpenAPI Generator Team

PSSailpoint.GenericRequestApprovalConfig - the PowerShell module for SailPoint Identity Security API - Generic Request Approval Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Generic](https://www.powershellgallery.com/Packages/PSSailpoint.Generic/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:25 by OpenAPI Generator Team

PSSailpoint.Generic - the PowerShell module for SailPoint Identity Security API - Generic

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Entitlements](https://www.powershellgallery.com/Packages/PSSailpoint.Entitlements/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:22 by OpenAPI Generator Team

PSSailpoint.Entitlements - the PowerShell module for SailPoint Identity Security API - Entitlements

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.EntitlementConnections](https://www.powershellgallery.com/Packages/PSSailpoint.EntitlementConnections/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:18 by OpenAPI Generator Team

PSSailpoint.EntitlementConnections - the PowerShell module for SailPoint Identity Security API - Entitlement Connections

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Devices](https://www.powershellgallery.com/Packages/PSSailpoint.Devices/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:12 by OpenAPI Generator Team

PSSailpoint.Devices - the PowerShell module for SailPoint Identity Security API - Devices

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.DeclassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.DeclassifySource/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:09 by OpenAPI Generator Team

PSSailpoint.DeclassifySource - the PowerShell module for SailPoint Identity Security API - Declassify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataSegmentation](https://www.powershellgallery.com/Packages/PSSailpoint.DataSegmentation/2.1.110) | 2.1.110

### Published: 12/25/2026 08:13:06 by OpenAPI Generator Team

PSSailpoint.DataSegmentation - the PowerShell module for SailPoint Identity Security API - Data Segmentation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomUserLevels](https://www.powershellgallery.com/Packages/PSSailpoint.CustomUserLevels/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:58 by OpenAPI Generator Team

PSSailpoint.CustomUserLevels - the PowerShell module for SailPoint Identity Security API - Custom User Levels

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomPasswordInstructions](https://www.powershellgallery.com/Packages/PSSailpoint.CustomPasswordInstructions/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:54 by OpenAPI Generator Team

PSSailpoint.CustomPasswordInstructions - the PowerShell module for SailPoint Identity Security API - Custom Password Instructions

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomForms](https://www.powershellgallery.com/Packages/PSSailpoint.CustomForms/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:50 by OpenAPI Generator Team

PSSailpoint.CustomForms - the PowerShell module for SailPoint Identity Security API - Custom Forms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Credentials](https://www.powershellgallery.com/Packages/PSSailpoint.Credentials/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:47 by OpenAPI Generator Team

PSSailpoint.Credentials - the PowerShell module for SailPoint Identity Security API - Credentials

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Connectors](https://www.powershellgallery.com/Packages/PSSailpoint.Connectors/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:43 by OpenAPI Generator Team

PSSailpoint.Connectors - the PowerShell module for SailPoint Identity Security API - Connectors

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorRuleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorRuleManagement/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:40 by OpenAPI Generator Team

PSSailpoint.ConnectorRuleManagement - the PowerShell module for SailPoint Identity Security API - Connector Rule Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorCustomizers](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorCustomizers/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:37 by OpenAPI Generator Team

PSSailpoint.ConnectorCustomizers - the PowerShell module for SailPoint Identity Security API - Connector Customizers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConfigurationHub](https://www.powershellgallery.com/Packages/PSSailpoint.ConfigurationHub/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:33 by OpenAPI Generator Team

PSSailpoint.ConfigurationHub - the PowerShell module for SailPoint Identity Security API - Configuration Hub

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ClassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.ClassifySource/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:30 by OpenAPI Generator Team

PSSailpoint.ClassifySource - the PowerShell module for SailPoint Identity Security API - Classify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Certifications](https://www.powershellgallery.com/Packages/PSSailpoint.Certifications/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:26 by OpenAPI Generator Team

PSSailpoint.Certifications - the PowerShell module for SailPoint Identity Security API - Certifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationSummaries](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationSummaries/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:23 by OpenAPI Generator Team

PSSailpoint.CertificationSummaries - the PowerShell module for SailPoint Identity Security API - Certification Summaries

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationCampaignFilters](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationCampaignFilters/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:16 by OpenAPI Generator Team

PSSailpoint.CertificationCampaignFilters - the PowerShell module for SailPoint Identity Security API - Certification Campaign Filters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Capabilities](https://www.powershellgallery.com/Packages/PSSailpoint.Capabilities/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:12 by OpenAPI Generator Team

PSSailpoint.Capabilities - the PowerShell module for SailPoint Identity Security API - Capabilities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.BusinessApplications](https://www.powershellgallery.com/Packages/PSSailpoint.BusinessApplications/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:09 by OpenAPI Generator Team

PSSailpoint.BusinessApplications - the PowerShell module for SailPoint Identity Security API - Business Applications

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Branding](https://www.powershellgallery.com/Packages/PSSailpoint.Branding/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:06 by OpenAPI Generator Team

PSSailpoint.Branding - the PowerShell module for SailPoint Identity Security API - Branding

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthUsers](https://www.powershellgallery.com/Packages/PSSailpoint.AuthUsers/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:03 by OpenAPI Generator Team

PSSailpoint.AuthUsers - the PowerShell module for SailPoint Identity Security API - Auth Users

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthProfile](https://www.powershellgallery.com/Packages/PSSailpoint.AuthProfile/2.1.110) | 2.1.110

### Published: 12/25/2026 08:12:00 by OpenAPI Generator Team

PSSailpoint.AuthProfile - the PowerShell module for SailPoint Identity Security API - Auth Profile

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Apps](https://www.powershellgallery.com/Packages/PSSailpoint.Apps/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:57 by OpenAPI Generator Team

PSSailpoint.Apps - the PowerShell module for SailPoint Identity Security API - Apps

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Approvals](https://www.powershellgallery.com/Packages/PSSailpoint.Approvals/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:53 by OpenAPI Generator Team

PSSailpoint.Approvals - the PowerShell module for SailPoint Identity Security API - Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApplicationDiscovery](https://www.powershellgallery.com/Packages/PSSailpoint.ApplicationDiscovery/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:50 by OpenAPI Generator Team

PSSailpoint.ApplicationDiscovery - the PowerShell module for SailPoint Identity Security API - Application Discovery

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApiUsage](https://www.powershellgallery.com/Packages/PSSailpoint.ApiUsage/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:46 by OpenAPI Generator Team

PSSailpoint.ApiUsage - the PowerShell module for SailPoint Identity Security API - Api Usage

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Accounts](https://www.powershellgallery.com/Packages/PSSailpoint.Accounts/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:42 by OpenAPI Generator Team

PSSailpoint.Accounts - the PowerShell module for SailPoint Identity Security API - Accounts

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountUsages](https://www.powershellgallery.com/Packages/PSSailpoint.AccountUsages/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:39 by OpenAPI Generator Team

PSSailpoint.AccountUsages - the PowerShell module for SailPoint Identity Security API - Account Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountRequestConfig](https://www.powershellgallery.com/Packages/PSSailpoint.AccountRequestConfig/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:35 by OpenAPI Generator Team

PSSailpoint.AccountRequestConfig - the PowerShell module for SailPoint Identity Security API - Account Request Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.AccountDeletionRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccountDeletionRequests/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:32 by OpenAPI Generator Team

PSSailpoint.AccountDeletionRequests - the PowerShell module for SailPoint Identity Security API - Account Deletion Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountAggregations](https://www.powershellgallery.com/Packages/PSSailpoint.AccountAggregations/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:29 by OpenAPI Generator Team

PSSailpoint.AccountAggregations - the PowerShell module for SailPoint Identity Security API - Account Aggregations

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountActivities](https://www.powershellgallery.com/Packages/PSSailpoint.AccountActivities/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:25 by OpenAPI Generator Team

PSSailpoint.AccountActivities - the PowerShell module for SailPoint Identity Security API - Account Activities

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequests/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:22 by OpenAPI Generator Team

PSSailpoint.AccessRequests - the PowerShell module for SailPoint Identity Security API - Access Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestIdentityMetrics](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestIdentityMetrics/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:17 by OpenAPI Generator Team

PSSailpoint.AccessRequestIdentityMetrics - the PowerShell module for SailPoint Identity Security API - Access Request Identity Metrics

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestApprovals](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestApprovals/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:14 by OpenAPI Generator Team

PSSailpoint.AccessRequestApprovals - the PowerShell module for SailPoint Identity Security API - Access Request Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.AccessProfiles/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:09 by OpenAPI Generator Team

PSSailpoint.AccessProfiles - the PowerShell module for SailPoint Identity Security API - Access Profiles

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessModelMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.AccessModelMetadata/2.1.110) | 2.1.110

### Published: 12/25/2026 08:11:05 by OpenAPI Generator Team

PSSailpoint.AccessModelMetadata - the PowerShell module for SailPoint Identity Security API - Access Model Metadata

__Downloads__: 8 | __Repository__: 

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

## [GenXdev.PWA](https://www.powershellgallery.com/Packages/GenXdev.PWA/3.45.0) | 3.45.0

### Published: 12/24/2026 23:49:43 by genXdev

A PowerShell module for creating Progressive Web Applications.

__Downloads__: 0 | __Repository__: https://powershell.genxdev.net/#GenXdev.PWA

## [GenXdev](https://www.powershellgallery.com/Packages/GenXdev/3.45.0) | 3.45.0

### Published: 12/24/2026 23:48:28 by genXdev

An all-in-one PowerShell toolkit combining AI, browser automation, media control, databases, and Windows utilities into one module.

__Downloads__: 883 | __Repository__: https://powershell.genxdev.net/#GenXdev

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

## [Wharfkey](https://www.powershellgallery.com/Packages/Wharfkey/2.0.1) | 2.0.1

### Published: 12/24/2026 19:56:24 by Junaid Ahmed

One local page for your Podman, Docker and Kubernetes apps: start, stop, open, manage images and compose projects, and find test logins. Start it with Start-Wharfkey.

__Downloads__: 0 | __Repository__: https://github.com/jahmed-cloud/wharfkey

## [SqlServerCveReport](https://www.powershellgallery.com/Packages/SqlServerCveReport/1.0.1) | 1.0.1

### Published: 12/24/2026 19:19:25 by Louis Tochon

Classifies the SQL Server CVEs of a Patch Tuesday by Microsoft's Exploitability Index and writes an offline HTML report, a CSV and a log.

__Downloads__: 0 | __Repository__: https://github.com/Ltochon/sqlserver-CVE-report

## [macss-devops](https://www.powershellgallery.com/Packages/macss-devops/10.5.0) | 10.5.0

### Published: 12/24/2026 18:37:19 by ccisne.dev

Automation and deployment toolkit for DevOps workflows across Flutter, Node.js, Dart, SQL Server, PostgreSQL, Oracle, Cloud Run, and repository governance.

__Downloads__: 74 | __Repository__: https://github.com/ccisnedev/PSDevOps

## [IPv4Toolbox](https://www.powershellgallery.com/Packages/IPv4Toolbox/0.10.0) | 0.10.0

### Published: 12/24/2026 17:09:24 by Robert M. Toups Jr.

Module to assist in the manipulation of IPv4 Addresses and Subnets.

__Downloads__: 33,804 | __Repository__: https://github.com/roberttoups/IPv4Toolbox

## [HyperShell](https://www.powershellgallery.com/Packages/HyperShell/0.1.4.1) | 0.1.4.1

### Published: 12/24/2026 17:02:47 by SoftIron

HyperShell

__Downloads__: 51 | __Repository__: 

## [InTUI](https://www.powershellgallery.com/Packages/InTUI/1.1.0) | 1.1.0

### Published: 12/24/2026 16:11:46 by jorgeasaurus

Intune TUI - A terminal UI for Microsoft Intune management via Graph API

__Downloads__: 128 | __Repository__: https://github.com/jorgeasaurus/InTUI

## [Portal](https://www.powershellgallery.com/Packages/Portal/0.5.2) | 0.5.2

### Published: 12/24/2026 14:42:50 by Maxence Grymonprez

A simple remote connections manager for PowerShell in PowerShell.

__Downloads__: 60 | __Repository__: https://github.com/VouDoo/Portal

## [MyJavaManager](https://www.powershellgallery.com/Packages/MyJavaManager/1.1.1) | 1.1.1

### Published: 12/24/2026 14:20:49 by Maxence Grymonprez

Install, update and switch between Java versions on Windows, from PowerShell.

__Downloads__: 2,438 | __Repository__: https://github.com/VouDoo/MyJavaManager

## [PSExchangeClock](https://www.powershellgallery.com/Packages/PSExchangeClock/1.3.0) | 1.3.0

### Published: 12/24/2026 12:16:47 by Steven Wight

A WPF desktop dashboard for 20 global stock exchanges: countdowns, an infrastructure world map with open-data overlays, free market data (ECB, FRED, Alpha Vantage, CoinMarketCap), public financial news, and delayed historical charts. Informational hobby project for PowerShell 7 on Windows.

__Downloads__: 0 | __Repository__: https://github.com/SWight-UK/PSExchangeClock

## [PSSQLBulkCopy](https://www.powershellgallery.com/Packages/PSSQLBulkCopy/2.0.0) | 2.0.0

### Published: 12/24/2026 09:25:12 by neko3cs

.NETのSQLBulkCopyを実行します。テーブル名とCSVファイルパスを指定することで任意のテーブルにCSVの値を登録することが出来ます。

__Downloads__: 51 | __Repository__: https://github.com/neko3cs/PSSQLBulkCopy

## [OSDStage](https://www.powershellgallery.com/Packages/OSDStage/1.1.0) | 1.1.0

### Published: 12/24/2026 07:00:12 by Rory Vossepoel

Stage software and device configuration before OOBE, with built-in integrations, repository packages and optional OSDCloud USB caching.

__Downloads__: 0 | __Repository__: https://github.com/roryvossepoel/OSDStage

## [AiCodePack](https://www.powershellgallery.com/Packages/AiCodePack/2.1.0) | 2.1.0

### Published: 12/24/2026 06:29:21 by Roman Koff

Lightweight, zero-dependency pure PowerShell tool (Export-AiCodebase / aipack) to pack a project directory tree into structured, chunked text files for LLM context analysis. Features unified .gitignore-style filtering, external file inclusion, token estimation, and a Windows CMD wrapper.

__Downloads__: 0 | __Repository__: https://github.com/RomanKoff/AiCodePack

## [SixPivot.Azure](https://www.powershellgallery.com/Packages/SixPivot.Azure/1.0.98) | 1.0.98

### Published: 12/24/2026 06:08:36 by David Gardiner

Azure cmdlets created by SixPivot

__Downloads__: 2,298 | __Repository__: https://github.com/SixPivot/sixpivot-azure-powershell-module

## [M365DSC.CompositeResources](https://www.powershellgallery.com/Packages/M365DSC.CompositeResources/2.26.1223.100) | 2.26.1223.100

### Published: 12/24/2026 05:30:10 by Yorick Kuijs

DSC composite resource for configuring Microsoft 365

__Downloads__: 19,906 | __Repository__: https://github.com/ykuijs/M365DSC.CompositeResources

## [WinGetManifestFetcher](https://www.powershellgallery.com/Packages/WinGetManifestFetcher/1.7.0) | 1.7.0

### Published: 12/24/2026 02:57:55 by WinGet Manifest Fetcher Contributors

Retrieves installer information from the microsoft/winget-pkgs repository without requiring the WinGet client.

__Downloads__: 528 | __Repository__: https://github.com/jorgeasaurus/WinGet-Manifest-Fetcher

## [IntuneTroubleshooter](https://www.powershellgallery.com/Packages/IntuneTroubleshooter/1.0.1) | 1.0.1

### Published: 12/24/2026 02:03:05 by Maurice Daly

Reads a Microsoft Intune diagnostic package (the ZIP from the Collect diagnostics action, or one collected on the device) and reports what went wrong, where it stopped, and how sure that is. New-IntuneDiagnosticPackage collects the same items on the device itself, analyses them and opens the report; it uploads nothing, but sends network traffic: an endpoint test (-SkipEndpointTest turns it off) and dsregcmd /status, which contacts Microsoft Entra ID; when the IME logs no longer name the apps it restarts the Intune Management Extension once (-SkipAppNameRefresh turns it off). Get-IntuneDiagnosticSummary recognises a package and lists what was collected, what was not, and what each item is for. Invoke-IntuneTroubleshooter analyses a package offline, with rules kept as data: Win32, Store and line-of-business apps, platform scripts, remediations, policy settings, Windows Update, the IME check-in, MDM sync, enrollment and Autopilot, each finding with its severity, confidence and evidence; it runs nothing from the package and sends nothing anywhere. Its HTML report (-ReportPath, or Export-IntuneTroubleshooterReport) is one self-contained page that loads nothing; writing it asks the PowerShell Gallery once for the newest version of this module, sending only the module name (-NoVersionCheck turns that off), and a PDF is printed with Microsoft Edge or Google Chrome. Uses no AI. Source-available under the PolyForm Shield License 1.0.0. An independent community project, not affiliated with Microsoft.

__Downloads__: 0 | __Repository__: https://github.com/maurice-daly/IntuneTroubleshooter

## [ToolFault](https://www.powershellgallery.com/Packages/ToolFault/0.2.0) | 0.2.0

### Published: 12/24/2026 01:56:12 by Jeffrey Snover

PowerShell 7 module that treats a missing command as a page fault: resolves a catalog or index recipe, prompts for consent, installs dependencies and the tool, refreshes PATH, verifies the binary, and resumes execution.

__Downloads__: 0 | __Repository__: 

## [ModuleForge](https://www.powershellgallery.com/Packages/ModuleForge/1.6.1) | 1.6.1

### Published: 12/24/2026 01:25:35 by Adrian.Andersson

Takes the grunt work out of PowerShell module development. Scaffolds project structure, Pester test stubs, and GitHub Actions or Azure DevOps CI/CD pipelines with semantic versioning, automated changelogs, and PSGallery publishing -> up and running in minutes.

__Downloads__: 464 | __Repository__: https://github.com/adrian-andersson/ModuleForge

## [Shmuelie.Dsc](https://www.powershellgallery.com/Packages/Shmuelie.Dsc/0.5.2) | 0.5.2

### Published: 12/24/2026 00:26:41 by Shmueli Englard

Class-based DSC v3 resources for developer machine setup (directories, file copies, symlinks, PowerShell modules/repositories, VS Code/Visual Studio/Edge/npm/Claude/Copilot/uv/Python/NuGet tooling, Chocolatey, scheduled tasks, local groups, registry JSON) plus dsc CLI wrapper cmdlets with native Write-Progress.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [LibTmux.Workspace](https://www.powershellgallery.com/Packages/LibTmux.Workspace/0.1.2) | 0.1.2

### Published: 12/24/2026 00:23:12 by libtmux contributors

Workspace declarations and automation over LibTmux.

__Downloads__: 0 | __Repository__: https://github.com/libtmux/libtmux-powershell

## [LibTmux](https://www.powershellgallery.com/Packages/LibTmux/0.1.2) | 0.1.2

### Published: 12/24/2026 00:23:10 by libtmux contributors

Native PowerShell automation over the LibTmux .NET core.

__Downloads__: 0 | __Repository__: https://github.com/libtmux/libtmux-powershell

## [StablecoinHotSubmit](https://www.powershellgallery.com/Packages/StablecoinHotSubmit/0.1.0) | 0.1.0

### Published: 12/23/2026 23:34:34 by stablecoin.hot

Submit stablecoin businesses and products to the stablecoin.hot directory using an API token.

__Downloads__: 0 | __Repository__: https://stablecoin.hot/

## [MasterImageCreation](https://www.powershellgallery.com/Packages/MasterImageCreation/2.1.1) | 2.1.1

### Published: 12/23/2026 22:09:43 by Dan Gentry

Windows master image creation, application packaging, and Omnissa Horizon automation framework.

__Downloads__: 0 | __Repository__: https://github.com/SeleniumSulfide/MasterImageCreation

## [Subnet](https://www.powershellgallery.com/Packages/Subnet/2.2.0) | 2.2.0

### Published: 12/23/2026 22:06:47 by Mark Wragg

A PowerShell module for cmdlets related to network subnet calculations

__Downloads__: 1,202,424 | __Repository__: https://github.com/markwragg/PowerShell-Subnet

## [PS5-Core](https://www.powershellgallery.com/Packages/PS5-Core/1.2.2) | 1.2.2

### Published: 12/23/2026 21:59:30 by Neuraaak

PS5-Core - PowerShell utilities for Windows PowerShell 5.1: runtime guard, console UI, cryptographic hashing. Cmdlet-first, no external dependency.

__Downloads__: 0 | __Repository__: https://github.com/neuraaak/PS5-Core

## [RoyalDocument.PowerShell](https://www.powershellgallery.com/Packages/RoyalDocument.PowerShell/26.0.1000.0) | 26.0.1000.0

### Published: 12/23/2026 21:59:14 by Royal Apps GmbH

The RoyalDocument.PowerShell module provides easy manipulation of Royal TS/X documents (Royal TS/X is a cross-platform remote connection management tool). New documents can be created and existing documents can be modified. The module also provides a number of cmdlets to create, update or delete connections, folders, tasks, credentials and more.
 
    For support: https://www.royalapps.com/go/support 
    For more information: https://docs.royalapps.com/products/scripting/document

__Downloads__: 87,489 | __Repository__: https://www.royalapps.com/

## [PS-Python-Utilities](https://www.powershellgallery.com/Packages/PS-Python-Utilities/0.1.1) | 0.1.1

### Published: 12/23/2026 21:58:40 by Neuraaak

PS-Python-Utilities - Python project detection, virtual environments (uv or venv/pip) and build.py builds, with a capped parallel process pool, as structured results with no console output. Windows PowerShell 5.1 and PowerShell 7+, Windows only.

__Downloads__: 0 | __Repository__: https://github.com/neuraaak/PS-Python-Utilities

## [PSYamlTUI](https://www.powershellgallery.com/Packages/PSYamlTUI/1.10.0) | 1.10.0

### Published: 12/23/2026 20:51:07 by Dan Metzler

YAML-powered terminal UI menus for PowerShell. Define once, navigate anywhere - with recursive submenus, automatic terminal detection, and safe script execution built in.

__Downloads__: 90 | __Repository__: https://github.com/dan-metzler/PSYamlTUI

## [PSEventViewer](https://www.powershellgallery.com/Packages/PSEventViewer/4.2.3) | 4.2.3

### Published: 12/23/2026 20:36:02 by Przemyslaw Klys

High-performance typed Windows Event Log queries, reports, exports, watchers, WEC, custom providers, diagnostics, and administration for PowerShell.

__Downloads__: 1,046,177 | __Repository__: https://github.com/EvotecIT/EventViewerX

## [Bylaw](https://www.powershellgallery.com/Packages/Bylaw/1.4.3) | 1.4.3

### Published: 12/23/2026 20:09:48 by Mark Wragg

A Pester-style PowerShell DSL that compiles desired-state policy descriptions to Azure Policy definition JSON (EPAC-compatible).

__Downloads__: 0 | __Repository__: https://github.com/markwragg/PowerShell-Bylaw

## [WinStoreRip](https://www.powershellgallery.com/Packages/WinStoreRip/0.1.1) | 0.1.1

### Published: 12/23/2026 19:59:01 by Jorge Aguilar

Query and download Windows Store app packages via the store.rg-adguard.net API.

__Downloads__: 29 | __Repository__: 

## [PSPublishModule](https://www.powershellgallery.com/Packages/PSPublishModule/3.0.213) | 3.0.213

### Published: 12/23/2026 18:49:21 by Przemyslaw Klys

Build, test, version, sign, and publish PowerShell modules with reusable PowerForge pipelines.

__Downloads__: 17,213 | __Repository__: https://github.com/EvotecIT/PSPublishModule

## [Stepper](https://www.powershellgallery.com/Packages/Stepper/2026.12.231838) | 2026.12.231838

### Published: 12/23/2026 18:38:42 by Jake Hildreth

A cross-platform PowerShell utility module for creating resumable, step-by-step scripts with automatic state persistence.

__Downloads__: 410 | __Repository__: 

## [PowerShellUniversal.Component.Survey](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Survey/0.1.0) | 0.1.0

### Published: 12/23/2026 18:35:17 by eizedev

Forms for PowerShell Universal apps (docs: https://powershell-universal-components.eize.dev/survey/): several servers, accounts or rooms in one request, fields and steps that depend on each other, lists from PowerShell and a review, built with commands or from a SurveyJS JSON definition.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/survey/

## [SecretManagement.Keeper](https://www.powershellgallery.com/Packages/SecretManagement.Keeper/18.0.0) | 18.0.0

### Published: 12/23/2026 17:31:53 by Sergey Aldoukhov

SecretManagement extension vault for Keeper

__Downloads__: 1,544,527 | __Repository__: https://github.com/Keeper-Security/secrets-manager

## [DnnWebsiteManagement](https://www.powershellgallery.com/Packages/DnnWebsiteManagement/2.2.0) | 2.2.0

### Published: 12/23/2026 16:57:31 by Brian Dukes

A set of functions for managing websites built on the DNN Platform.

__Downloads__: 2,114 | __Repository__: https://github.com/EngageSoftware/PowerShellModules

## [PSTcpIp](https://www.powershellgallery.com/Packages/PSTcpIp/9.4.0) | 9.4.0

### Published: 12/23/2026 16:26:55 by Anthony Guimelli

Provides cmdlets to perform various TCPIP and TLS/SSL related tasks.

__Downloads__: 19,192 | __Repository__: https://github.com/anthonyg-1/PSTcpIp

## [businessdev.ALbuild](https://www.powershellgallery.com/Packages/businessdev.ALbuild/2.84.30901) | 2.84.30901

### Published: 12/23/2026 15:52:07 by 365 business development GmbH

ALbuild: a self-contained toolchain for Microsoft Dynamics 365 Business Central AL development. A single module composed of use-case nested modules (Core, Containers, Apps, Feeds, RuntimePackages, Marketplace, OnPrem, Environments).

__Downloads__: 118 | __Repository__: https://github.com/365businessdev/ALbuild

## [ModuleManager](https://www.powershellgallery.com/Packages/ModuleManager/1.3.0) | 1.3.0

### Published: 12/23/2026 15:24:39 by Mark Wragg

Understand and manage your installed PowerShell modules from the command line or a cross-platform terminal UI (modman). See every installed version and where it lives, check for updates in parallel, and update, uninstall or clean up old versions. Dependency-aware: it will not remove versions other modules need (such as those the Az rollup pins), updates dependencies first, and warns when a loaded module is too old. Works with PSResourceGet or PowerShellGet on Windows PowerShell 5.1 and PowerShell 7 on Windows, Linux and macOS.

__Downloads__: 0 | __Repository__: https://github.com/markwragg/PowerShell-ModuleManager

## [PowerShellUniversal.Component.ECharts.Demo](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.ECharts.Demo/0.5.1) | 0.5.1

### Published: 12/23/2026 15:19:42 by eizedev

Showcase app for PowerShellUniversal.Component.ECharts (docs: https://powershell-universal-components.eize.dev/demo/): ticket report, finance, managed services, operations, a data platform combining many source systems, layouts and live data, all with generated data.

__Downloads__: 0 | __Repository__: https://powershell-universal-components.eize.dev/demo/

## [Cayosoft.Graph](https://www.powershellgallery.com/Packages/Cayosoft.Graph/13.4.0.41864) | 13.4.0.41864

### Published: 12/23/2026 15:04:09 by Cayosoft Inc.

The Cayosoft Graph (cGraph) Module for Microsoft PowerShell is a FREE SOLUTION that allows administrators to use PowerShell to call the Microsoft Graph API to manage any Graph accessible resource such as, Azure AD, Office 365, Outlook, OneDrive, Intune and more...

__Downloads__: 26,221 | __Repository__: https://www.cayosoft.com/

## [PSCompletions](https://www.powershellgallery.com/Packages/PSCompletions/8.1.0) | 8.1.0

### Published: 12/23/2026 14:59:44 by abgox

Powerful Shell Completions for PowerShell and other shells, powered by Rust and Lua.
It provides an interactive menu, wildcard/subsequence filtering, history-aware ordering, and dynamic completions.
- https://pscompletions.abgox.com
- https://github.com/abgox/PSCompletions
- https://atomgit.com/abgox/PSCompletions
- https://gitee.com/abgox/PSCompletions

__Downloads__: 106,091 | __Repository__: https://pscompletions.abgox.com/

## [JIM](https://www.powershellgallery.com/Packages/JIM/1.1.1) | 1.1.1

### Published: 12/23/2026 14:53:27 by Tetron

PowerShell module for administering JIM (Junctional Identity Manager). Provides cmdlets for managing Connected Systems, Synchronisation Rules, Run Profiles, Metaverse Objects, Activities, API Keys, Certificates, and more. Supports both interactive (SSO) and non-interactive (API Key) authentication.

__Downloads__: 110 | __Repository__: https://github.com/TetronIO/JIM

## [ATAPHtmlReport](https://www.powershellgallery.com/Packages/ATAPHtmlReport/2.0.0) | 2.0.0

### Published: 12/23/2026 14:51:03 by Benedikt Böhme Patrick Helbach Steffen Winternheimer Robin Wernz Christoph Kloos

ATAPHtmlReport serves as the basis for HTML reports generated via ATAPAuditor.

__Downloads__: 31,446 | __Repository__: https://github.com/fbprogmbh/Audit-Test-Automation

## [ATAPAuditor](https://www.powershellgallery.com/Packages/ATAPAuditor/5.13.1) | 5.13.1

### Published: 12/23/2026 14:49:42 by Phan Quang Nguyen Daniel Ströher Robin Wernz

AuditTAP allows you to check operating systems and applications against industry approved standards for secure configuration and delivers the results in form of a HTML based report document.

__Downloads__: 26,503 | __Repository__: https://github.com/fbprogmbh/Audit-Test-Automation

## [UplinkSystems.Terraform](https://www.powershellgallery.com/Packages/UplinkSystems.Terraform/2.0.0) | 2.0.0

### Published: 12/23/2026 14:18:23 by Andreas Schreiner

Uplink Systems Terraform Module - command wrapping, version management and more fancy stuff!

__Downloads__: 101 | __Repository__: https://github.com/uplink-systems/powershell-modules/tree/main/UplinkSystems.Terraform

## [kAccess](https://www.powershellgallery.com/Packages/kAccess/1.0.1.1) | 1.0.1.1

### Published: 12/23/2026 14:17:19 by Peter Kalmstrom

Read and write Microsoft Access databases (.mdb and .accdb) from PowerShell 7 on Windows, Linux and macOS. It is pure PowerShell: no Access, no ACE/ODBC driver and no Java. Create databases and tables with indexes, and add, change and delete rows, read saved queries as SQL, and read and write attachments, multi-value fields and Date/Time Extended values, create attachment and multi-value columns, and read and write encrypted (password-protected) files, create saved queries from SQL, change table designs, enforce referential integrity, compact files, and add forms, reports, macros, VBA modules and data macros that Access opens. A port of Jackcess.

__Downloads__: 0 | __Repository__: 

## [Lumos](https://www.powershellgallery.com/Packages/Lumos/4.5.1) | 4.5.1

### Published: 12/23/2026 13:45:30 by Mark Wragg

A PowerShell module for switching Windows 10/11, macOS and Linux (GNOME or KDE) between light and dark themes depending on whether it is day or night.

__Downloads__: 4,637 | __Repository__: https://github.com/markwragg/powershell-lumos

## [msix](https://www.powershellgallery.com/Packages/msix/0.75.13) | 0.75.13

### Published: 12/23/2026 13:35:35 by Sander de Wit

Enterprise-grade MSIX packaging automation. PSF (TMurgent) injection with the full RegLegacy + MFR fixup palette, context menus, signing, CI/CD pipeline, compatibility investigation (procmon + DebugView trace parsing), sandbox debug helper, App Attach VHDX/CIM generator, Win32 App Isolation, AppData helpers, accelerator import, deployment-script templates, heuristic heuristic auto-fixers (uninstaller / Run-key / VC runtime / capability / splash / alias / version-bump), package compare, and a Pester test suite.

__Downloads__: 5,929 | __Repository__: https://github.com/sanderdewit/msix

## [Eigenverft.Manifested.Package](https://www.powershellgallery.com/Packages/Eigenverft.Manifested.Package/1.20267.22584) | 1.20267.22584

### Published: 12/23/2026 13:05:44 by Eigenverft

Windows-focused PowerShell package-assignment engine for signed catalogs, verified multi-file artifacts, shared depots, and offline developer-machine bootstrap.

__Downloads__: 318 | __Repository__: https://github.com/eigenverft/Eigenverft.Manifested.Package

## [Mailozaurr](https://www.powershellgallery.com/Packages/Mailozaurr/3.1.6) | 3.1.6

### Published: 12/23/2026 12:08:22 by Przemyslaw Klys

PowerShell email toolkit for SMTP, IMAP, POP3, Microsoft Graph, Gmail, SendGrid, Mailgun, and Amazon SES, with message-file, PST/OST archive, signing, and encryption workflows.

__Downloads__: 1,245,739 | __Repository__: https://github.com/EvotecIT/MailoZaurr

## [PDS](https://www.powershellgallery.com/Packages/PDS/0.26.12) | 0.26.12

### Published: 12/23/2026 11:59:48 by itmvha

Personal Deploy Script

__Downloads__: 932 | __Repository__: 

## [MotWRemover](https://www.powershellgallery.com/Packages/MotWRemover/2.0.0) | 2.0.0

### Published: 12/23/2026 11:59:41 by CtrlAltDarren

Audit Mark of the Web (Zone.Identifier) and bulk unblock trusted PDF and Office downloads for Windows 11 File Explorer Preview Pane. Review source domains, protect scripts and archives, and export CSV logs with WPF or PowerShell.

__Downloads__: 0 | __Repository__: https://github.com/CtrlAltDarren/MotW-Remover

## [PS365](https://www.powershellgallery.com/Packages/PS365/0.8.3) | 0.8.3

### Published: 12/23/2026 11:52:46 by Bastien Perez

Module PS365

__Downloads__: 557 | __Repository__: https://github.com/bastienperez/PS365

## [RelaxedIT.Update](https://www.powershellgallery.com/Packages/RelaxedIT.Update/0.1.14) | 0.1.14

### Published: 12/23/2026 11:35:02 by Josef Lahmer

relaxed IT Update

__Downloads__: 1,763 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.ConsoleMenu](https://www.powershellgallery.com/Packages/RelaxedIT.ConsoleMenu/0.1.14) | 0.1.14

### Published: 12/23/2026 11:34:57 by Josef Lahmer

Cursor console menu with gray selection line, hotkeys and semantic RelaxedNight colors. Fallback to text prompt when redirected or NO_COLOR.

__Downloads__: 0 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.Search](https://www.powershellgallery.com/Packages/RelaxedIT.Search/0.1.14) | 0.1.14

### Published: 12/23/2026 11:34:53 by Josef Lahmer

relaxed IT Search: local scripted search (Markdown brain, big CSV exports, PowerShell commands) that returns only the relevant hits, so an LLM context stays small. No AI, runs offline.

__Downloads__: 0 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.EnergySaver](https://www.powershellgallery.com/Packages/RelaxedIT.EnergySaver/0.1.14) | 0.1.14

### Published: 12/23/2026 11:34:48 by Josef Lahmer

relaxed IT EnergySaver

__Downloads__: 1,756 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.3rdParty](https://www.powershellgallery.com/Packages/RelaxedIT.3rdParty/0.1.14) | 0.1.14

### Published: 12/23/2026 11:34:43 by Josef Lahmer

relaxed IT 3rdParty

__Downloads__: 1,333 | __Repository__: 

## [RelaxedIT.AzLog](https://www.powershellgallery.com/Packages/RelaxedIT.AzLog/0.1.14) | 0.1.14

### Published: 12/23/2026 11:34:37 by Josef Lahmer

RelaxedIT AzLog - Azure Data Tables Logging

__Downloads__: 1,508 | __Repository__: 

## [RelaxedIT.Tools](https://www.powershellgallery.com/Packages/RelaxedIT.Tools/0.1.14) | 0.1.14

### Published: 12/23/2026 11:34:30 by Josef Lahmer

relaxed IT Tools

__Downloads__: 1,548 | __Repository__: 

## [RelaxedIT](https://www.powershellgallery.com/Packages/RelaxedIT/0.1.14) | 0.1.14

### Published: 12/23/2026 11:34:24 by Josef Lahmer

relaxed IT client management scripts

__Downloads__: 3,245 | __Repository__: https://github.com/josy1024/RelaxedIT

## [OctopusDeploy](https://www.powershellgallery.com/Packages/OctopusDeploy/2.5.0) | 2.5.0

### Published: 12/23/2026 10:55:48 by Emrys MacInally

A comprehensive PowerShell module for managing Octopus Deploy. Provides 80+ cmdlets wrapping the Octopus.Client API with PowerShell-native features including pipeline support, tab-completion, and automatic type transformation. Manage tenants, deployments, releases, runbooks, machines, variables, and more from the command line.

__Downloads__: 2,144 | __Repository__: https://github.com/LindnerBrewery/OctopusDeploy

## [MSAL.Essentials](https://www.powershellgallery.com/Packages/MSAL.Essentials/1.5.3) | 1.5.3

### Published: 12/23/2026 08:31:19 by Hitboo

Lightweight wrapper around the Microsoft Authentication Library (MSAL.NET) to get Microsoft Entra ID access tokens in Windows PowerShell 5.1 and PowerShell 7.

__Downloads__: 0 | __Repository__: https://github.com/Hitboo/MSAL.Essentials

## [lazyps](https://www.powershellgallery.com/Packages/lazyps/0.3.0) | 0.3.0

### Published: 12/23/2026 08:19:09 by cocoalix

`lazyps` is delivery to you that behavior of lazy-load for PowerShell Modules

__Downloads__: 0 | __Repository__: 

## [AzCmply](https://www.powershellgallery.com/Packages/AzCmply/1.2.0) | 1.2.0

### Published: 12/23/2026 07:18:25 by Jos Lieben / JSolve B.V.

Security posture assessment for an Azure subscription: read-only collection, an offline test & comparison suite mapped to MCSB v2, CIS Azure Foundations, WAF, CIS Controls, DORA, ISO 27001, NIST CSF, NIST SP 800-53, PCI DSS, SOC 2, CMMC and Azure landing zone controls, and a self-contained HTML report. For a quick web based version, check out https://azcmply.jsolve.nl. To see effective access in Microsoft 365 and Azure, only M365Permissions (https://m365permissions.com) has an accurate answer.

__Downloads__: 0 | __Repository__: https://www.jsolve.nl/

## [ParallelKit](https://www.powershellgallery.com/Packages/ParallelKit/4.4.0) | 4.4.0

### Published: 12/23/2026 05:58:53 by HalRiveria

Parallel runspace jobs, bounded external-process dispatch, and graceful Ctrl+C/window-close handling for Windows PowerShell 5.1 and PowerShell 7, with a Job Object so child processes die with the script. Windows only.

__Downloads__: 0 | __Repository__: https://github.com/HalRiveria/PowerShell-ParallelKit

## [PSforMuscleMemory](https://www.powershellgallery.com/Packages/PSforMuscleMemory/0.2.4) | 0.2.4

### Published: 12/23/2026 05:14:20 by Scott Hanselman and PSforMuscleMemory contributors

Use familiar cmd.exe commands in PowerShell with opt-in PSReadLine review and preview-only removal, copy, and move translations.

__Downloads__: 0 | __Repository__: https://github.com/shanselman/PSforMuscleMemory

## [OZOFiles](https://www.powershellgallery.com/Packages/OZOFiles/1.4.0) | 1.4.0

### Published: 12/23/2026 05:06:47 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One file management functions.

__Downloads__: 57 | __Repository__: https://github.com/onezeroone-dev/OZOFiles-PowerShell-Module

## [GalaxyCommand](https://www.powershellgallery.com/Packages/GalaxyCommand/0.1.0) | 0.1.0

### Published: 12/23/2026 03:33:21 by Timothy Nunnink

PowerShell commands for AVEVA System Platform.

__Downloads__: 0 | __Repository__: https://github.com/tnunnink/GalaxyCommands

## [SqlServerConfiguration](https://www.powershellgallery.com/Packages/SqlServerConfiguration/1.3.2.0) | 1.3.2.0

### Published: 12/23/2026 02:44:37 by Robert Eder

Module provides function to configure SQL Server.

__Downloads__: 54 | __Repository__: https://github.com/netsec4u/SqlServerConfiguration

## [sumologic-content](https://www.powershellgallery.com/Packages/sumologic-content/1.1.0) | 1.1.0

### Published: 12/23/2026 02:37:49 by Rick Jury

Provides functions for interacting with SumoLogic APIs.

__Downloads__: 110 | __Repository__: https://github.com/rjury-sumo/sumo-content-powershell

## [ProjectSteward.Build](https://www.powershellgallery.com/Packages/ProjectSteward.Build/1.0.28) | 1.0.28

### Published: 12/23/2026 02:29:33 by rupus56

The shared build, commit checks and CI steps for projects made from the ProjectSteward template: InvokeBuild tasks for PowerShell and .NET, gitleaks rules and scans, and Office and PDF metadata checks.

__Downloads__: 0 | __Repository__: 

## [Visio](https://www.powershellgallery.com/Packages/Visio/5.2.0) | 5.2.0

### Published: 12/23/2026 02:12:25 by VisioAutomation contributors

Visio PowerShell - Automation cmdlets for Visio version 2010 and above

__Downloads__: 30,798 | __Repository__: https://github.com/saveenr/VisioAutomation

## [XProtectAssistant](https://www.powershellgallery.com/Packages/XProtectAssistant/2.1.0) | 2.1.0

### Published: 12/22/2026 23:55:16 by nerdy-rob

Installs, updates and starts XProtect Assistant: a local app that turns plain-English Milestone XProtect admin tasks into MilestonePSTools PowerShell, with a built-in AI model. Downloads the installer from the project's GitHub release and checks its SHA-256 before installing.

__Downloads__: 0 | __Repository__: https://github.com/nerdy-rob/xprotect-assistant

## [EDCA](https://www.powershellgallery.com/Packages/EDCA/1.0.4.1) | 1.0.4.1

### Published: 12/22/2026 23:48:17 by Michel de Rooij

Exchange Deployment & Compliance Assessment — collects configuration data from Exchange 2016, Exchange 2019, and Exchange SE, evaluates against best-practice and compliance controls, and produces an interactive HTML report.

__Downloads__: 80 | __Repository__: https://github.com/michelderooij/EDCA

## [Deskline](https://www.powershellgallery.com/Packages/Deskline/0.1.0) | 0.1.0

### Published: 12/22/2026 23:30:22 by Deskline LLC

PowerShell SDK for the Deskline unified API: connectors, Vault, REST dispatch, normalized records, custom fields, reports, webhooks, and change feed, with typed errors, auto-pagination, and default idempotency.

__Downloads__: 0 | __Repository__: https://deskline.dev/docs/sdk

## [OCI.PSModules](https://www.powershellgallery.com/Packages/OCI.PSModules/153.0.0) | 153.0.0

### Published: 12/22/2026 23:26:08 by Oracle Cloud Infrastructure

Oracle Cloud Infrastructure (OCI) PowerShell Modules - Cmdlets to manage resources in OCI.
For more information, please visit: https://docs.oracle.com/en-us/iaas/Content/API/SDKDocs/powershell.htm

__Downloads__: 12,201 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [Nutanix.Volumes](https://www.powershellgallery.com/Packages/Nutanix.Volumes/1.0.1) | 1.0.1

### Published: 12/22/2026 23:15:42 by Nutanix

Configure volumes.

__Downloads__: 0 | __Repository__: 

## [Nutanix.Vmm](https://www.powershellgallery.com/Packages/Nutanix.Vmm/1.1.0) | 1.1.0

### Published: 12/22/2026 23:15:36 by Nutanix

Manage the life-cycle of virtual machines hosted on Nutanix

__Downloads__: 0 | __Repository__: 

## [Nutanix.Security](https://www.powershellgallery.com/Packages/Nutanix.Security/1.0.1) | 1.0.1

### Published: 12/22/2026 23:15:24 by Nutanix

Manage security features, such as encryption, certificates, or platform hardening.

__Downloads__: 0 | __Repository__: 

## [Nutanix.Prism](https://www.powershellgallery.com/Packages/Nutanix.Prism/1.0.1) | 1.0.1

### Published: 12/22/2026 23:15:18 by Nutanix

Manage Tasks, Category Associations and Submit Batch Operations.

__Downloads__: 0 | __Repository__: 

## [Nutanix.Objects](https://www.powershellgallery.com/Packages/Nutanix.Objects/1.0.1) | 1.0.1

### Published: 12/22/2026 23:15:06 by Nutanix

Manage Petabytes of Unstructured and Machine-generated data using a software-defined Object Store Service

__Downloads__: 0 | __Repository__: 

## [Nutanix.Networking](https://www.powershellgallery.com/Packages/Nutanix.Networking/1.0.1) | 1.0.1

### Published: 12/22/2026 23:15:00 by Nutanix

Manage networking configuration on Nutanix clusters, including AHV and advanced networking.

__Downloads__: 0 | __Repository__: 

## [Nutanix.Monitoring](https://www.powershellgallery.com/Packages/Nutanix.Monitoring/1.0.1) | 1.0.1

### Published: 12/22/2026 23:14:48 by Nutanix

Manage Alerts, Alert policies, Events and Audits

__Downloads__: 0 | __Repository__: 

## [Nutanix.Dataprotection](https://www.powershellgallery.com/Packages/Nutanix.Dataprotection/1.0.1) | 1.0.1

### Published: 12/22/2026 23:14:17 by Nutanix

Business Continuity with full spectrum of Disaster Recovery and Backup solution. Spanning across Single PC, Cross AZ, MultiSite. Configuration of Recovery points, Protection policies, Recovery Plans. Execution and monitoring of back up and recovery orchestrations on OnPrem as well as Cloud.

__Downloads__: 0 | __Repository__: 

## [Nutanix.Datapolicies](https://www.powershellgallery.com/Packages/Nutanix.Datapolicies/1.0.1) | 1.0.1

### Published: 12/22/2026 23:14:11 by Nutanix

Manage Policies for Disaster Recovery and Storage.

__Downloads__: 0 | __Repository__: 

## [Nutanix.Clustermgmt](https://www.powershellgallery.com/Packages/Nutanix.Clustermgmt/1.1.1) | 1.1.1

### Published: 12/22/2026 23:14:05 by Nutanix

Manage Hosts, Clusters and other Infrastructure.

__Downloads__: 0 | __Repository__: 

## [OCI.PSModules.Zpr](https://www.powershellgallery.com/Packages/OCI.PSModules.Zpr/153.0.0) | 153.0.0

### Published: 12/22/2026 23:12:14 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Zpr Service

__Downloads__: 4,212 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Workrequests](https://www.powershellgallery.com/Packages/OCI.PSModules.Workrequests/153.0.0) | 153.0.0

### Published: 12/22/2026 23:12:09 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Workrequests Service

__Downloads__: 14,831 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Wlms](https://www.powershellgallery.com/Packages/OCI.PSModules.Wlms/153.0.0) | 153.0.0

### Published: 12/22/2026 23:12:04 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Wlms Service

__Downloads__: 2,604 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Waf](https://www.powershellgallery.com/Packages/OCI.PSModules.Waf/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:59 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Waf Service

__Downloads__: 13,371 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Waas](https://www.powershellgallery.com/Packages/OCI.PSModules.Waas/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:54 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Waas Service

__Downloads__: 15,498 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Waa](https://www.powershellgallery.com/Packages/OCI.PSModules.Waa/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:48 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Waa Service

__Downloads__: 12,150 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Vulnerabilityscanning](https://www.powershellgallery.com/Packages/OCI.PSModules.Vulnerabilityscanning/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:43 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Vulnerabilityscanning Service

__Downloads__: 14,256 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Vnmonitoring](https://www.powershellgallery.com/Packages/OCI.PSModules.Vnmonitoring/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:37 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Vnmonitoring Service

__Downloads__: 12,159 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Visualbuilder](https://www.powershellgallery.com/Packages/OCI.PSModules.Visualbuilder/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:32 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Visualbuilder Service

__Downloads__: 12,923 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Vbsinst](https://www.powershellgallery.com/Packages/OCI.PSModules.Vbsinst/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:27 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Vbsinst Service

__Downloads__: 11,026 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Vault](https://www.powershellgallery.com/Packages/OCI.PSModules.Vault/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:22 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Vault Service

__Downloads__: 16,857 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Usageapi](https://www.powershellgallery.com/Packages/OCI.PSModules.Usageapi/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:17 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Usageapi Service

__Downloads__: 21,800 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Usage](https://www.powershellgallery.com/Packages/OCI.PSModules.Usage/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:12 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Usage Service

__Downloads__: 13,271 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Threatintelligence](https://www.powershellgallery.com/Packages/OCI.PSModules.Threatintelligence/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:07 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Threatintelligence Service

__Downloads__: 13,122 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Tenantmanagercontrolplane](https://www.powershellgallery.com/Packages/OCI.PSModules.Tenantmanagercontrolplane/153.0.0) | 153.0.0

### Published: 12/22/2026 23:11:01 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Tenantmanagercontrolplane Service

__Downloads__: 14,484 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Streaming](https://www.powershellgallery.com/Packages/OCI.PSModules.Streaming/153.0.0) | 153.0.0

### Published: 12/22/2026 23:10:56 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Streaming Service

__Downloads__: 14,673 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Stackmonitoring](https://www.powershellgallery.com/Packages/OCI.PSModules.Stackmonitoring/153.0.0) | 153.0.0

### Published: 12/22/2026 23:10:51 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Stackmonitoring Service

__Downloads__: 12,510 | __Repository__: https://github.com/oracle/oci-powershell-modules/

## [OCI.PSModules.Servicemanagerproxy](https://www.powershellgallery.com/Packages/OCI.PSModules.Servicemanagerproxy/153.0.0) | 153.0.0

### Published: 12/22/2026 23:10:45 by Oracle Cloud Infrastructure

This modules provides Cmdlets for OCI Servicemanagerproxy Service

__Downloads__: 14,509 | __Repository__: https://github.com/oracle/oci-powershell-modules/

*Updated: Saturday, 26 December 2026 15:55:43 UTC*
