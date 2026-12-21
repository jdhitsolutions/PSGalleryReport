# Latest from the PowerShell Gallery Filtered
![PS](images/powershell-emoji.png)

These are the latest 250 modules published to the [PowerShell Gallery](https://powershellgallery.org). Azure and AWS modules published by Microsoft and Amazon have been __excluded__ from this report. The newest modules are listed first. Use `Import-Module` to install them or check the online repository for more information.

## [PasskeyProviderAAGUIDs](https://www.powershellgallery.com/Packages/PasskeyProviderAAGUIDs/1.0.5) | 1.0.5

### Published: 12/21/2026 00:27:40 by Darren J Robinson

PowerShell Module to enable devops automation of AAGUID management of Passkey Providers. The FIDO2 specification requires each security key vendor to provide an Authenticator Attestation GUID (AAGUID) during registration. An AAGUID is a 128-bit identifier indicating the key type, such as the make and model. Passkey providers on desktop and mobile devices are also expected to provide an AAGUID during registration.

__Downloads__: 355 | __Repository__: https://github.com/darrenjrobinson/PasskeyProviderAAGUIDs

## [fullscreen](https://www.powershellgallery.com/Packages/fullscreen/0.6.0) | 0.6.0

### Published: 12/21/2026 00:18:51 by trackd

fullscreen terminal apps, visual TUI designer and custom PowerShell TUIs.

__Downloads__: 0 | __Repository__: https://github.com/trackd/fullscreen

## [Deck](https://www.powershellgallery.com/Packages/Deck/2026.12.210001) | 2026.12.210001

### Published: 12/21/2026 00:02:09 by Jake Hildreth

Deck makes terminal presentations easy!

__Downloads__: 416 | __Repository__: 

## [praxo-core-ps](https://www.powershellgallery.com/Packages/praxo-core-ps/0.17.0) | 0.17.0

### Published: 12/20/2026 23:51:46 by AxisVela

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

## [PSWriteHTML](https://www.powershellgallery.com/Packages/PSWriteHTML/1.46.0) | 1.46.0

### Published: 12/20/2026 21:18:58 by Przemyslaw Klys

PSWriteHTML is PowerShell Module to generate beautiful HTML reports, pages, emails without any knowledge of HTML, CSS or JavaScript. To get started basics PowerShell knowledge is required.

__Downloads__: 7,576,901 | __Repository__: https://github.com/EvotecIT/PSWriteHTML

## [PSSharedGoods](https://www.powershellgallery.com/Packages/PSSharedGoods/0.0.314) | 0.0.314

### Published: 12/20/2026 21:15:19 by Przemyslaw Klys

Module covering functions that are shared within multiple projects

__Downloads__: 670,687 | __Repository__: https://github.com/EvotecIT/PSSharedGoods

## [PSPublishModule](https://www.powershellgallery.com/Packages/PSPublishModule/3.0.207) | 3.0.207

### Published: 12/20/2026 21:13:26 by Przemyslaw Klys

Build, test, version, sign, and publish PowerShell modules with reusable PowerForge pipelines.

__Downloads__: 17,213 | __Repository__: https://github.com/EvotecIT/PSPublishModule

## [CliScrollMenu](https://www.powershellgallery.com/Packages/CliScrollMenu/2.0.0) | 2.0.0

### Published: 12/20/2026 21:09:49 by Thomas Southcott - @hotdog.studio

Easily build and edit CLI menus in Powershell

__Downloads__: 27 | __Repository__: https://github.com/hotdog-Studio/cliScrollMenu

## [AdNoctem.Substrate.PowerShell](https://www.powershellgallery.com/Packages/AdNoctem.Substrate.PowerShell/0.5.4) | 0.5.4

### Published: 12/20/2026 20:55:41 by MVProwess

Reusable Windows administration APIs with PowerShell commands for registry, networking, security, packages, Office and system operations.

__Downloads__: 0 | __Repository__: https://github.com/adnoctem/substrate

## [GenXdev.PWA](https://www.powershellgallery.com/Packages/GenXdev.PWA/3.42.0) | 3.42.0

### Published: 12/20/2026 20:07:54 by genXdev

A PowerShell module for creating Progressive Web Applications.

__Downloads__: 0 | __Repository__: https://powershell.genxdev.net/#GenXdev.PWA

## [GenXdev](https://www.powershellgallery.com/Packages/GenXdev/3.42.0) | 3.42.0

### Published: 12/20/2026 20:06:40 by genXdev

An all-in-one PowerShell toolkit combining AI, browser automation, media control, databases, and Windows utilities into one module.

__Downloads__: 883 | __Repository__: https://powershell.genxdev.net/#GenXdev

## [Vaporup.Wsl](https://www.powershellgallery.com/Packages/Vaporup.Wsl/0.0.3) | 0.0.3

### Published: 12/20/2026 19:13:37 by Sven Wick <sven.wick@gmx.de>

Update all packages in your WSL instances with one command

__Downloads__: 0 | __Repository__: https://codeberg.org/vaporup/powershell-modules

## [MSCKite.Azure.Platform](https://www.powershellgallery.com/Packages/MSCKite.Azure.Platform/7.0.0) | 7.0.0

### Published: 12/20/2026 18:57:02 by Martin Swinkels

Lightweight automation for Azure platform engineering, developer enablement, and cloud operations.

__Downloads__: 0 | __Repository__: https://github.com/msckite/az-platform-kite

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

## [lazyps](https://www.powershellgallery.com/Packages/lazyps/0.1.0) | 0.1.0

### Published: 12/20/2026 09:21:43 by cocoalix

`lazyps` is delivery to you that behavior of lazy-load for PowerShell Modules

__Downloads__: 0 | __Repository__: 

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

## [VSAT](https://www.powershellgallery.com/Packages/VSAT/3.0.1) | 3.0.1

### Published: 12/20/2026 03:33:35 by Efi Jeremiah

Read-only security audit for VMware vSphere, NSX, Hyper-V and KVM. Run: vsat -Demo

__Downloads__: 0 | __Repository__: https://github.com/NextSecurity/VSAT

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

## [PsBash](https://www.powershellgallery.com/Packages/PsBash/0.15.10) | 0.15.10

### Published: 12/20/2026 01:33:39 by Andy Brummer

Real bash commands for PowerShell with typed objects. 76 commands (ls, grep, sort, awk, sed, jq, find, ps, du, tar, etc.) that accept real bash flags and return structured PowerShell objects while producing identical text output. Pipeline bridge pattern preserves typed objects through grep, sort, head, tail.

__Downloads__: 759 | __Repository__: https://github.com/standardbeagle/ps-bash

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

## [GliderUI](https://www.powershellgallery.com/Packages/GliderUI/0.8.0) | 0.8.0

### Published: 12/19/2026 12:04:03 by mdgrs-mei

Cross-platform Desktop GUI framework for PowerShell powered by Avalonia

__Downloads__: 414 | __Repository__: https://github.com/mdgrs-mei/GliderUI

## [ClaudeMv](https://www.powershellgallery.com/Packages/ClaudeMv/1.0.0) | 1.0.0

### Published: 12/19/2026 11:56:57 by graememeyer

Move or rename a project folder without losing its Claude Code conversation history. Migrates history folders, transcripts, memory, history.jsonl, settings and ~/.claude.json entries, with -WhatIf, backups and safety checks. Windows, macOS and Linux.

__Downloads__: 0 | __Repository__: https://github.com/graememeyer/ps-claude-mv

## [Watch](https://www.powershellgallery.com/Packages/Watch/1.5.1) | 1.5.1

### Published: 12/19/2026 11:03:32 by Mark Wragg

A watch-command cmdlet for running a scriptblock until there is change.

__Downloads__: 157,245 | __Repository__: https://github.com/markwragg/Powershell-Watch

## [CloudekSysadminToolkit](https://www.powershellgallery.com/Packages/CloudekSysadminToolkit/0.1.1) | 0.1.1

### Published: 12/19/2026 09:56:13 by Cloudek Hosting

Read-only PowerShell checks for Active Directory, Microsoft 365, Azure, Windows Server, IIS, DNS and email: health, inventory, security baseline, upgrade and recovery checks. Get-CloudekScript lists them; Invoke-CloudekScript runs one. Guides: https://www.cloudekhosting.com/tools.html

__Downloads__: 0 | __Repository__: https://www.cloudekhosting.com/tools.html

## [WindmillClient](https://www.powershellgallery.com/Packages/WindmillClient/1.917.0) | 1.917.0

### Published: 12/19/2026 08:46:49 by Windmill Labs

Client for the Windmill platform.

__Downloads__: 17,324 | __Repository__: https://github.com/windmill-labs/windmill/tree/main/powershell-client

## [M365-Assess](https://www.powershellgallery.com/Packages/M365-Assess/3.1.0) | 3.1.0

### Published: 12/19/2026 06:09:47 by Galvnyz

Read-only security checks for Microsoft 365. Run M365 Assess in PowerShell to generate an offline HTML report with evidence, compliance mappings and prioritized fixes.

__Downloads__: 1,220 | __Repository__: https://galvnyz.com/tools/m365-assess

## [SnippetPredictor](https://www.powershellgallery.com/Packages/SnippetPredictor/0.12.0) | 0.12.0

### Published: 12/19/2026 02:59:06 by Takatoshi Kuriyama

A command-line predictor written in F# that suggests code snippets based on the input. This module requires PowerShell 7.2 or higher and PSReadLine 2.2.2. or higher.

__Downloads__: 175 | __Repository__: https://github.com/krymtkts/SnippetPredictor/

## [ScriptFerry](https://www.powershellgallery.com/Packages/ScriptFerry/1.0.0) | 1.0.0

### Published: 12/19/2026 02:53:26 by hexplain-dev

Moves PowerShell automation scripts between NinjaOne, Datto RMM, Syncro, Level and ScreenConnect. Rewrites script variables, custom field reads and writes, built-in values and alerts for the new platform, flags anything that needs a person, and writes a migration report. Works offline; nothing is uploaded.

__Downloads__: 0 | __Repository__: 

## [HashCopy](https://www.powershellgallery.com/Packages/HashCopy/1.4.0) | 1.4.0

### Published: 12/18/2026 23:34:56 by Mark Wragg

A module for cmdlets related to performing copy operations based on computed hash values.

__Downloads__: 33,642 | __Repository__: https://github.com/markwragg/Powershell-HashCopy

## [JBUtils](https://www.powershellgallery.com/Packages/JBUtils/1.13.0) | 1.13.0

### Published: 12/18/2026 23:15:47 by Justin Beeson

A module with functions for various basic/low-level tasks.

__Downloads__: 2,899 | __Repository__: https://github.com/thisjustin816/JBUtils

## [VET.SharePointProvisioning](https://www.powershellgallery.com/Packages/VET.SharePointProvisioning/1.1.0) | 1.1.0

### Published: 12/18/2026 23:07:52 by Virtual Edge Technologies LLC

PowerShell functions for provisioning and configuring SharePoint resources.

__Downloads__: 0 | __Repository__: https://github.com/virtualedgetech/VET.SharePointProvisioning

## [OZO](https://www.powershellgallery.com/Packages/OZO/1.10.0) | 1.10.0

### Published: 12/18/2026 22:42:42 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One custom functions with few (or no) dependencies that do not fit into a more specific module. Windows only: Windows PowerShell 5.1 and PowerShell 7.

__Downloads__: 215 | __Repository__: https://github.com/onezeroone-dev/OZO-PowerShell-Module

## [OZOFiles](https://www.powershellgallery.com/Packages/OZOFiles/1.3.0) | 1.3.0

### Published: 12/18/2026 22:41:54 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One file management functions.

__Downloads__: 57 | __Repository__: https://github.com/onezeroone-dev/OZOFiles-PowerShell-Module

## [businessdev.ALbuild](https://www.powershellgallery.com/Packages/businessdev.ALbuild/2.82.30762) | 2.82.30762

### Published: 12/18/2026 22:41:48 by 365 business development GmbH

ALbuild: a self-contained toolchain for Microsoft Dynamics 365 Business Central AL development. A single module composed of use-case nested modules (Core, Containers, Apps, Feeds, RuntimePackages, Marketplace, OnPrem, Environments).

__Downloads__: 118 | __Repository__: https://github.com/365businessdev/ALbuild

## [OZOStrings](https://www.powershellgallery.com/Packages/OZOStrings/1.5.0) | 1.5.0

### Published: 12/18/2026 22:41:06 by Andy Lievertz <alievertz@onezeroone.dev>

One Zero One string manipulation and processing functions

__Downloads__: 51 | __Repository__: https://github.com/onezeroone-dev/OZOStrings-PowerShell-Module

## [Bsn.SystemManagement](https://www.powershellgallery.com/Packages/Bsn.SystemManagement/0.3.0) | 0.3.0

### Published: 12/18/2026 21:44:30 by BSVN

Cross-platform system management cmdlets that fill the gaps left by the built-in PowerShell modules, starting with Suspend-Computer (sleep/hibernate) as requested in https://github.com/PowerShell/PowerShell/issues/28164.

__Downloads__: 0 | __Repository__: https://github.com/BSVN/Lmt.Commons

## [Bsn.Core](https://www.powershellgallery.com/Packages/Bsn.Core/0.1.0) | 0.1.0

### Published: 12/18/2026 21:44:21 by BSVN

Get-Help in a chosen UI culture: wraps the native Get-Help cmdlet and adds -UICulture to show the help a module or script ships for another language.

__Downloads__: 0 | __Repository__: https://github.com/BSVN/Lmt.Commons

## [dbatools](https://www.powershellgallery.com/Packages/dbatools/2.9.4) | 2.9.4

### Published: 12/18/2026 21:26:02 by the dbatools team

The community module that enables SQL Server Pros to automate database development and server administration

__Downloads__: 9,179,989 | __Repository__: https://dbatools.io/

## [autographps](https://www.powershellgallery.com/Packages/autographps/0.45.0) | 0.45.0

### Published: 12/18/2026 20:58:53 by Adam Edwards

The friendly, scriptable Graph Explorer CLI for automating the Microsoft Graph

__Downloads__: 9,643 | __Repository__: https://github.com/adamedx/autographps

## [Shmuelie.Dsc](https://www.powershellgallery.com/Packages/Shmuelie.Dsc/0.5.1) | 0.5.1

### Published: 12/18/2026 20:34:32 by Shmueli Englard

Class-based DSC v3 resources for developer machine setup (directories, file copies, symlinks, PowerShell modules/repositories, VS Code/Visual Studio/Edge/npm/Claude/Copilot/uv/Python/NuGet tooling, Chocolatey, scheduled tasks, local groups, registry JSON) plus dsc CLI wrapper cmdlets with native Write-Progress.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [Shmuelie.Copilot](https://www.powershellgallery.com/Packages/Shmuelie.Copilot/0.10.0) | 0.10.0

### Published: 12/18/2026 20:33:37 by Shmueli Englard

GitHub Copilot CLI session, plugin, marketplace, and MCP helpers.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [TMConsole.Provider.Nutanix.Move](https://www.powershellgallery.com/Packages/TMConsole.Provider.Nutanix.Move/1.4.3) | 1.4.3

### Published: 12/18/2026 20:07:17 by TMConsole.Provider.Nutanix.Move

Provides TMConsole.Provider.Nutanix.Move Functionality

__Downloads__: 51 | __Repository__: 

## [Kdl](https://www.powershellgallery.com/Packages/Kdl/0.1.1) | 0.1.1

### Published: 12/18/2026 19:24:04 by Chris Peterson

Read and write KDL documents from PowerShell, via KdlSharp

__Downloads__: 0 | __Repository__: https://github.com/chris-peterson/pwsh-kdl

## [LISSTech.Billboard](https://www.powershellgallery.com/Packages/LISSTech.Billboard/26.352.0) | 26.352.0

### Published: 12/18/2026 19:22:43 by LISS Consulting Corp.

Rich WPF notifications for Windows endpoints — toast and modal layouts, Arabic and RTL text, safe rich links and remote artwork, optional user input, and light, dark, and painting-inspired themes. Builder cmdlets compose notifications from buttons, branding, input, and deferral options. Show-Billboard fires and forgets; Request-Billboard blocks and returns the user's choice. Works in user sessions via direct DLL calls or from SYSTEM context via ServiceUI. Designed for RMM, MDM, and endpoint management scripts.

__Downloads__: 24 | __Repository__: https://github.com/LISSConsulting/LISSTech.Billboard

## [AzHealthCheck](https://www.powershellgallery.com/Packages/AzHealthCheck/2.0.0) | 2.0.0

### Published: 12/18/2026 18:49:02 by Joao Paulo Costa

Read-only Azure health check collector and HTML report generator.

__Downloads__: 0 | __Repository__: https://github.com/jpsantoscosta/Azure-HealthCheck

## [MyWebApi](https://www.powershellgallery.com/Packages/MyWebApi/0.12.0) | 0.12.0

### Published: 12/18/2026 18:35:08 by CPlugin

PowerShell module for CPlugin WebAPI: REST and real-time (SignalR) cmdlets that work with MetaTrader 4 and MetaTrader 5 servers - accounts, open positions, deposits, trade history, groups, symbols and server configuration for brokers. Product: https://mywebapi.com. Source: https://github.com/CPlugin/mywebapi.com-sdk-powershell. MetaTrader is a trademark of MetaQuotes Ltd.; this module is not affiliated with MetaQuotes.

__Downloads__: 0 | __Repository__: https://mywebapi.com/

## [OSDCloudBoot](https://www.powershellgallery.com/Packages/OSDCloudBoot/26.12.18.2) | 26.12.18.2

### Published: 12/18/2026 18:26:26 by David Segura

Recast OSDCloudBoot PowerShell Module Preview - Community License Required
PowerShell module for building WinPE for OSDCloud deployment automation from recastsoftware.com.
Includes software installation and winpe configuration.
Windows 11 26H2 GA Release

__Downloads__: 0 | __Repository__: https://github.com/OSDeploy/RecastOSDCloudBoot

## [Glaass](https://www.powershellgallery.com/Packages/Glaass/1.0.18086) | 1.0.18086

### Published: 12/18/2026 18:18:27 by Tom Burger

A PowerShell module that helps to interface with Glaass Pro.

__Downloads__: 39 | __Repository__: 

## [EmpowSec](https://www.powershellgallery.com/Packages/EmpowSec/0.1.0) | 0.1.0

### Published: 12/18/2026 17:35:01 by EmpowSec Corporation

Cmdlets for the EmpowSec Partner API and Company API: manage client companies, seats and users, import users in bulk, pull training, phishing, risk score and mail-security governance reports, manage SIEM connectors and download evidence exports. For IT administrators and MSPs. Works on Windows PowerShell 5.1 and PowerShell 7 on Windows, Linux and macOS.

__Downloads__: 0 | __Repository__: https://github.com/empowsec/empowsec-powershell

## [PWRSWriteColorEX](https://www.powershellgallery.com/Packages/PWRSWriteColorEX/1.2.4) | 1.2.4

### Published: 12/18/2026 17:09:23 by Mark Newton

Colored and styled console output for PowerShell: TrueColor, ANSI 256 and 16 colors, gradients, markup, highlighting, links, text styles, style profiles, padding and wrapping that count wide characters, and logging to a file. The commands, parameters, aliases and output of PSWriteColorEX (https://github.com/MarkusMcNugen/PSWriteColorEX), so a script written for it runs unchanged. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlets are the library, not a wrapper over a command line. Windows x64 and arm64, Linux x64 and arm64 (glibc 2.35 and newer), macOS arm64 and x64, and FreeBSD x64 in one module, on PowerShell 7.4 or later and, on Windows, Windows PowerShell 5.1. Source and issues at https://github.com/Variably-Constant/PWRSWriteColorEX; the binding framework at https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/PWRSWriteColorEX

## [PSWriteColorEX](https://www.powershellgallery.com/Packages/PSWriteColorEX/1.2.2) | 1.2.2

### Published: 12/18/2026 17:09:15 by Mark Newton

Colored and styled console output for PowerShell: TrueColor (24-bit RGB), ANSI 256 and 16 colors, gradients, markup, highlighting, links, text styles, style profiles, padding and wrapping that count wide characters, and logging to a file. Pure PowerShell, for Windows PowerShell 5.1 and PowerShell 7 on Windows, Linux and macOS.

__Downloads__: 87 | __Repository__: https://github.com/MarkusMcNugen/PSWriteColorEX

## [GPODocumentation](https://www.powershellgallery.com/Packages/GPODocumentation/1.19.2) | 1.19.2

### Published: 12/18/2026 15:24:30 by Jan Tiedemann

Create revision-proof Active Directory GPO documentation (inventory, links and precedence per OU, settings, change log, backup), evaluate security filtering and WMI filters, compare GPOs or the applied GPOs of servers, document a whole forest and rate domain controller and member server hardening against security benchmarks (Microsoft baseline, CIS, DISA STIG, BSI IT-Grundschutz) with score, HTML report and CSV. Supports other forests/domains with a dedicated credential.

__Downloads__: 0 | __Repository__: https://github.com/BetaHydri/GPODocumentation

## [PowerShellUniversal.Apps.SQLDashboard](https://www.powershellgallery.com/Packages/PowerShellUniversal.Apps.SQLDashboard/0.2.0) | 0.2.0

### Published: 12/18/2026 13:25:05 by Constantin Hager

SQL Server install wizard for PowerShell Universal

__Downloads__: 0 | __Repository__: https://github.com/constantinhager/PowerShellUniversal.Apps.SQLDashboard

## [DTX.Cloud.Management](https://www.powershellgallery.com/Packages/DTX.Cloud.Management/1.40.55) | 1.40.55

### Published: 12/18/2026 13:14:23 by Platform Operations Team

Dotmatics cloud automation tool.

__Downloads__: 41,118 | __Repository__: 

## [OdmApi](https://www.powershellgallery.com/Packages/OdmApi/2.1.486) | 2.1.486

### Published: 12/18/2026 12:35:15 by Quest Software Inc

PowerShell Management cmdlets for Quest OnDemand

__Downloads__: 8,845 | __Repository__: 

## [AzureCAF](https://www.powershellgallery.com/Packages/AzureCAF/0.12.0) | 0.12.0

### Published: 12/18/2026 12:04:12 by Mark Wragg

A PowerShell module for generating Azure Resource names per the Cloud Adoption Framework naming recommendations

__Downloads__: 0 | __Repository__: https://github.com/markwragg/PowerShell-AzureCAF

## [Deskcheck.Fleet](https://www.powershellgallery.com/Packages/Deskcheck.Fleet/0.1.4) | 0.1.4

### Published: 12/18/2026 11:55:55 by Deskcheck

Hyper-V VM fleet for Deskcheck GUI test runs: leases, claims, health, push plan, run record.

__Downloads__: 0 | __Repository__: https://deskcheck.pro/

## [XKCD](https://www.powershellgallery.com/Packages/XKCD/1.12.10) | 1.12.10

### Published: 12/18/2026 11:21:01 by Mark Wragg

Commands related to the webcomic XKCD: https://xkcd.com

__Downloads__: 1,754 | __Repository__: https://github.com/markwragg/Powershell-XKCD

## [RiverMeadow.Development.Migrate](https://www.powershellgallery.com/Packages/RiverMeadow.Development.Migrate/1.0.135.878) | 1.0.135.878

### Published: 12/18/2026 11:02:22 by RiverMeadow Engineering Team

Provides cmdlets for starting migration of applications to supported clouds using the RiverMeadow platform.

__Downloads__: 3,776 | __Repository__: https://migrate.rivermeadow.com/

## [Avm.Authoring](https://www.powershellgallery.com/Packages/Avm.Authoring/1.13.0) | 1.13.0

### Published: 12/18/2026 10:26:16 by Azure Verified Modules

Cross-platform PowerShell CLI for Azure Verified Modules authors. Check and fix Terraform modules locally, then validate changes before opening a pull request. Includes formatting, linting, policy checks, and Terraform validation.

__Downloads__: 42 | __Repository__: https://github.com/Azure/azure-verified-modules-tools

## [OfficeScrubC2R](https://www.powershellgallery.com/Packages/OfficeScrubC2R/3.0.5) | 3.0.5

### Published: 12/18/2026 09:30:13 by Calvin

Hardened v3 binary Office Click-to-Run cleanup module. The module exposes binary PowerShell cmdlets for Office product detection, C2R state preflight, scrub planning, and guarded destructive cleanup with structured operation results.

__Downloads__: 568 | __Repository__: https://github.com/Calvindd2f/OfficeScrubC2R

## [Winnow](https://www.powershellgallery.com/Packages/Winnow/0.1.1) | 0.1.1

### Published: 12/18/2026 08:50:37 by Winnow contributors

Shows where the space on your Windows system drive went and gets it back safely: a read-only map of the drive, a verdict and a cost for every large item, guarded removal of only what you approve, and moves of caches and WSL distributions to another drive that undo reverses. Offline, no admin rights: install with Install-Module Winnow -Scope CurrentUser.

__Downloads__: 0 | __Repository__: https://github.com/nebadesmondc/winnow

## [PSSailpoint.MfaConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.MfaConfiguration/2.1.105) | 2.1.105

### Published: 12/18/2026 08:22:11 by OpenAPI Generator Team

PSSailpoint.MfaConfiguration - the PowerShell module for SailPoint Identity Security API - MFA Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusters](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusters/2.1.105) | 2.1.105

### Published: 12/18/2026 08:21:04 by OpenAPI Generator Team

PSSailpoint.ManagedClusters - the PowerShell module for SailPoint Identity Security API - Managed Clusters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusterTypes](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusterTypes/2.1.105) | 2.1.105

### Published: 12/18/2026 08:20:10 by OpenAPI Generator Team

PSSailpoint.ManagedClusterTypes - the PowerShell module for SailPoint Identity Security API - Managed Cluster Types

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClients](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClients/2.1.105) | 2.1.105

### Published: 12/18/2026 08:20:05 by OpenAPI Generator Team

PSSailpoint.ManagedClients - the PowerShell module for SailPoint Identity Security API - Managed Clients

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineMappingMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineMappingMetadata/2.1.105) | 2.1.105

### Published: 12/18/2026 08:20:01 by OpenAPI Generator Team

PSSailpoint.MachineMappingMetadata - the PowerShell module for SailPoint Identity Security API - Machine Mapping Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentityMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentityMetadata/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:56 by OpenAPI Generator Team

PSSailpoint.MachineIdentityMetadata - the PowerShell module for SailPoint Identity Security API - Machine Identity Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentitiesLifecycleActions](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentitiesLifecycleActions/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:52 by OpenAPI Generator Team

PSSailpoint.MachineIdentitiesLifecycleActions - the PowerShell module for SailPoint Identity Security API - Machine Identity Lifecycle Actions

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentities/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:46 by OpenAPI Generator Team

PSSailpoint.MachineIdentities - the PowerShell module for SailPoint Identity Security API - Machine Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineClassificationConfig](https://www.powershellgallery.com/Packages/PSSailpoint.MachineClassificationConfig/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:41 by OpenAPI Generator Team

PSSailpoint.MachineClassificationConfig - the PowerShell module for SailPoint Identity Security API - Machine Classification Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccounts](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccounts/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:37 by OpenAPI Generator Team

PSSailpoint.MachineAccounts - the PowerShell module for SailPoint Identity Security API - Machine Accounts

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountSubtypes/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:32 by OpenAPI Generator Team

PSSailpoint.MachineAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Machine Account Subtypes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountRecommendation](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountRecommendation/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:28 by OpenAPI Generator Team

PSSailpoint.MachineAccountRecommendation - the PowerShell module for SailPoint Identity Security API - Machine Account Recommendation

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineAccountMappings](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountMappings/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:23 by OpenAPI Generator Team

PSSailpoint.MachineAccountMappings - the PowerShell module for SailPoint Identity Security API - Machine Account Mappings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountCreationRequest](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountCreationRequest/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:18 by OpenAPI Generator Team

PSSailpoint.MachineAccountCreationRequest - the PowerShell module for SailPoint Identity Security API - Machine Account Creation Request

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountClassify](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountClassify/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:12 by OpenAPI Generator Team

PSSailpoint.MachineAccountClassify - the PowerShell module for SailPoint Identity Security API - Machine Account Classify

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.LifecycleStates](https://www.powershellgallery.com/Packages/PSSailpoint.LifecycleStates/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:07 by OpenAPI Generator Team

PSSailpoint.LifecycleStates - the PowerShell module for SailPoint Identity Security API - Lifecycle States

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Launchers](https://www.powershellgallery.com/Packages/PSSailpoint.Launchers/2.1.105) | 2.1.105

### Published: 12/18/2026 08:19:01 by OpenAPI Generator Team

PSSailpoint.Launchers - the PowerShell module for SailPoint Identity Security API - Launchers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivations](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivations/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:55 by OpenAPI Generator Team

PSSailpoint.JitActivations - the PowerShell module for SailPoint Identity Security API - JIT Activations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivationConvert](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivationConvert/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:51 by OpenAPI Generator Team

PSSailpoint.JitActivationConvert - the PowerShell module for SailPoint Identity Security API - JIT Activation Convert

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.JitAccess](https://www.powershellgallery.com/Packages/PSSailpoint.JitAccess/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:46 by OpenAPI Generator Team

PSSailpoint.JitAccess - the PowerShell module for SailPoint Identity Security API - JIT Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Intelligence](https://www.powershellgallery.com/Packages/PSSailpoint.Intelligence/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:41 by OpenAPI Generator Team

PSSailpoint.Intelligence - the PowerShell module for SailPoint Identity Security API - Intelligence

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.IdentityProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityProfiles/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:35 by OpenAPI Generator Team

PSSailpoint.IdentityProfiles - the PowerShell module for SailPoint Identity Security API - Identity Profiles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IdentityHistory](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityHistory/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:30 by OpenAPI Generator Team

PSSailpoint.IdentityHistory - the PowerShell module for SailPoint Identity Security API - Identity History

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IdentityAttributes](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityAttributes/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:24 by OpenAPI Generator Team

PSSailpoint.IdentityAttributes - the PowerShell module for SailPoint Identity Security API - Identity Attributes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Identities](https://www.powershellgallery.com/Packages/PSSailpoint.Identities/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:19 by OpenAPI Generator Team

PSSailpoint.Identities - the PowerShell module for SailPoint Identity Security API - Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Icons](https://www.powershellgallery.com/Packages/PSSailpoint.Icons/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:14 by OpenAPI Generator Team

PSSailpoint.Icons - the PowerShell module for SailPoint Identity Security API - Icons

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRoleMining](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRoleMining/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:09 by OpenAPI Generator Team

PSSailpoint.IaiRoleMining - the PowerShell module for SailPoint Identity Security API - IAI Role Mining

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRecommendations/2.1.105) | 2.1.105

### Published: 12/18/2026 08:18:02 by OpenAPI Generator Team

PSSailpoint.IaiRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiPeerGroupStrategies](https://www.powershellgallery.com/Packages/PSSailpoint.IaiPeerGroupStrategies/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:55 by OpenAPI Generator Team

PSSailpoint.IaiPeerGroupStrategies - the PowerShell module for SailPoint Identity Security API - IAI Peer Group Strategies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiOutliers](https://www.powershellgallery.com/Packages/PSSailpoint.IaiOutliers/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:49 by OpenAPI Generator Team

PSSailpoint.IaiOutliers - the PowerShell module for SailPoint Identity Security API - IAI Outliers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiCommonAccess](https://www.powershellgallery.com/Packages/PSSailpoint.IaiCommonAccess/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:45 by OpenAPI Generator Team

PSSailpoint.IaiCommonAccess - the PowerShell module for SailPoint Identity Security API - IAI Common Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiAccessRequestRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiAccessRequestRecommendations/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:40 by OpenAPI Generator Team

PSSailpoint.IaiAccessRequestRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Access Request Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.HumanAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountSubtypes/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:33 by OpenAPI Generator Team

PSSailpoint.HumanAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Human Account Subtypes

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GovernanceGroups](https://www.powershellgallery.com/Packages/PSSailpoint.GovernanceGroups/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:25 by OpenAPI Generator Team

PSSailpoint.GovernanceGroups - the PowerShell module for SailPoint Identity Security API - Governance Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.GovCertification](https://www.powershellgallery.com/Packages/PSSailpoint.GovCertification/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:20 by OpenAPI Generator Team

PSSailpoint.GovCertification - the PowerShell module for SailPoint Identity Security API - Next Generation Certification Campaigns

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GlobalTenantSecuritySettings](https://www.powershellgallery.com/Packages/PSSailpoint.GlobalTenantSecuritySettings/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:15 by OpenAPI Generator Team

PSSailpoint.GlobalTenantSecuritySettings - the PowerShell module for SailPoint Identity Security API - Global Tenant Security Settings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Generic](https://www.powershellgallery.com/Packages/PSSailpoint.Generic/2.1.105) | 2.1.105

### Published: 12/18/2026 08:17:03 by OpenAPI Generator Team

PSSailpoint.Generic - the PowerShell module for SailPoint Identity Security API - Generic

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Entitlements](https://www.powershellgallery.com/Packages/PSSailpoint.Entitlements/2.1.105) | 2.1.105

### Published: 12/18/2026 08:16:57 by OpenAPI Generator Team

PSSailpoint.Entitlements - the PowerShell module for SailPoint Identity Security API - Entitlements

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.EntitlementConnections](https://www.powershellgallery.com/Packages/PSSailpoint.EntitlementConnections/2.1.105) | 2.1.105

### Published: 12/18/2026 08:16:52 by OpenAPI Generator Team

PSSailpoint.EntitlementConnections - the PowerShell module for SailPoint Identity Security API - Entitlement Connections

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Dimensions](https://www.powershellgallery.com/Packages/PSSailpoint.Dimensions/2.1.105) | 2.1.105

### Published: 12/18/2026 08:16:46 by OpenAPI Generator Team

PSSailpoint.Dimensions - the PowerShell module for SailPoint Identity Security API - Dimensions

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Devices](https://www.powershellgallery.com/Packages/PSSailpoint.Devices/2.1.105) | 2.1.105

### Published: 12/18/2026 08:16:41 by OpenAPI Generator Team

PSSailpoint.Devices - the PowerShell module for SailPoint Identity Security API - Devices

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.DeclassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.DeclassifySource/2.1.105) | 2.1.105

### Published: 12/18/2026 08:16:35 by OpenAPI Generator Team

PSSailpoint.DeclassifySource - the PowerShell module for SailPoint Identity Security API - Declassify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataSegmentation](https://www.powershellgallery.com/Packages/PSSailpoint.DataSegmentation/2.1.105) | 2.1.105

### Published: 12/18/2026 08:16:31 by OpenAPI Generator Team

PSSailpoint.DataSegmentation - the PowerShell module for SailPoint Identity Security API - Data Segmentation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataAccessSecurity](https://www.powershellgallery.com/Packages/PSSailpoint.DataAccessSecurity/2.1.105) | 2.1.105

### Published: 12/18/2026 08:16:26 by OpenAPI Generator Team

PSSailpoint.DataAccessSecurity - the PowerShell module for SailPoint Identity Security API - Data Access Security

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomUserLevels](https://www.powershellgallery.com/Packages/PSSailpoint.CustomUserLevels/2.1.105) | 2.1.105

### Published: 12/18/2026 08:16:20 by OpenAPI Generator Team

PSSailpoint.CustomUserLevels - the PowerShell module for SailPoint Identity Security API - Custom User Levels

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomPasswordInstructions](https://www.powershellgallery.com/Packages/PSSailpoint.CustomPasswordInstructions/2.1.105) | 2.1.105

### Published: 12/18/2026 08:15:14 by OpenAPI Generator Team

PSSailpoint.CustomPasswordInstructions - the PowerShell module for SailPoint Identity Security API - Custom Password Instructions

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomForms](https://www.powershellgallery.com/Packages/PSSailpoint.CustomForms/2.1.105) | 2.1.105

### Published: 12/18/2026 08:15:09 by OpenAPI Generator Team

PSSailpoint.CustomForms - the PowerShell module for SailPoint Identity Security API - Custom Forms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Credentials](https://www.powershellgallery.com/Packages/PSSailpoint.Credentials/2.1.105) | 2.1.105

### Published: 12/18/2026 08:15:04 by OpenAPI Generator Team

PSSailpoint.Credentials - the PowerShell module for SailPoint Identity Security API - Credentials

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Connectors](https://www.powershellgallery.com/Packages/PSSailpoint.Connectors/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:59 by OpenAPI Generator Team

PSSailpoint.Connectors - the PowerShell module for SailPoint Identity Security API - Connectors

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorRuleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorRuleManagement/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:53 by OpenAPI Generator Team

PSSailpoint.ConnectorRuleManagement - the PowerShell module for SailPoint Identity Security API - Connector Rule Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorCustomizers](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorCustomizers/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:47 by OpenAPI Generator Team

PSSailpoint.ConnectorCustomizers - the PowerShell module for SailPoint Identity Security API - Connector Customizers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConfigurationHub](https://www.powershellgallery.com/Packages/PSSailpoint.ConfigurationHub/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:43 by OpenAPI Generator Team

PSSailpoint.ConfigurationHub - the PowerShell module for SailPoint Identity Security API - Configuration Hub

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ClassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.ClassifySource/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:37 by OpenAPI Generator Team

PSSailpoint.ClassifySource - the PowerShell module for SailPoint Identity Security API - Classify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Certifications](https://www.powershellgallery.com/Packages/PSSailpoint.Certifications/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:32 by OpenAPI Generator Team

PSSailpoint.Certifications - the PowerShell module for SailPoint Identity Security API - Certifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationSummaries](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationSummaries/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:27 by OpenAPI Generator Team

PSSailpoint.CertificationSummaries - the PowerShell module for SailPoint Identity Security API - Certification Summaries

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationCampaigns](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationCampaigns/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:23 by OpenAPI Generator Team

PSSailpoint.CertificationCampaigns - the PowerShell module for SailPoint Identity Security API - Certification Campaigns

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationCampaignFilters](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationCampaignFilters/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:18 by OpenAPI Generator Team

PSSailpoint.CertificationCampaignFilters - the PowerShell module for SailPoint Identity Security API - Certification Campaign Filters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Capabilities](https://www.powershellgallery.com/Packages/PSSailpoint.Capabilities/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:11 by OpenAPI Generator Team

PSSailpoint.Capabilities - the PowerShell module for SailPoint Identity Security API - Capabilities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.BusinessApplications](https://www.powershellgallery.com/Packages/PSSailpoint.BusinessApplications/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:07 by OpenAPI Generator Team

PSSailpoint.BusinessApplications - the PowerShell module for SailPoint Identity Security API - Business Applications

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Branding](https://www.powershellgallery.com/Packages/PSSailpoint.Branding/2.1.105) | 2.1.105

### Published: 12/18/2026 08:14:02 by OpenAPI Generator Team

PSSailpoint.Branding - the PowerShell module for SailPoint Identity Security API - Branding

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthUsers](https://www.powershellgallery.com/Packages/PSSailpoint.AuthUsers/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:57 by OpenAPI Generator Team

PSSailpoint.AuthUsers - the PowerShell module for SailPoint Identity Security API - Auth Users

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthProfile](https://www.powershellgallery.com/Packages/PSSailpoint.AuthProfile/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:52 by OpenAPI Generator Team

PSSailpoint.AuthProfile - the PowerShell module for SailPoint Identity Security API - Auth Profile

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Apps](https://www.powershellgallery.com/Packages/PSSailpoint.Apps/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:46 by OpenAPI Generator Team

PSSailpoint.Apps - the PowerShell module for SailPoint Identity Security API - Apps

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Approvals](https://www.powershellgallery.com/Packages/PSSailpoint.Approvals/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:40 by OpenAPI Generator Team

PSSailpoint.Approvals - the PowerShell module for SailPoint Identity Security API - Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApplicationDiscovery](https://www.powershellgallery.com/Packages/PSSailpoint.ApplicationDiscovery/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:34 by OpenAPI Generator Team

PSSailpoint.ApplicationDiscovery - the PowerShell module for SailPoint Identity Security API - Application Discovery

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApiUsage](https://www.powershellgallery.com/Packages/PSSailpoint.ApiUsage/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:27 by OpenAPI Generator Team

PSSailpoint.ApiUsage - the PowerShell module for SailPoint Identity Security API - Api Usage

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Accounts](https://www.powershellgallery.com/Packages/PSSailpoint.Accounts/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:20 by OpenAPI Generator Team

PSSailpoint.Accounts - the PowerShell module for SailPoint Identity Security API - Accounts

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountUsages](https://www.powershellgallery.com/Packages/PSSailpoint.AccountUsages/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:13 by OpenAPI Generator Team

PSSailpoint.AccountUsages - the PowerShell module for SailPoint Identity Security API - Account Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountRequestConfig](https://www.powershellgallery.com/Packages/PSSailpoint.AccountRequestConfig/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:06 by OpenAPI Generator Team

PSSailpoint.AccountRequestConfig - the PowerShell module for SailPoint Identity Security API - Account Request Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.AccountDeletionRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccountDeletionRequests/2.1.105) | 2.1.105

### Published: 12/18/2026 08:13:00 by OpenAPI Generator Team

PSSailpoint.AccountDeletionRequests - the PowerShell module for SailPoint Identity Security API - Account Deletion Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountAggregations](https://www.powershellgallery.com/Packages/PSSailpoint.AccountAggregations/2.1.105) | 2.1.105

### Published: 12/18/2026 08:12:54 by OpenAPI Generator Team

PSSailpoint.AccountAggregations - the PowerShell module for SailPoint Identity Security API - Account Aggregations

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountActivities](https://www.powershellgallery.com/Packages/PSSailpoint.AccountActivities/2.1.105) | 2.1.105

### Published: 12/18/2026 08:12:47 by OpenAPI Generator Team

PSSailpoint.AccountActivities - the PowerShell module for SailPoint Identity Security API - Account Activities

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequests/2.1.105) | 2.1.105

### Published: 12/18/2026 08:12:40 by OpenAPI Generator Team

PSSailpoint.AccessRequests - the PowerShell module for SailPoint Identity Security API - Access Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestIdentityMetrics](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestIdentityMetrics/2.1.105) | 2.1.105

### Published: 12/18/2026 08:12:34 by OpenAPI Generator Team

PSSailpoint.AccessRequestIdentityMetrics - the PowerShell module for SailPoint Identity Security API - Access Request Identity Metrics

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestApprovals](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestApprovals/2.1.105) | 2.1.105

### Published: 12/18/2026 08:12:27 by OpenAPI Generator Team

PSSailpoint.AccessRequestApprovals - the PowerShell module for SailPoint Identity Security API - Access Request Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.AccessProfiles/2.1.105) | 2.1.105

### Published: 12/18/2026 08:12:21 by OpenAPI Generator Team

PSSailpoint.AccessProfiles - the PowerShell module for SailPoint Identity Security API - Access Profiles

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessModelMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.AccessModelMetadata/2.1.105) | 2.1.105

### Published: 12/18/2026 08:12:15 by OpenAPI Generator Team

PSSailpoint.AccessModelMetadata - the PowerShell module for SailPoint Identity Security API - Access Model Metadata

__Downloads__: 8 | __Repository__: 

## [OSDCloud](https://www.powershellgallery.com/Packages/OSDCloud/26.12.18.1) | 26.12.18.1

### Published: 12/18/2026 06:24:00 by David Segura

Recast OSDCloud PowerShell Module.
PowerShell module for OSDCloud v2 deployment automation and WinpeStartup from recastsoftware.com.
Includes operating system, driver pack, and device provisioning workflows.
Windows 11 26H2 GA Release

__Downloads__: 117,370 | __Repository__: https://github.com/RecastSoftware/RecastOSDCloud

## [autographps-sdk](https://www.powershellgallery.com/Packages/autographps-sdk/0.33.0) | 0.33.0

### Published: 12/18/2026 06:11:02 by Adam Edwards

PowerShell SDK for Microsoft Graph automation

__Downloads__: 19,153 | __Repository__: https://github.com/adamedx/autographps-sdk

## [Celerium](https://www.powershellgallery.com/Packages/Celerium/2.0.3) | 2.0.3

### Published: 12/18/2026 05:38:23 by David Schulte

Celerium PowerShell - Installs & imports every Celerium PowerShell wrapper (AutoTask, Auvik, DattoBCDR, DattoEDR, DattoRMM, GitHub, Inky, ITGlue, KQM, MyITProcess, RocketCyber, SentinelOne, & vPenTest) so that every function of every wrapper is available after a single import. Supports Windows PowerShell 5.1 and PowerShell 7+ on Windows, Linux, & macOS

__Downloads__: 100 | __Repository__: https://github.com/Celerium/Celerium-PowerShell

## [Celerium.AutoTask](https://www.powershellgallery.com/Packages/Celerium.AutoTask/2.1.0) | 2.1.0

### Published: 12/18/2026 03:12:43 by David Schulte

This module provides a PowerShell wrapper for the AutoTask (Datto|Autotask PSA) REST API. Every resource & operation of the AutoTask OpenAPI spec is supported by generic functions: GET = Get-AutoTaskResource, POST = New-AutoTaskResource, PATCH & PUT = Set-AutoTaskResource, DELETE = Remove-AutoTaskResource. Resource names are validated & tab-completed from the spec. Read (GET & query) requests work as normal. Write (POST, PUT, PATCH, DELETE) functions support -WhatIf & ask for confirmation before a request is sent

__Downloads__: 0 | __Repository__: https://github.com/Celerium/Celerium.AutoTask

## [Celerium.vPenTest](https://www.powershellgallery.com/Packages/Celerium.vPenTest/1.1.0) | 1.1.0

### Published: 12/18/2026 00:01:37 by David Schulte

This module provides a PowerShell wrapper for the vPenTest REST API (v3). vPenTest is an automated penetration testing platform from Vonahi Security (Kaseya). The API is read-only, so every function is a Get- function that returns companies, agents, assessments, findings, reports, & schedules. Supports Windows PowerShell 5.1 and PowerShell 7+ on Windows, Linux, & macOS

__Downloads__: 0 | __Repository__: https://github.com/Celerium/Celerium.vPenTest

## [Celerium.SentinelOne](https://www.powershellgallery.com/Packages/Celerium.SentinelOne/1.1.0) | 1.1.0

### Published: 12/17/2026 23:38:37 by David Schulte

This module provides a PowerShell wrapper for the SentinelOne Management Console REST API (v2.1). Every endpoint has a function: GET = Get-SentinelOne*, POST, PUT, & PATCH = Set-SentinelOne*, DELETE = Remove-SentinelOne*, & every function has a short S1 alias (Get-S1*). Read (GET) requests work as normal. Write (POST, PUT, PATCH, DELETE) functions support -WhatIf & ask for confirmation before a request is sent

__Downloads__: 0 | __Repository__: https://github.com/Celerium/Celerium.SentinelOne

## [Celerium.ITGlue](https://www.powershellgallery.com/Packages/Celerium.ITGlue/2.2.0) | 2.2.0

### Published: 12/17/2026 23:16:58 by David Schulte

This module provides a PowerShell wrapper for the ITGlue REST API, which documents organizations, configurations, contacts, locations, passwords, flexible assets, documents, & more. Every endpoint of the ITGlue OpenAPI spec has a function: GET = Get-ITGlue*, POST = New-ITGlue*, PATCH = Set-ITGlue*, DELETE = Remove-ITGlue*. Read (GET) requests work as normal. Write (POST, PATCH, DELETE) functions support -WhatIf & ask for confirmation before a request is sent

__Downloads__: 319 | __Repository__: https://github.com/Celerium/Celerium.ITGlue

## [AOVPNTools](https://www.powershellgallery.com/Packages/AOVPNTools/1.11.0) | 1.11.0

### Published: 12/17/2026 22:41:39 by Richard M. Hicks

PowerShell module for configuring, optimizing, and troubleshooting Windows Server Routing and Remote Access Service (RRAS) for Always On VPN.

__Downloads__: 52,163 | __Repository__: https://github.com/richardhicks/aovpntools

## [ndt](https://www.powershellgallery.com/Packages/ndt/1.0.85) | 1.0.85

### Published: 12/17/2026 21:25:11 by NDT

NDT Deployment Toolkit - installs and configures an NDT deployment share.

__Downloads__: 43 | __Repository__: https://github.com/AB-Lindex/NDT-NextGenerationDeploymentToolkit

## [IntuneGraphKit](https://www.powershellgallery.com/Packages/IntuneGraphKit/0.3.0) | 0.3.0

### Published: 12/17/2026 21:13:47 by Juan Andres Rodriguez

Turn your Microsoft Intune tenant into an interactive relationship graph, and ask your AI why a policy applies through the bundled MCP server. See what applies to a device or user and why, preview a group's blast radius, find broken assignments. Read-only Graph, offline demo, self-contained HTML viewer. Zero write scopes.

__Downloads__: 0 | __Repository__: https://github.com/juandresrodca/IntuneGraph

## [PwshAnsi](https://www.powershellgallery.com/Packages/PwshAnsi/0.1.11) | 0.1.11

### Published: 12/17/2026 19:54:38 by efthymios-ks

Zero-dependency ANSI terminal rendering for PowerShell: tables, trees, panels, charts, prompts, and more. Format-Ansi* builds a renderable, Out-AnsiHost paints it.

__Downloads__: 0 | __Repository__: https://github.com/efthymios-ks/PwshAnsi

## [PwshSetup](https://www.powershellgallery.com/Packages/PwshSetup/0.0.4) | 0.0.4

### Published: 12/17/2026 19:54:34 by efthymios-ks

Machine setup as ordered PowerShell steps: checks what is done, runs the rest, restarts and carries on by itself. Drawn with PwshAnsi.

__Downloads__: 0 | __Repository__: https://github.com/efthymios-ks/PwshSetup

## [Nitrogen](https://www.powershellgallery.com/Packages/Nitrogen/1.7.0) | 1.7.0

### Published: 12/17/2026 19:40:21 by David Stein

Stuff a little AI into diagnosing your local machine with AI assistance

__Downloads__: 0 | __Repository__: https://github.com/Skatterbrainz/Nitrogen

## [Lenovo.Client.RepositoryManager](https://www.powershellgallery.com/Packages/Lenovo.Client.RepositoryManager/1.0.5) | 1.0.5

### Published: 12/17/2026 18:52:11 by Lenovo Commercial Deployment Readiness Team

Manage local Lenovo device update repositories. Replacement for ThinkVantage Update Retriever.

__Downloads__: 107 | __Repository__: 

## [ServerRake](https://www.powershellgallery.com/Packages/ServerRake/1.2.0) | 1.2.0

### Published: 12/17/2026 18:48:33 by Raul Reyes

ServerRake is a tool designed to facilitate a quick reponse to sudden and often unexpected issues in a given environment. Tools can be used across a single VM or many VMs at a time, providing visibility and access to various system resources at the operating system and virtualization levels. With common tasks scripted in pre-defined functions, ServerRake gives the user a way of quickly deploying a troubleshooting strategy during urgent incidents.

__Downloads__: 0 | __Repository__: https://gitlab.com/raul.reyes1/ServerRake/-/tree/b4cf49ed74201a937118283322a0f30a0478d51f/

## [PowerUserJobs](https://www.powershellgallery.com/Packages/PowerUserJobs/1.1.0) | 1.1.0

### Published: 12/17/2026 16:26:06 by PowerUserJobs

Search live Microsoft 365, SharePoint, Teams, Power Platform, Dynamics 365 and Azure jobs from PowerUserJobs.com. Read-only, no account or API key.

__Downloads__: 0 | __Repository__: https://poweruserjobs.com/tools/powershell

## [powerxml](https://www.powershellgallery.com/Packages/powerxml/0.9.3) | 0.9.3

### Published: 12/17/2026 16:02:07 by John Dziurłaj

Frontend to various XML processing tools, including XSLT processors and XProc engines. Provides a consistent interface for running transformations and pipelines, with support for parameter passing and input/output management.

__Downloads__: 0 | __Repository__: https://github.com/theturnout/PowerXML

## [EntraAuth](https://www.powershellgallery.com/Packages/EntraAuth/2.0.89) | 2.0.89

### Published: 12/17/2026 15:15:24 by Friedrich Weinmann

Get Tokens from Entra ID

__Downloads__: 51,777 | __Repository__: https://github.com/FriedrichWeinmann/EntraAuth

## [ISHDeploy](https://www.powershellgallery.com/Packages/ISHDeploy/3.1.8) | 3.1.8

### Published: 12/17/2026 14:53:23 by RWS Group for and on behalf of its affiliates and subsidiaries

Deployment automation module for Tridion Docs Content Manager of versions starting from 15.0.0 to 15.4 (Knowledge Center Content Manager, LiveContent Architect, Trisoft InfoShare)

__Downloads__: 9,328 | __Repository__: 

## [InforcerCommunity](https://www.powershellgallery.com/Packages/InforcerCommunity/1.4.0) | 1.4.0

### Published: 12/17/2026 14:31:28 by Roy Klooster

Community PowerShell module for the Inforcer API. Created by Roy Klooster. Not owned or officially maintained by Inforcer.

__Downloads__: 179 | __Repository__: https://github.com/royklo/InforcerCommunity

## [Devdeer.Caf](https://www.powershellgallery.com/Packages/Devdeer.Caf/0.37.0) | 0.37.0

### Published: 12/17/2026 12:30:31 by DEVDEER

This package contains functionality to prepare and manage Microsoft Azure Tenants aligned to Microsoft Cloud Adoption Framework.

__Downloads__: 5,746 | __Repository__: https://docs.devdeer.io/caf/devdeer-caf-overview.html

## [Fortytwo.Collections.Criteria](https://www.powershellgallery.com/Packages/Fortytwo.Collections.Criteria/1.66.0) | 1.66.0

### Published: 12/17/2026 11:58:33 by Fortytwo

Client for the Fortytwo Galaxy Collections Criteria API, which allows you to create and manage collection criteria for various applications and services.

__Downloads__: 156 | __Repository__: 

## [RealmJoin](https://www.powershellgallery.com/Packages/RealmJoin/2.5.1) | 2.5.1

### Published: 12/17/2026 11:46:13 by glueckkanja

PowerShell module for managing RealmJoin (https://www.realmjoin.com/) tenant.

__Downloads__: 2,130 | __Repository__: https://www.realmjoin.com/

## [PSNotify](https://www.powershellgallery.com/Packages/PSNotify/0.4.0) | 0.4.0

### Published: 12/17/2026 11:16:32 by florian.von.bracht@apteco.de

Apteco PS Modules - PowerShell Notify

This module allows you to trigger messages via email, Telegram, Slack, Teams, generic webhooks
and a local Mock channel for testing. You can use the channels separated from each other or
combined as a group, when you want to inform via multiple different channels.

Have a look at the GitHub repository for more information: https://github.com/Apteco/AptecoPSModules/tree/main/PSNotify

__Downloads__: 234 | __Repository__: https://github.com/Apteco/AptecoPSModules/tree/main/PSNotify

## [KubeBuddy](https://www.powershellgallery.com/Packages/KubeBuddy/0.0.40) | 0.0.40

### Published: 12/17/2026 10:49:32 by Richard Hooper

KubeBuddy - A Kubernetes assistant for PowerShell.

__Downloads__: 434 | __Repository__: https://kubebuddy.io/

## [Fos.Meraki](https://www.powershellgallery.com/Packages/Fos.Meraki/0.1.0) | 0.1.0

### Published: 12/17/2026 09:58:53 by Birk Føste

PowerShell cmdlets and a .NET client for the Cisco Meraki Dashboard API v1 - organizations, networks, devices, clients and every other resource. Generated by FosRest from Cisco's published OpenAPI description. Fos.Meraki is not affiliated with, endorsed or certified by Cisco. Cisco and Meraki are trademarks of Cisco Systems, Inc.

__Downloads__: 0 | __Repository__: https://github.com/FosteIT/Fos.Meraki

## [RelaxedIT.Update](https://www.powershellgallery.com/Packages/RelaxedIT.Update/0.1.8) | 0.1.8

### Published: 12/17/2026 09:34:45 by Josef Lahmer

relaxed IT Update

__Downloads__: 1,763 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.Search](https://www.powershellgallery.com/Packages/RelaxedIT.Search/0.1.8) | 0.1.8

### Published: 12/17/2026 09:34:39 by Josef Lahmer

relaxed IT Search: local scripted search (Markdown brain, big CSV exports, PowerShell commands) that returns only the relevant hits, so an LLM context stays small. No AI, runs offline.

__Downloads__: 0 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.EnergySaver](https://www.powershellgallery.com/Packages/RelaxedIT.EnergySaver/0.1.8) | 0.1.8

### Published: 12/17/2026 09:34:35 by Josef Lahmer

relaxed IT EnergySaver

__Downloads__: 1,756 | __Repository__: https://github.com/josy1024/RelaxedIT

## [RelaxedIT.3rdParty](https://www.powershellgallery.com/Packages/RelaxedIT.3rdParty/0.1.8) | 0.1.8

### Published: 12/17/2026 09:34:29 by Josef Lahmer

relaxed IT 3rdParty

__Downloads__: 1,333 | __Repository__: 

## [RelaxedIT.AzLog](https://www.powershellgallery.com/Packages/RelaxedIT.AzLog/0.1.8) | 0.1.8

### Published: 12/17/2026 09:34:24 by Josef Lahmer

RelaxedIT AzLog - Azure Data Tables Logging

__Downloads__: 1,508 | __Repository__: 

## [RelaxedIT.Tools](https://www.powershellgallery.com/Packages/RelaxedIT.Tools/0.1.8) | 0.1.8

### Published: 12/17/2026 09:34:17 by Josef Lahmer

relaxed IT Tools

__Downloads__: 1,548 | __Repository__: 

## [RelaxedIT](https://www.powershellgallery.com/Packages/RelaxedIT/0.1.8) | 0.1.8

### Published: 12/17/2026 09:34:12 by Josef Lahmer

relaxed IT client management scripts

__Downloads__: 3,245 | __Repository__: https://github.com/josy1024/RelaxedIT

## [Nexthink-vSphere-Connector](https://www.powershellgallery.com/Packages/Nexthink-vSphere-Connector/0.0.24) | 0.0.24

### Published: 12/17/2026 08:36:18 by Nexthink

Nexthink vSphere Hypervisor Connector Module for PowerShell

__Downloads__: 157 | __Repository__: 

## [Nexthink-Citrix-Connector](https://www.powershellgallery.com/Packages/Nexthink-Citrix-Connector/1.7.17) | 1.7.17

### Published: 12/17/2026 08:36:04 by Nexthink

Nexthink Citrix Connector Module for PowerShell

__Downloads__: 279 | __Repository__: 

## [Nexthink-Nutanix-Connector](https://www.powershellgallery.com/Packages/Nexthink-Nutanix-Connector/1.1.1) | 1.1.1

### Published: 12/17/2026 08:36:02 by Nexthink

Nexthink Nutanix AHV Hypervisor Connector Module for PowerShell

__Downloads__: 0 | __Repository__: 

## [Nexthink-Omnissa-Connector](https://www.powershellgallery.com/Packages/Nexthink-Omnissa-Connector/0.2.21) | 0.2.21

### Published: 12/17/2026 08:34:52 by Nexthink

Nexthink Omnissa Connector Module for PowerShell

__Downloads__: 245 | __Repository__: 

## [PSSailpoint](https://www.powershellgallery.com/Packages/PSSailpoint/2.1.104) | 2.1.104

### Published: 12/17/2026 08:32:02 by Sailpoint Developer Relations

PSSailpoint - the PowerShell module for IdentityNow

__Downloads__: 28,212 | __Repository__: 

## [PSSailpoint.NERMV2025](https://www.powershellgallery.com/Packages/PSSailpoint.NERMV2025/2.1.104) | 2.1.104

### Published: 12/17/2026 08:30:32 by OpenAPI Generator Team

PSSailpoint.NERMV2025 - the PowerShell module for NERM API v2025

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.NERM](https://www.powershellgallery.com/Packages/PSSailpoint.NERM/2.1.104) | 2.1.104

### Published: 12/17/2026 08:30:27 by OpenAPI Generator Team

PSSailpoint.NERM - the PowerShell module for NERM API

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.Workflows](https://www.powershellgallery.com/Packages/PSSailpoint.Workflows/2.1.104) | 2.1.104

### Published: 12/17/2026 08:30:20 by OpenAPI Generator Team

PSSailpoint.Workflows - the PowerShell module for SailPoint Identity Security API - Workflows

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.WorkReassignment](https://www.powershellgallery.com/Packages/PSSailpoint.WorkReassignment/2.1.104) | 2.1.104

### Published: 12/17/2026 08:30:15 by OpenAPI Generator Team

PSSailpoint.WorkReassignment - the PowerShell module for SailPoint Identity Security API - Work Reassignment

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.WorkItems](https://www.powershellgallery.com/Packages/PSSailpoint.WorkItems/2.1.104) | 2.1.104

### Published: 12/17/2026 08:30:09 by OpenAPI Generator Team

PSSailpoint.WorkItems - the PowerShell module for SailPoint Identity Security API - Work Items

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.UiPlugins](https://www.powershellgallery.com/Packages/PSSailpoint.UiPlugins/2.1.104) | 2.1.104

### Published: 12/17/2026 08:30:03 by OpenAPI Generator Team

PSSailpoint.UiPlugins - the PowerShell module for SailPoint Identity Security API - UI Plugins

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Triggers](https://www.powershellgallery.com/Packages/PSSailpoint.Triggers/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:53 by OpenAPI Generator Team

PSSailpoint.Triggers - the PowerShell module for SailPoint Identity Security API - Triggers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Transforms](https://www.powershellgallery.com/Packages/PSSailpoint.Transforms/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:48 by OpenAPI Generator Team

PSSailpoint.Transforms - the PowerShell module for SailPoint Identity Security API - Transforms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TenantContext](https://www.powershellgallery.com/Packages/PSSailpoint.TenantContext/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:42 by OpenAPI Generator Team

PSSailpoint.TenantContext - the PowerShell module for SailPoint Identity Security API - Tenant Context

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Tenant](https://www.powershellgallery.com/Packages/PSSailpoint.Tenant/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:37 by OpenAPI Generator Team

PSSailpoint.Tenant - the PowerShell module for SailPoint Identity Security API - Tenant

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TaskManagement](https://www.powershellgallery.com/Packages/PSSailpoint.TaskManagement/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:32 by OpenAPI Generator Team

PSSailpoint.TaskManagement - the PowerShell module for SailPoint Identity Security API - Task Management

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Tags](https://www.powershellgallery.com/Packages/PSSailpoint.Tags/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:27 by OpenAPI Generator Team

PSSailpoint.Tags - the PowerShell module for SailPoint Identity Security API - Tags

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.TaggedObjects](https://www.powershellgallery.com/Packages/PSSailpoint.TaggedObjects/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:21 by OpenAPI Generator Team

PSSailpoint.TaggedObjects - the PowerShell module for SailPoint Identity Security API - Tagged Objects

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SuggestedEntitlementDescription](https://www.powershellgallery.com/Packages/PSSailpoint.SuggestedEntitlementDescription/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:16 by OpenAPI Generator Team

PSSailpoint.SuggestedEntitlementDescription - the PowerShell module for SailPoint Identity Security API - Suggested Entitlement Description

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SpConfig](https://www.powershellgallery.com/Packages/PSSailpoint.SpConfig/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:10 by OpenAPI Generator Team

PSSailpoint.SpConfig - the PowerShell module for SailPoint Identity Security API - SP-Config

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Sources](https://www.powershellgallery.com/Packages/PSSailpoint.Sources/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:05 by OpenAPI Generator Team

PSSailpoint.Sources - the PowerShell module for SailPoint Identity Security API - Sources

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SourceUsages](https://www.powershellgallery.com/Packages/PSSailpoint.SourceUsages/2.1.104) | 2.1.104

### Published: 12/17/2026 08:29:00 by OpenAPI Generator Team

PSSailpoint.SourceUsages - the PowerShell module for SailPoint Identity Security API - Source Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SodViolations](https://www.powershellgallery.com/Packages/PSSailpoint.SodViolations/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:54 by OpenAPI Generator Team

PSSailpoint.SodViolations - the PowerShell module for SailPoint Identity Security API - SOD Violations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.SodPolicies/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:49 by OpenAPI Generator Team

PSSailpoint.SodPolicies - the PowerShell module for SailPoint Identity Security API - SOD Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodControls](https://www.powershellgallery.com/Packages/PSSailpoint.SodControls/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:42 by OpenAPI Generator Team

PSSailpoint.SodControls - the PowerShell module for SailPoint Identity Security API - SOD Controls

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.SimIntegrations](https://www.powershellgallery.com/Packages/PSSailpoint.SimIntegrations/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:36 by OpenAPI Generator Team

PSSailpoint.SimIntegrations - the PowerShell module for SailPoint Identity Security API - SIM Integrations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Segments](https://www.powershellgallery.com/Packages/PSSailpoint.Segments/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:21 by OpenAPI Generator Team

PSSailpoint.Segments - the PowerShell module for SailPoint Identity Security API - Segments

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SearchAttributeConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.SearchAttributeConfiguration/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:16 by OpenAPI Generator Team

PSSailpoint.SearchAttributeConfiguration - the PowerShell module for SailPoint Identity Security API - Search Attribute Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Search](https://www.powershellgallery.com/Packages/PSSailpoint.Search/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:11 by OpenAPI Generator Team

PSSailpoint.Search - the PowerShell module for SailPoint Identity Security API - Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ScheduledSearch](https://www.powershellgallery.com/Packages/PSSailpoint.ScheduledSearch/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:06 by OpenAPI Generator Team

PSSailpoint.ScheduledSearch - the PowerShell module for SailPoint Identity Security API - Scheduled Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SavedSearch](https://www.powershellgallery.com/Packages/PSSailpoint.SavedSearch/2.1.104) | 2.1.104

### Published: 12/17/2026 08:28:01 by OpenAPI Generator Team

PSSailpoint.SavedSearch - the PowerShell module for SailPoint Identity Security API - Saved Search

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Roles](https://www.powershellgallery.com/Packages/PSSailpoint.Roles/2.1.104) | 2.1.104

### Published: 12/17/2026 08:27:56 by OpenAPI Generator Team

PSSailpoint.Roles - the PowerShell module for SailPoint Identity Security API - Roles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RolePropagation](https://www.powershellgallery.com/Packages/PSSailpoint.RolePropagation/2.1.104) | 2.1.104

### Published: 12/17/2026 08:27:51 by OpenAPI Generator Team

PSSailpoint.RolePropagation - the PowerShell module for SailPoint Identity Security API - Role Propagation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RoleInsights](https://www.powershellgallery.com/Packages/PSSailpoint.RoleInsights/2.1.104) | 2.1.104

### Published: 12/17/2026 08:27:46 by OpenAPI Generator Team

PSSailpoint.RoleInsights - the PowerShell module for SailPoint Identity Security API - Role Insights

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RequestableObjects](https://www.powershellgallery.com/Packages/PSSailpoint.RequestableObjects/2.1.104) | 2.1.104

### Published: 12/17/2026 08:27:41 by OpenAPI Generator Team

PSSailpoint.RequestableObjects - the PowerShell module for SailPoint Identity Security API - Requestable Objects

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReportsDataExtraction](https://www.powershellgallery.com/Packages/PSSailpoint.ReportsDataExtraction/2.1.104) | 2.1.104

### Published: 12/17/2026 08:27:35 by OpenAPI Generator Team

PSSailpoint.ReportsDataExtraction - the PowerShell module for SailPoint Identity Security API - Reports Data Extraction

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PublicMachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicMachineIdentities/2.1.104) | 2.1.104

### Published: 12/17/2026 08:27:26 by OpenAPI Generator Team

PSSailpoint.PublicMachineIdentities - the PowerShell module for SailPoint Identity Security API - Public Machine Identities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicIdentitiesConfig](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentitiesConfig/2.1.104) | 2.1.104

### Published: 12/17/2026 08:27:21 by OpenAPI Generator Team

PSSailpoint.PublicIdentitiesConfig - the PowerShell module for SailPoint Identity Security API - Public Identities Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PublicIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicIdentities/2.1.104) | 2.1.104

### Published: 12/17/2026 08:27:16 by OpenAPI Generator Team

PSSailpoint.PublicIdentities - the PowerShell module for SailPoint Identity Security API - Public Identities

__Downloads__: 9 | __Repository__: 

*Updated: Monday, 21 December 2026 00:45:14 UTC*
