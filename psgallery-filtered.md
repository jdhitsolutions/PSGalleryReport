# Latest from the PowerShell Gallery Filtered
![PS](images/powershell-emoji.png)

These are the latest 250 modules published to the [PowerShell Gallery](https://powershellgallery.org). Azure and AWS modules published by Microsoft and Amazon have been __excluded__ from this report. The newest modules are listed first. Use `Import-Module` to install them or check the online repository for more information.

## [WinUpdateAll](https://www.powershellgallery.com/Packages/WinUpdateAll/0.2.1) | 0.2.1

### Published: 12/05/2026 18:26:26 by WinUpdateAll contributors

Updates Windows apps (winget), Microsoft Store apps, Windows Update and Microsoft Defender definitions.

__Downloads__: 0 | __Repository__: https://github.com/axpnet/win-update-all

## [PSScriptBuilder](https://www.powershellgallery.com/Packages/PSScriptBuilder/1.5.0) | 1.5.0

### Published: 12/05/2026 18:21:57 by Tim Hartling

Build a single deployable PowerShell script from a multi-file project. PSScriptBuilder resolves class inheritance and dependency order automatically using AST analysis - no manual ordering required. Supports classes, enums, functions, template-based output, and release management.

__Downloads__: 39 | __Repository__: https://github.com/PSScriptBuilder/PSScriptBuilder

## [WinUIShell.Server.win-x64](https://www.powershellgallery.com/Packages/WinUIShell.Server.win-x64/0.15.0) | 0.15.0

### Published: 12/05/2026 13:28:19 by mdgrs-mei

Server binaries for WinUIShell module

__Downloads__: 0 | __Repository__: https://github.com/mdgrs-mei/WinUIShell

## [WinUIShell.Server.win-arm64](https://www.powershellgallery.com/Packages/WinUIShell.Server.win-arm64/0.15.0) | 0.15.0

### Published: 12/05/2026 13:24:08 by mdgrs-mei

Server binaries for WinUIShell module

__Downloads__: 0 | __Repository__: https://github.com/mdgrs-mei/WinUIShell

## [WinUIShell](https://www.powershellgallery.com/Packages/WinUIShell/0.15.0) | 0.15.0

### Published: 12/05/2026 11:38:23 by mdgrs-mei

Scripting WinUI 3 with PowerShell

__Downloads__: 1,905 | __Repository__: https://github.com/mdgrs-mei/WinUIShell

## [Pester](https://www.powershellgallery.com/Packages/Pester/6.3.0) | 6.3.0

### Published: 12/05/2026 09:42:41 by Pester Team

Pester provides a framework for running BDD style Tests to execute and validate PowerShell commands inside of PowerShell and offers a powerful set of Mocking Functions that allow tests to mimic and mock the functionality of any command inside of a piece of PowerShell code being tested. Pester tests can execute any command or script that is accessible to a pester test file. This can include functions, Cmdlets, Modules and scripts. Pester can be run in ad hoc style in a console or it can be integrated into the Build scripts of a Continuous Integration system.

__Downloads__: 40,923,786 | __Repository__: https://github.com/Pester/Pester

## [Wgpu](https://www.powershellgallery.com/Packages/Wgpu/0.1.1) | 0.1.1

### Published: 12/05/2026 09:26:18 by Mark Newton

GPU compute, rendering and shader tools for PowerShell through wgpu 30, compiled into the module with Direct3D 12, Vulkan, OpenGL and Metal. Get-WgpuAdapter lists every adapter with its features and limits, and Open-WgpuDevice opens one with all of them but wgpu's experimental features. Buffers and textures stay on the GPU between calls: New-WgpuBuffer takes an array of any numeric type, and Invoke-WgpuCompute runs a WGSL, GLSL or SPIR-V compute shader over arrays or buffers, binding them by position, by name or by group and binding as the shader declares them. Invoke-WgpuMap runs an expression over arrays and Measure-WgpuArray reduces them on the GPU. Textures load from and save to PNG, JPEG and other image files, and Invoke-WgpuRender draws offscreen into them. Test-WgpuShader, Get-WgpuShaderInfo and ConvertTo-WgpuShader validate, inspect and translate WGSL, GLSL and SPIR-V shaders into WGSL, SPIR-V, GLSL, HLSL and MSL with no GPU at all. Every cmdlet also has a Gpu name (Invoke-GpuCompute), and every object has methods for scripts that hold it. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlets are the library, not a wrapper over a command line. Windows x64 and Arm64, Linux x64 and Arm64 (glibc 2.35 and newer), and macOS arm64 and x64 in one module, on PowerShell 7.6 or later and, on Windows, Windows PowerShell 5.1. Source and issues at https://github.com/Variably-Constant/Wgpu; the binding framework at https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/Wgpu

## [Trex](https://www.powershellgallery.com/Packages/Trex/0.3.1) | 0.3.1

### Published: 12/05/2026 09:25:35 by Mark Newton

TREX (Token Regular EXpression) is a regex-shaped pattern language over typed tokens. The lexer reads the input once into typed tokens and a pattern matches over them: a whole number, word, quoted string, IP address, URL, email address, timestamp, version and 18 more kinds are one atom each, and the whitespace between tokens is never written. A capture binds a named register that a later token must equal, a balanced bracket group matches whole, and matching does not backtrack. Twelve property axes read what the input does at each position, and a pattern can ask any of them there.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/trex

## [SubEtha](https://www.powershellgallery.com/Packages/SubEtha/0.6.1) | 0.6.1

### Published: 12/05/2026 09:25:28 by Mark Newton

Shared memory between processes, as PowerShell cmdlets and objects. Rings, queues, channels, locks, atomics, counters and shared collections that several processes on one machine read and write at the same time, each backed by a memory-mapped file that outlives the session that made it. A New- cmdlet makes one and an Open- cmdlet attaches to one another process has already made; the object either one returns carries the operations as methods, and Send-SubEthaItem and Receive-SubEthaItem move items through the pipeline. Bytes cross as byte[] pinned in place rather than copied, and a lock or a hold comes back as an object that releases on Release(), Dispose() or collection. Every cmdlet answers to a shorter name with the SE prefix. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlets are the library, not a wrapper over a command line. Windows x64, Linux x64, macOS arm64 and FreeBSD x64 in one module, on PowerShell 7 and Windows PowerShell 5.1. Source and issues at https://github.com/Variably-Constant/SubEtha; the binding framework at https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/SubEtha

## [SecureFetch](https://www.powershellgallery.com/Packages/SecureFetch/0.2.1) | 0.2.1

### Published: 12/05/2026 09:25:22 by Mark Newton

Post-quantum HTTPS for PowerShell: TLS 1.3 with the X25519MLKEM768 hybrid key exchange, from rustls inside the module. On Windows, neither PowerShell nor .NET offers it by default: both get TLS from SChannel, whose ML-KEM support is Insider Preview only and off by default, so Invoke-WebRequest negotiates classical X25519. Invoke-SecureFetch reports each handshake's protocol, key exchange and cipher suite, refuses with -RequirePostQuantum any server that cannot agree X25519MLKEM768, and handles methods, headers and bodies, https-only redirects, downloads to a file, HTTP proxies, and gzip, deflate, br and zstd bodies. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlet is the library, not a wrapper over a command line. Windows x64, Linux x64 (glibc 2.28+), macOS arm64 and FreeBSD x64, PowerShell 7.4+ and, on Windows, Windows PowerShell 5.1. Source and issues at https://github.com/Variably-Constant/SecureFetch; the binding framework at https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/SecureFetch

## [PWRSWriteColorEX](https://www.powershellgallery.com/Packages/PWRSWriteColorEX/1.2.3) | 1.2.3

### Published: 12/05/2026 09:25:17 by Mark Newton

Colored and styled console output for PowerShell: TrueColor, ANSI 256 and 16 colors, gradients, markup, highlighting, links, text styles, style profiles, padding and wrapping that count wide characters, and logging to a file. The commands, parameters, aliases and output of PSWriteColorEX (https://github.com/MarkusMcNugen/PSWriteColorEX), so a script written for it runs unchanged. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlets are the library, not a wrapper over a command line. Windows x64 and arm64, Linux x64 and arm64 (glibc 2.35 and newer), macOS arm64 and x64, and FreeBSD x64 in one module, on PowerShell 7.4 or later and, on Windows, Windows PowerShell 5.1. Source and issues at https://github.com/Variably-Constant/PWRSWriteColorEX; the binding framework at https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/PWRSWriteColorEX

## [Zstd](https://www.powershellgallery.com/Packages/Zstd/0.2.1) | 0.2.1

### Published: 12/05/2026 09:25:12 by Mark Newton

Zstandard (zstd) compression for PowerShell. Windows PowerShell 5.1 and PowerShell 7.6 have no zstd of their own, and .NET adds it only in .NET 11. Compress-Zstd, Expand-Zstd and New-ZstdDictionary run libzstd 1.5.7, the reference implementation, compiled into the module: files and piped bytes, levels 1 to 22, up to 256 worker threads, trained dictionaries, a checksum in every frame, and -MaxMemory to cap what a command commits. Bound directly to Rust with PoWerRuSt (pwrs), Rust bindings for writing PowerShell binary modules in the spirit of PyO3: the cmdlets are the library, not a wrapper over a command line. Windows x64 and Arm64, PowerShell 7.4+ and Windows PowerShell 5.1, no Visual C++ Redistributable needed. Source and issues at https://github.com/Variably-Constant/Zstd; the binding framework at https://github.com/Variably-Constant/PWRS and https://crates.io/crates/PoWerRuSt.

__Downloads__: 0 | __Repository__: https://github.com/Variably-Constant/Zstd

## [Xcd](https://www.powershellgallery.com/Packages/Xcd/1.1.1) | 1.1.1

### Published: 12/05/2026 08:44:14 by involvex

Smart directory navigation and file viewing (extended cd)

__Downloads__: 0 | __Repository__: https://github.com/involvex/xcd

## [PowerDataOps](https://www.powershellgallery.com/Packages/PowerDataOps/2.0.0.81) | 2.0.0.81

### Published: 12/05/2026 08:27:00 by Aymeric Mouillé

PowerShell module for Microsoft Dataverse (ex Common Data Service) and Power Platform automation (Data Management, administration and DevOps activities)

__Downloads__: 173,273 | __Repository__: https://github.com/AymericM78/PowerDataOps

## [MaesterCloud](https://www.powershellgallery.com/Packages/MaesterCloud/0.2.50) | 0.2.50

### Published: 12/05/2026 07:06:19 by Maester Cloud Team

Deploys and configures Maester Cloud self-hosted, and sends Maester reports to it.

__Downloads__: 0 | __Repository__: https://maester.cloud/

## [VideoTools](https://www.powershellgallery.com/Packages/VideoTools/1.10.0.2) | 1.10.0.2

### Published: 12/05/2026 07:04:31 by hacksoft

FFMpeg encoder / FFMpeg Command line builder, HW Accels Detection (decode/encode), Get Media infos, count frames

__Downloads__: 0 | __Repository__: https://github.com/hacksoft2/VideoTools

## [HWInformation](https://www.powershellgallery.com/Packages/HWInformation/1.1.0.5) | 1.1.0.5

### Published: 12/05/2026 07:04:17 by hacksoft

Detect CPU, memory, and GPUs inventory from the local computer.

__Downloads__: 0 | __Repository__: https://github.com/hacksoft2/HWInformation

## [GPUInfo](https://www.powershellgallery.com/Packages/GPUInfo/1.3.2.5) | 1.3.2.5

### Published: 12/05/2026 07:04:05 by hacksoft

Detect HW FFMpeg decoders/encoders, Discover GPUs Infos

__Downloads__: 0 | __Repository__: https://github.com/hacksoft2/GPUInfo

## [PoSh-oVirt](https://www.powershellgallery.com/Packages/PoSh-oVirt/4.5.5.1570029) | 4.5.5.1570029

### Published: 12/05/2026 04:31:10 by Authored by David A. Stewart

Powershell functions for Managing Oracle Linux Virtualization Manager (or oVirt)

__Downloads__: 90 | __Repository__: https://www.powershellgallery.com/packages/PoSh-oVirt

## [XDRInternals](https://www.powershellgallery.com/Packages/XDRInternals/1.0.43) | 1.0.43

### Published: 12/05/2026 03:23:55 by Fabian Bader & Nathan McNulty

The unofficial API cmdlet to interact with the Microsoft Defender XDR portal

__Downloads__: 502 | __Repository__: https://github.com/MSCloudInternals/XDRInternals

## [RiverMeadow.Release.Migrate](https://www.powershellgallery.com/Packages/RiverMeadow.Release.Migrate/1.0.134.836) | 1.0.134.836

### Published: 12/04/2026 22:53:47 by RiverMeadow Engineering Team

Provides cmdlets for starting migration of applications to supported clouds using the RiverMeadow platform.

__Downloads__: 2,181 | __Repository__: https://migrate.rivermeadow.com/

## [businessdev.ALbuild](https://www.powershellgallery.com/Packages/businessdev.ALbuild/2.78.30332) | 2.78.30332

### Published: 12/04/2026 22:26:55 by 365 business development GmbH

ALbuild: a self-contained toolchain for Microsoft Dynamics 365 Business Central AL development. A single module composed of use-case nested modules (Core, Containers, Apps, Feeds, RuntimePackages, Marketplace, OnPrem, Environments).

__Downloads__: 118 | __Repository__: https://github.com/365businessdev/ALbuild

## [WindmillClient](https://www.powershellgallery.com/Packages/WindmillClient/1.899.0) | 1.899.0

### Published: 12/04/2026 21:54:49 by Windmill Labs

Client for the Windmill platform.

__Downloads__: 17,324 | __Repository__: https://github.com/windmill-labs/windmill/tree/main/powershell-client

## [Stepper](https://www.powershellgallery.com/Packages/Stepper/2026.12.42130) | 2026.12.42130

### Published: 12/04/2026 21:30:46 by Jake Hildreth

A cross-platform PowerShell utility module for creating resumable, step-by-step scripts with automatic state persistence.

__Downloads__: 410 | __Repository__: 

## [Deck](https://www.powershellgallery.com/Packages/Deck/2026.12.42118) | 2026.12.42118

### Published: 12/04/2026 21:18:37 by Jake Hildreth

Deck makes terminal presentations easy!

__Downloads__: 416 | __Repository__: 

## [Devolutions.Pinget.Client](https://www.powershellgallery.com/Packages/Devolutions.Pinget.Client/0.15.0) | 0.15.0

### Published: 12/04/2026 21:00:53 by Devolutions

WinGet-compatible Pinget module for Windows PowerShell and PowerShell 7.

__Downloads__: 228 | __Repository__: https://github.com/Devolutions/pinget

## [ConsoleMonster](https://www.powershellgallery.com/Packages/ConsoleMonster/3.2.0) | 3.2.0

### Published: 12/04/2026 20:28:19 by Przemyslaw Klys

Readable output for the commands you already run, and tables, trees, charts, live runs, dashboards, menus and forms when you need more. One engine for Windows PowerShell 5.1, PowerShell 7 and .NET, with no extra modules to install and plain text when output is redirected.

__Downloads__: 2,849 | __Repository__: https://consolemonster.dev/

## [Posh-ITNewsFeeds](https://www.powershellgallery.com/Packages/Posh-ITNewsFeeds/1.0.0) | 1.0.0

### Published: 12/04/2026 20:03:41 by ITNinja01

Posh-ITNewsFeeds is a PowerShell module that provides cmdlets to retrieve news feeds from various IT news sources, including BleepingComputer, NeoWin, PowerShellIsFun, TechCrunch, The Verge, and WindowsLatest.

__Downloads__: 0 | __Repository__: https://github.com/ITNinja01/Posh-ITNewsFeeds/

## [monkey365](https://www.powershellgallery.com/Packages/monkey365/1.2.0) | 1.2.0

### Published: 12/04/2026 19:16:03 by Juan Garrido

Monkey365 provides a tool that enables security consultants to efficiently perform security configuration reviews across Microsoft 365, Azure subscriptions, and Microsoft Entra ID.

__Downloads__: 4,996 | __Repository__: https://silverhack.github.io/monkey365/

## [StatusLine](https://www.powershellgallery.com/Packages/StatusLine/0.5.1) | 0.5.1

### Published: 12/04/2026 19:09:01 by trackd

Shared-block PowerShell prompts and DEC host-writable status lines with background updates.

__Downloads__: 0 | __Repository__: https://github.com/trackd/Statusline

## [VenafiPS](https://www.powershellgallery.com/Packages/VenafiPS/7.3.0) | 7.3.0

### Published: 12/04/2026 18:42:52 by Greg Brownstein

Automate your CyberArk Certificate Manager Self-Hosted/SaaS and Palo Alto Networks NGTS platforms!

__Downloads__: 82,465 | __Repository__: https://github.com/Venafi/venafips

## [UncommonSense.Brrr](https://www.powershellgallery.com/Packages/UncommonSense.Brrr/0.0.1) | 0.0.1

### Published: 12/04/2026 18:05:43 by Jan Hoek

PowerShell module for sending Brrr notifications

__Downloads__: 0 | __Repository__: https://github.com/jhoek/UncommonSense.Brrr

## [PSPublishModule](https://www.powershellgallery.com/Packages/PSPublishModule/3.0.200) | 3.0.200

### Published: 12/04/2026 17:49:12 by Przemyslaw Klys

Build, test, version, sign, and publish PowerShell modules with reusable PowerForge pipelines.

__Downloads__: 17,213 | __Repository__: https://github.com/EvotecIT/PSPublishModule

## [AsBuiltReport.Veeam.VBR](https://www.powershellgallery.com/Packages/AsBuiltReport.Veeam.VBR/1.0.9) | 1.0.9

### Published: 12/04/2026 16:42:32 by Jonathan Colon

A PowerShell module to generate an as built report on the configuration of Veeam VBR.

__Downloads__: 57,385 | __Repository__: https://github.com/AsBuiltReport/AsBuiltReport.Veeam.VBR

## [IntuneShell](https://www.powershellgallery.com/Packages/IntuneShell/0.3.1) | 0.3.1

### Published: 12/04/2026 16:38:39 by Carlo Rohrer

NOT AFILIATED WITH MICROSOFT IN ANY WAY. CmdLets for managing / Backing up Intune configuration Policies / App assignments etc.

__Downloads__: 0 | __Repository__: https://github.com/afkadmin0/IntuneShell

## [CodeCompass.Release](https://www.powershellgallery.com/Packages/CodeCompass.Release/0.17.0) | 0.17.0

### Published: 12/04/2026 16:11:31 by The Code Kitchen

Release automation for the CodeCompass family. A repository's version is its git tag: read it, check that the repository is ready, and make the release in one command. Generate, adopt, assess and update its CI and release workflows. A thin PowerShell wrapper over the CodeCompass.Core .NET library.

__Downloads__: 0 | __Repository__: https://github.com/The-Code-Kitchen/CodeCompass.Release

## [Avm.Authoring](https://www.powershellgallery.com/Packages/Avm.Authoring/1.5.3) | 1.5.3

### Published: 12/04/2026 15:23:30 by Azure Verified Modules

Cross-platform PowerShell CLI for Azure Verified Modules authors. Check and fix Terraform modules locally, then validate changes before opening a pull request. Includes formatting, linting, policy checks, and Terraform validation.

__Downloads__: 42 | __Repository__: https://github.com/Azure/azure-verified-modules-tools

## [DTX.Cloud.Management](https://www.powershellgallery.com/Packages/DTX.Cloud.Management/1.40.49) | 1.40.49

### Published: 12/04/2026 14:36:12 by Platform Operations Team

Dotmatics cloud automation tool.

__Downloads__: 41,118 | __Repository__: 

## [HostBadger](https://www.powershellgallery.com/Packages/HostBadger/3.6) | 3.6

### Published: 12/04/2026 13:58:01 by Gabriele Piccini

Windows host hardening auditor. Collect once on each host with a read-only snapshot (as SYSTEM through an EDR, an RMM, Intune, a startup script or PowerShell remoting), then analyze anywhere: 248 checks plus about 500 DISA STIG registry rules, mapped to MITRE ATT&CK, the CIS Windows benchmarks, the ASD Essential Eight and NIS2 / ACN. One HTML report for the whole fleet, a findings CSV, JSON Lines for a SIEM, and a generated reversible remediation script. Pure PowerShell, Windows PowerShell 5.1 and PowerShell 7, no agent, and no network unless you ask for a catalog download or the optional AI summary. A check whose data could not be collected is listed as not evaluated, never as clean.

__Downloads__: 0 | __Repository__: https://github.com/g4bri-3l3/HostBadger

## [IDWolf](https://www.powershellgallery.com/Packages/IDWolf/1.17) | 1.17

### Published: 12/04/2026 13:45:35 by Gabriele Piccini

IDWolf is a pure-PowerShell Active Directory and Microsoft Entra ID hygiene auditor.

Collect once, analyze anywhere. The collectors are strictly read-only and use only
native cmdlets (RSAT ActiveDirectory, Microsoft Graph SDK); they write one JSON
snapshot and never touch the directory. The analyzer needs no AD module, no Graph
and no network, so the snapshot can be reviewed on any machine, including Linux
PowerShell 7.

It writes an HTML report, a findings CSV and JSON Lines for a SIEM, maps every
finding to MITRE ATT&CK and to NIS2 / ISO 27001 / DORA / GDPR controls, scores the
domain, and renders attack-path and trust maps as server-side SVG with no external
libraries or CDN. A collection gap is listed as "not evaluated" rather than
reported clean. Ages are measured at snapshot time, so the same snapshot always
gives the same findings.

Optional extras: a hashless password-quality report (DSInternals), a BloodHound CE
export, unattended scheduled runs, and an AI summary (Gemini) that is sent only
after every identifier has been pseudonymized and re-scanned for leaks.

Runs on Windows PowerShell 5.1 and PowerShell 7.

__Downloads__: 0 | __Repository__: https://github.com/g4bri-3l3/IDWolf

## [Omnicit.PIM](https://www.powershellgallery.com/Packages/Omnicit.PIM/0.7.3) | 0.7.3

### Published: 12/04/2026 13:07:05 by Omnicit (originally by Justin Grote @justinwgrote)

Entra ID Privileged Identity Management (PIM) Self Activation Commands for Directory Roles, Azure Resources, and Entra ID Groups

__Downloads__: 86 | __Repository__: https://github.com/Omnicit/Omnicit.PIM

## [CAT](https://www.powershellgallery.com/Packages/CAT/3.3.1) | 3.3.1

### Published: 12/04/2026 13:04:28 by Data Tools s.r.o.

Author, run and manage AUTOMATED TESTS for your DATA with minimum effort.

__Downloads__: 17,069 | __Repository__: https://docs.justcat.it/

## [Enseal](https://www.powershellgallery.com/Packages/Enseal/0.2.0) | 0.2.0

### Published: 12/04/2026 11:56:58 by Biscuit & Chai LLC

Send secrets and files as one-time end-to-end-encrypted links: the Enseal PowerShell module. Everything is sealed in-process; the server only ever stores ciphertext, and the decryption key rides the URL fragment, which is never transmitted.

__Downloads__: 0 | __Repository__: https://enseal.app/

## [PwSh.Fw.BuildHelpers](https://www.powershellgallery.com/Packages/PwSh.Fw.BuildHelpers/2.0.2) | 2.0.2

### Published: 12/04/2026 11:12:23 by Charles-Antoine Degennes

PwSh.Fw.buildHelpers is a collection of functions to help build things to target platforms.

__Downloads__: 12,960 | __Repository__: https://gitlab.com/pwsh.fw/pwsh.fw.buildhelpers

## [PwSh.Fw.GenericPackageEngine](https://www.powershellgallery.com/Packages/PwSh.Fw.GenericPackageEngine/0.5.0) | 0.5.0

### Published: 12/04/2026 10:36:27 by Charles-Antoine Degennes

Declarative software package definitions engine

__Downloads__: 0 | __Repository__: 

## [PwSh.Fw.Core](https://www.powershellgallery.com/Packages/PwSh.Fw.Core/2.0.0) | 2.0.0

### Published: 12/04/2026 10:16:52 by Charles-Antoine Degennes

Root module of a simple Powershell Framework. It is specialized in writing system scripts, but it can of course do more.

__Downloads__: 97,129 | __Repository__: 

## [PwSh.Fw.Computer](https://www.powershellgallery.com/Packages/PwSh.Fw.Computer/1.1.0) | 1.1.0

### Published: 12/04/2026 10:08:53 by Charles-Antoine Degennes

This module is a part of PwSh.Fw framework. It handles fetching local computer hardware.

__Downloads__: 623 | __Repository__: 

## [PwSh.Fw.Iso](https://www.powershellgallery.com/Packages/PwSh.Fw.Iso/1.10.0) | 1.10.0

### Published: 12/04/2026 10:01:51 by Charles-Antoine Degennes

PwSh.Fw.Iso is cross-platform module to create ISO files

__Downloads__: 1,377 | __Repository__: https://gitlab.com/pwsh.fw/pwsh.fw.iso

## [PwSh.Fw.Log](https://www.powershellgallery.com/Packages/PwSh.Fw.Log/1.9.0) | 1.9.0

### Published: 12/04/2026 09:57:40 by Charles-Antoine Degennes

PwSh.Fw.Log handle logging capability of PwSh.Fw.

__Downloads__: 989 | __Repository__: 

## [PwSh.Fw.Web](https://www.powershellgallery.com/Packages/PwSh.Fw.Web/1.6.0) | 1.6.0

### Published: 12/04/2026 09:55:00 by Charles-Antoine Degennes

PwSh.Fw.Web can manipulate objects on from the web. It can download, test URI, and more, manipulate query strings and more...

__Downloads__: 47,116 | __Repository__: 

## [EvergreenUI](https://www.powershellgallery.com/Packages/EvergreenUI/2.2.1) | 2.2.1

### Published: 12/04/2026 09:46:54 by Aaron Parker (stealthpuppy)

EvergreenUI and the Evergreen Workbench is WPF graphical frontend for the Evergreen PowerShell module. Provides a Windows-only GUI for Find-EvergreenApp, Get-EvergreenApp, Save-EvergreenApp, and Evergreen library management cmdlets. The Evergreen Workbench also supports packaging apps for Microsoft Intune and Nerdio Manager Shell Apps, and installing apps locally using Evergreen.

__Downloads__: 205 | __Repository__: https://eucpilots.com/evergreen/workbench

## [KeepAChangelog](https://www.powershellgallery.com/Packages/KeepAChangelog/1.0.0) | 1.0.0

### Published: 12/04/2026 09:29:00 by Stiwi Gabriel Courage

PowerShell helpers for creating, validating, and releasing Keep a Changelog files.

__Downloads__: 10,709 | __Repository__: https://keepachangelog.ps/

## [PwSh.Fw.NodeJs](https://www.powershellgallery.com/Packages/PwSh.Fw.NodeJs/0.4.2) | 0.4.2

### Published: 12/04/2026 09:16:05 by Charles-Antoine Degennes

A cross-platform PowerShell module for managing multiple Node.js installations. Install, switch between, and manage Node.js versions with ease across Windows, Linux, and macOS.

__Downloads__: 80 | __Repository__: 

## [PSSailpoint.NERMV2025](https://www.powershellgallery.com/Packages/PSSailpoint.NERMV2025/2.1.95) | 2.1.95

### Published: 12/04/2026 08:24:06 by OpenAPI Generator Team

PSSailpoint.NERMV2025 - the PowerShell module for NERM API v2025

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.NERM](https://www.powershellgallery.com/Packages/PSSailpoint.NERM/2.1.95) | 2.1.95

### Published: 12/04/2026 08:23:59 by OpenAPI Generator Team

PSSailpoint.NERM - the PowerShell module for NERM API

__Downloads__: 10 | __Repository__: 

## [PSSailpoint.UiPlugins](https://www.powershellgallery.com/Packages/PSSailpoint.UiPlugins/2.1.95) | 2.1.95

### Published: 12/04/2026 08:23:39 by OpenAPI Generator Team

PSSailpoint.UiPlugins - the PowerShell module for SailPoint Identity Security API - UI Plugins

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Triggers](https://www.powershellgallery.com/Packages/PSSailpoint.Triggers/2.1.95) | 2.1.95

### Published: 12/04/2026 08:23:18 by OpenAPI Generator Team

PSSailpoint.Triggers - the PowerShell module for SailPoint Identity Security API - Triggers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Transforms](https://www.powershellgallery.com/Packages/PSSailpoint.Transforms/2.1.95) | 2.1.95

### Published: 12/04/2026 08:23:14 by OpenAPI Generator Team

PSSailpoint.Transforms - the PowerShell module for SailPoint Identity Security API - Transforms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.TaskManagement](https://www.powershellgallery.com/Packages/PSSailpoint.TaskManagement/2.1.95) | 2.1.95

### Published: 12/04/2026 08:23:03 by OpenAPI Generator Team

PSSailpoint.TaskManagement - the PowerShell module for SailPoint Identity Security API - Task Management

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Tags](https://www.powershellgallery.com/Packages/PSSailpoint.Tags/2.1.95) | 2.1.95

### Published: 12/04/2026 08:22:59 by OpenAPI Generator Team

PSSailpoint.Tags - the PowerShell module for SailPoint Identity Security API - Tags

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.TaggedObjects](https://www.powershellgallery.com/Packages/PSSailpoint.TaggedObjects/2.1.95) | 2.1.95

### Published: 12/04/2026 08:22:56 by OpenAPI Generator Team

PSSailpoint.TaggedObjects - the PowerShell module for SailPoint Identity Security API - Tagged Objects

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SuggestedEntitlementDescription](https://www.powershellgallery.com/Packages/PSSailpoint.SuggestedEntitlementDescription/2.1.95) | 2.1.95

### Published: 12/04/2026 08:22:53 by OpenAPI Generator Team

PSSailpoint.SuggestedEntitlementDescription - the PowerShell module for SailPoint Identity Security API - Suggested Entitlement Description

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SpConfig](https://www.powershellgallery.com/Packages/PSSailpoint.SpConfig/2.1.95) | 2.1.95

### Published: 12/04/2026 08:22:49 by OpenAPI Generator Team

PSSailpoint.SpConfig - the PowerShell module for SailPoint Identity Security API - SP-Config

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SourceUsages](https://www.powershellgallery.com/Packages/PSSailpoint.SourceUsages/2.1.95) | 2.1.95

### Published: 12/04/2026 08:22:32 by OpenAPI Generator Team

PSSailpoint.SourceUsages - the PowerShell module for SailPoint Identity Security API - Source Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.SodPolicies](https://www.powershellgallery.com/Packages/PSSailpoint.SodPolicies/2.1.95) | 2.1.95

### Published: 12/04/2026 08:22:24 by OpenAPI Generator Team

PSSailpoint.SodPolicies - the PowerShell module for SailPoint Identity Security API - SOD Policies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SodControls](https://www.powershellgallery.com/Packages/PSSailpoint.SodControls/2.1.95) | 2.1.95

### Published: 12/04/2026 08:22:20 by OpenAPI Generator Team

PSSailpoint.SodControls - the PowerShell module for SailPoint Identity Security API - SOD Controls

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.ServiceDeskIntegration](https://www.powershellgallery.com/Packages/PSSailpoint.ServiceDeskIntegration/2.1.95) | 2.1.95

### Published: 12/04/2026 08:22:10 by OpenAPI Generator Team

PSSailpoint.ServiceDeskIntegration - the PowerShell module for SailPoint Identity Security API - Service Desk Integration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.SearchAttributeConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.SearchAttributeConfiguration/2.1.95) | 2.1.95

### Published: 12/04/2026 08:21:55 by OpenAPI Generator Team

PSSailpoint.SearchAttributeConfiguration - the PowerShell module for SailPoint Identity Security API - Search Attribute Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.RoleInsights](https://www.powershellgallery.com/Packages/PSSailpoint.RoleInsights/2.1.95) | 2.1.95

### Published: 12/04/2026 08:21:13 by OpenAPI Generator Team

PSSailpoint.RoleInsights - the PowerShell module for SailPoint Identity Security API - Role Insights

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReportsDataExtraction](https://www.powershellgallery.com/Packages/PSSailpoint.ReportsDataExtraction/2.1.95) | 2.1.95

### Published: 12/04/2026 08:21:02 by OpenAPI Generator Team

PSSailpoint.ReportsDataExtraction - the PowerShell module for SailPoint Identity Security API - Reports Data Extraction

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ReminderEscalations](https://www.powershellgallery.com/Packages/PSSailpoint.ReminderEscalations/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:59 by OpenAPI Generator Team

PSSailpoint.ReminderEscalations - the PowerShell module for SailPoint Identity Security API - Reminder Escalations

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PublicMachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.PublicMachineIdentities/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:56 by OpenAPI Generator Team

PSSailpoint.PublicMachineIdentities - the PowerShell module for SailPoint Identity Security API - Public Machine Identities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.PrivilegeCriteria](https://www.powershellgallery.com/Packages/PSSailpoint.PrivilegeCriteria/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:37 by OpenAPI Generator Team

PSSailpoint.PrivilegeCriteria - the PowerShell module for SailPoint Identity Security API - Privilege Criteria

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PersonalAccessTokens](https://www.powershellgallery.com/Packages/PSSailpoint.PersonalAccessTokens/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:34 by OpenAPI Generator Team

PSSailpoint.PersonalAccessTokens - the PowerShell module for SailPoint Identity Security API - Personal Access Tokens

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordSyncGroups](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordSyncGroups/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:30 by OpenAPI Generator Team

PSSailpoint.PasswordSyncGroups - the PowerShell module for SailPoint Identity Security API - Password Sync Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordManagement](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordManagement/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:23 by OpenAPI Generator Team

PSSailpoint.PasswordManagement - the PowerShell module for SailPoint Identity Security API - Password Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.PasswordConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.PasswordConfiguration/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:16 by OpenAPI Generator Team

PSSailpoint.PasswordConfiguration - the PowerShell module for SailPoint Identity Security API - Password Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ParameterStorage](https://www.powershellgallery.com/Packages/PSSailpoint.ParameterStorage/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:12 by OpenAPI Generator Team

PSSailpoint.ParameterStorage - the PowerShell module for SailPoint Identity Security API - Parameter Storage

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.OrgConfig](https://www.powershellgallery.com/Packages/PSSailpoint.OrgConfig/2.1.95) | 2.1.95

### Published: 12/04/2026 08:20:07 by OpenAPI Generator Team

PSSailpoint.OrgConfig - the PowerShell module for SailPoint Identity Security API - Org Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Notifications](https://www.powershellgallery.com/Packages/PSSailpoint.Notifications/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:58 by OpenAPI Generator Team

PSSailpoint.Notifications - the PowerShell module for SailPoint Identity Security API - Notifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.NonEmployeeLifecycleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.NonEmployeeLifecycleManagement/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:54 by OpenAPI Generator Team

PSSailpoint.NonEmployeeLifecycleManagement - the PowerShell module for SailPoint Identity Security API - Non-Employee Lifecycle Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MultiHostIntegration](https://www.powershellgallery.com/Packages/PSSailpoint.MultiHostIntegration/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:49 by OpenAPI Generator Team

PSSailpoint.MultiHostIntegration - the PowerShell module for SailPoint Identity Security API - Multi-Host Integration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MfaConfiguration](https://www.powershellgallery.com/Packages/PSSailpoint.MfaConfiguration/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:45 by OpenAPI Generator Team

PSSailpoint.MfaConfiguration - the PowerShell module for SailPoint Identity Security API - MFA Configuration

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClusters](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClusters/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:41 by OpenAPI Generator Team

PSSailpoint.ManagedClusters - the PowerShell module for SailPoint Identity Security API - Managed Clusters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ManagedClients](https://www.powershellgallery.com/Packages/PSSailpoint.ManagedClients/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:34 by OpenAPI Generator Team

PSSailpoint.ManagedClients - the PowerShell module for SailPoint Identity Security API - Managed Clients

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineMappingMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineMappingMetadata/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:31 by OpenAPI Generator Team

PSSailpoint.MachineMappingMetadata - the PowerShell module for SailPoint Identity Security API - Machine Mapping Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentityMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentityMetadata/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:24 by OpenAPI Generator Team

PSSailpoint.MachineIdentityMetadata - the PowerShell module for SailPoint Identity Security API - Machine Identity Metadata

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentitiesLifecycleActions](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentitiesLifecycleActions/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:21 by OpenAPI Generator Team

PSSailpoint.MachineIdentitiesLifecycleActions - the PowerShell module for SailPoint Identity Security API - Machine Identity Lifecycle Actions

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineIdentities](https://www.powershellgallery.com/Packages/PSSailpoint.MachineIdentities/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:18 by OpenAPI Generator Team

PSSailpoint.MachineIdentities - the PowerShell module for SailPoint Identity Security API - Machine Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineClassificationConfig](https://www.powershellgallery.com/Packages/PSSailpoint.MachineClassificationConfig/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:14 by OpenAPI Generator Team

PSSailpoint.MachineClassificationConfig - the PowerShell module for SailPoint Identity Security API - Machine Classification Config

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccounts](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccounts/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:10 by OpenAPI Generator Team

PSSailpoint.MachineAccounts - the PowerShell module for SailPoint Identity Security API - Machine Accounts

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountRecommendation](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountRecommendation/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:04 by OpenAPI Generator Team

PSSailpoint.MachineAccountRecommendation - the PowerShell module for SailPoint Identity Security API - Machine Account Recommendation

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.MachineAccountMappings](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountMappings/2.1.95) | 2.1.95

### Published: 12/04/2026 08:19:01 by OpenAPI Generator Team

PSSailpoint.MachineAccountMappings - the PowerShell module for SailPoint Identity Security API - Machine Account Mappings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountCreationRequest](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountCreationRequest/2.1.95) | 2.1.95

### Published: 12/04/2026 08:18:56 by OpenAPI Generator Team

PSSailpoint.MachineAccountCreationRequest - the PowerShell module for SailPoint Identity Security API - Machine Account Creation Request

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.MachineAccountClassify](https://www.powershellgallery.com/Packages/PSSailpoint.MachineAccountClassify/2.1.95) | 2.1.95

### Published: 12/04/2026 08:18:52 by OpenAPI Generator Team

PSSailpoint.MachineAccountClassify - the PowerShell module for SailPoint Identity Security API - Machine Account Classify

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.LifecycleStates](https://www.powershellgallery.com/Packages/PSSailpoint.LifecycleStates/2.1.95) | 2.1.95

### Published: 12/04/2026 08:18:48 by OpenAPI Generator Team

PSSailpoint.LifecycleStates - the PowerShell module for SailPoint Identity Security API - Lifecycle States

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Launchers](https://www.powershellgallery.com/Packages/PSSailpoint.Launchers/2.1.95) | 2.1.95

### Published: 12/04/2026 08:18:36 by OpenAPI Generator Team

PSSailpoint.Launchers - the PowerShell module for SailPoint Identity Security API - Launchers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivations](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivations/2.1.95) | 2.1.95

### Published: 12/04/2026 08:18:18 by OpenAPI Generator Team

PSSailpoint.JitActivations - the PowerShell module for SailPoint Identity Security API - JIT Activations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.JitActivationConvert](https://www.powershellgallery.com/Packages/PSSailpoint.JitActivationConvert/2.1.95) | 2.1.95

### Published: 12/04/2026 08:18:13 by OpenAPI Generator Team

PSSailpoint.JitActivationConvert - the PowerShell module for SailPoint Identity Security API - JIT Activation Convert

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.JitAccess](https://www.powershellgallery.com/Packages/PSSailpoint.JitAccess/2.1.95) | 2.1.95

### Published: 12/04/2026 08:17:47 by OpenAPI Generator Team

PSSailpoint.JitAccess - the PowerShell module for SailPoint Identity Security API - JIT Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Intelligence](https://www.powershellgallery.com/Packages/PSSailpoint.Intelligence/2.1.95) | 2.1.95

### Published: 12/04/2026 08:17:42 by OpenAPI Generator Team

PSSailpoint.Intelligence - the PowerShell module for SailPoint Identity Security API - Intelligence

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.IdentityProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityProfiles/2.1.95) | 2.1.95

### Published: 12/04/2026 08:17:37 by OpenAPI Generator Team

PSSailpoint.IdentityProfiles - the PowerShell module for SailPoint Identity Security API - Identity Profiles

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IdentityHistory](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityHistory/2.1.95) | 2.1.95

### Published: 12/04/2026 08:17:16 by OpenAPI Generator Team

PSSailpoint.IdentityHistory - the PowerShell module for SailPoint Identity Security API - Identity History

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IdentityAttributes](https://www.powershellgallery.com/Packages/PSSailpoint.IdentityAttributes/2.1.95) | 2.1.95

### Published: 12/04/2026 08:17:08 by OpenAPI Generator Team

PSSailpoint.IdentityAttributes - the PowerShell module for SailPoint Identity Security API - Identity Attributes

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Identities](https://www.powershellgallery.com/Packages/PSSailpoint.Identities/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:49 by OpenAPI Generator Team

PSSailpoint.Identities - the PowerShell module for SailPoint Identity Security API - Identities

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Icons](https://www.powershellgallery.com/Packages/PSSailpoint.Icons/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:39 by OpenAPI Generator Team

PSSailpoint.Icons - the PowerShell module for SailPoint Identity Security API - Icons

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRoleMining](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRoleMining/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:34 by OpenAPI Generator Team

PSSailpoint.IaiRoleMining - the PowerShell module for SailPoint Identity Security API - IAI Role Mining

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiRecommendations/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:31 by OpenAPI Generator Team

PSSailpoint.IaiRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiPeerGroupStrategies](https://www.powershellgallery.com/Packages/PSSailpoint.IaiPeerGroupStrategies/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:28 by OpenAPI Generator Team

PSSailpoint.IaiPeerGroupStrategies - the PowerShell module for SailPoint Identity Security API - IAI Peer Group Strategies

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiOutliers](https://www.powershellgallery.com/Packages/PSSailpoint.IaiOutliers/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:18 by OpenAPI Generator Team

PSSailpoint.IaiOutliers - the PowerShell module for SailPoint Identity Security API - IAI Outliers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiCommonAccess](https://www.powershellgallery.com/Packages/PSSailpoint.IaiCommonAccess/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:13 by OpenAPI Generator Team

PSSailpoint.IaiCommonAccess - the PowerShell module for SailPoint Identity Security API - IAI Common Access

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.IaiAccessRequestRecommendations](https://www.powershellgallery.com/Packages/PSSailpoint.IaiAccessRequestRecommendations/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:06 by OpenAPI Generator Team

PSSailpoint.IaiAccessRequestRecommendations - the PowerShell module for SailPoint Identity Security API - IAI Access Request Recommendations

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.HumanAccountSubtypes](https://www.powershellgallery.com/Packages/PSSailpoint.HumanAccountSubtypes/2.1.95) | 2.1.95

### Published: 12/04/2026 08:16:01 by OpenAPI Generator Team

PSSailpoint.HumanAccountSubtypes - the PowerShell module for SailPoint Identity Security API - Human Account Subtypes

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GovernanceGroups](https://www.powershellgallery.com/Packages/PSSailpoint.GovernanceGroups/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:58 by OpenAPI Generator Team

PSSailpoint.GovernanceGroups - the PowerShell module for SailPoint Identity Security API - Governance Groups

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.GovCertification](https://www.powershellgallery.com/Packages/PSSailpoint.GovCertification/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:52 by OpenAPI Generator Team

PSSailpoint.GovCertification - the PowerShell module for SailPoint Identity Security API - Next Generation Certification Campaigns

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.GlobalTenantSecuritySettings](https://www.powershellgallery.com/Packages/PSSailpoint.GlobalTenantSecuritySettings/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:47 by OpenAPI Generator Team

PSSailpoint.GlobalTenantSecuritySettings - the PowerShell module for SailPoint Identity Security API - Global Tenant Security Settings

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.GenericRequestApprovalConfig](https://www.powershellgallery.com/Packages/PSSailpoint.GenericRequestApprovalConfig/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:44 by OpenAPI Generator Team

PSSailpoint.GenericRequestApprovalConfig - the PowerShell module for SailPoint Identity Security API - Generic Request Approval Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Generic](https://www.powershellgallery.com/Packages/PSSailpoint.Generic/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:41 by OpenAPI Generator Team

PSSailpoint.Generic - the PowerShell module for SailPoint Identity Security API - Generic

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Entitlements](https://www.powershellgallery.com/Packages/PSSailpoint.Entitlements/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:36 by OpenAPI Generator Team

PSSailpoint.Entitlements - the PowerShell module for SailPoint Identity Security API - Entitlements

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Devices](https://www.powershellgallery.com/Packages/PSSailpoint.Devices/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:25 by OpenAPI Generator Team

PSSailpoint.Devices - the PowerShell module for SailPoint Identity Security API - Devices

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.DeclassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.DeclassifySource/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:22 by OpenAPI Generator Team

PSSailpoint.DeclassifySource - the PowerShell module for SailPoint Identity Security API - Declassify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataSegmentation](https://www.powershellgallery.com/Packages/PSSailpoint.DataSegmentation/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:18 by OpenAPI Generator Team

PSSailpoint.DataSegmentation - the PowerShell module for SailPoint Identity Security API - Data Segmentation

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.DataAccessSecurity](https://www.powershellgallery.com/Packages/PSSailpoint.DataAccessSecurity/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:15 by OpenAPI Generator Team

PSSailpoint.DataAccessSecurity - the PowerShell module for SailPoint Identity Security API - Data Access Security

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomUserLevels](https://www.powershellgallery.com/Packages/PSSailpoint.CustomUserLevels/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:12 by OpenAPI Generator Team

PSSailpoint.CustomUserLevels - the PowerShell module for SailPoint Identity Security API - Custom User Levels

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomPasswordInstructions](https://www.powershellgallery.com/Packages/PSSailpoint.CustomPasswordInstructions/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:07 by OpenAPI Generator Team

PSSailpoint.CustomPasswordInstructions - the PowerShell module for SailPoint Identity Security API - Custom Password Instructions

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CustomForms](https://www.powershellgallery.com/Packages/PSSailpoint.CustomForms/2.1.95) | 2.1.95

### Published: 12/04/2026 08:15:03 by OpenAPI Generator Team

PSSailpoint.CustomForms - the PowerShell module for SailPoint Identity Security API - Custom Forms

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Credentials](https://www.powershellgallery.com/Packages/PSSailpoint.Credentials/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:59 by OpenAPI Generator Team

PSSailpoint.Credentials - the PowerShell module for SailPoint Identity Security API - Credentials

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Connectors](https://www.powershellgallery.com/Packages/PSSailpoint.Connectors/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:55 by OpenAPI Generator Team

PSSailpoint.Connectors - the PowerShell module for SailPoint Identity Security API - Connectors

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorRuleManagement](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorRuleManagement/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:51 by OpenAPI Generator Team

PSSailpoint.ConnectorRuleManagement - the PowerShell module for SailPoint Identity Security API - Connector Rule Management

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConnectorCustomizers](https://www.powershellgallery.com/Packages/PSSailpoint.ConnectorCustomizers/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:47 by OpenAPI Generator Team

PSSailpoint.ConnectorCustomizers - the PowerShell module for SailPoint Identity Security API - Connector Customizers

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ConfigurationHub](https://www.powershellgallery.com/Packages/PSSailpoint.ConfigurationHub/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:44 by OpenAPI Generator Team

PSSailpoint.ConfigurationHub - the PowerShell module for SailPoint Identity Security API - Configuration Hub

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.ClassifySource](https://www.powershellgallery.com/Packages/PSSailpoint.ClassifySource/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:40 by OpenAPI Generator Team

PSSailpoint.ClassifySource - the PowerShell module for SailPoint Identity Security API - Classify Source

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Certifications](https://www.powershellgallery.com/Packages/PSSailpoint.Certifications/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:36 by OpenAPI Generator Team

PSSailpoint.Certifications - the PowerShell module for SailPoint Identity Security API - Certifications

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationSummaries](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationSummaries/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:32 by OpenAPI Generator Team

PSSailpoint.CertificationSummaries - the PowerShell module for SailPoint Identity Security API - Certification Summaries

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationCampaigns](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationCampaigns/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:28 by OpenAPI Generator Team

PSSailpoint.CertificationCampaigns - the PowerShell module for SailPoint Identity Security API - Certification Campaigns

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.CertificationCampaignFilters](https://www.powershellgallery.com/Packages/PSSailpoint.CertificationCampaignFilters/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:25 by OpenAPI Generator Team

PSSailpoint.CertificationCampaignFilters - the PowerShell module for SailPoint Identity Security API - Certification Campaign Filters

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Capabilities](https://www.powershellgallery.com/Packages/PSSailpoint.Capabilities/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:22 by OpenAPI Generator Team

PSSailpoint.Capabilities - the PowerShell module for SailPoint Identity Security API - Capabilities

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.BusinessApplications](https://www.powershellgallery.com/Packages/PSSailpoint.BusinessApplications/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:18 by OpenAPI Generator Team

PSSailpoint.BusinessApplications - the PowerShell module for SailPoint Identity Security API - Business Applications

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.Branding](https://www.powershellgallery.com/Packages/PSSailpoint.Branding/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:15 by OpenAPI Generator Team

PSSailpoint.Branding - the PowerShell module for SailPoint Identity Security API - Branding

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthUsers](https://www.powershellgallery.com/Packages/PSSailpoint.AuthUsers/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:10 by OpenAPI Generator Team

PSSailpoint.AuthUsers - the PowerShell module for SailPoint Identity Security API - Auth Users

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.AuthProfile](https://www.powershellgallery.com/Packages/PSSailpoint.AuthProfile/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:07 by OpenAPI Generator Team

PSSailpoint.AuthProfile - the PowerShell module for SailPoint Identity Security API - Auth Profile

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Apps](https://www.powershellgallery.com/Packages/PSSailpoint.Apps/2.1.95) | 2.1.95

### Published: 12/04/2026 08:14:02 by OpenAPI Generator Team

PSSailpoint.Apps - the PowerShell module for SailPoint Identity Security API - Apps

__Downloads__: 9 | __Repository__: 

## [PSSailpoint.Approvals](https://www.powershellgallery.com/Packages/PSSailpoint.Approvals/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:59 by OpenAPI Generator Team

PSSailpoint.Approvals - the PowerShell module for SailPoint Identity Security API - Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApplicationDiscovery](https://www.powershellgallery.com/Packages/PSSailpoint.ApplicationDiscovery/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:54 by OpenAPI Generator Team

PSSailpoint.ApplicationDiscovery - the PowerShell module for SailPoint Identity Security API - Application Discovery

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.ApiUsage](https://www.powershellgallery.com/Packages/PSSailpoint.ApiUsage/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:50 by OpenAPI Generator Team

PSSailpoint.ApiUsage - the PowerShell module for SailPoint Identity Security API - Api Usage

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.Accounts](https://www.powershellgallery.com/Packages/PSSailpoint.Accounts/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:46 by OpenAPI Generator Team

PSSailpoint.Accounts - the PowerShell module for SailPoint Identity Security API - Accounts

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountUsages](https://www.powershellgallery.com/Packages/PSSailpoint.AccountUsages/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:43 by OpenAPI Generator Team

PSSailpoint.AccountUsages - the PowerShell module for SailPoint Identity Security API - Account Usages

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountRequestConfig](https://www.powershellgallery.com/Packages/PSSailpoint.AccountRequestConfig/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:39 by OpenAPI Generator Team

PSSailpoint.AccountRequestConfig - the PowerShell module for SailPoint Identity Security API - Account Request Config

__Downloads__: 0 | __Repository__: 

## [PSSailpoint.AccountDeletionRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccountDeletionRequests/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:35 by OpenAPI Generator Team

PSSailpoint.AccountDeletionRequests - the PowerShell module for SailPoint Identity Security API - Account Deletion Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountAggregations](https://www.powershellgallery.com/Packages/PSSailpoint.AccountAggregations/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:31 by OpenAPI Generator Team

PSSailpoint.AccountAggregations - the PowerShell module for SailPoint Identity Security API - Account Aggregations

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccountActivities](https://www.powershellgallery.com/Packages/PSSailpoint.AccountActivities/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:27 by OpenAPI Generator Team

PSSailpoint.AccountActivities - the PowerShell module for SailPoint Identity Security API - Account Activities

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequests](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequests/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:24 by OpenAPI Generator Team

PSSailpoint.AccessRequests - the PowerShell module for SailPoint Identity Security API - Access Requests

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestIdentityMetrics](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestIdentityMetrics/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:19 by OpenAPI Generator Team

PSSailpoint.AccessRequestIdentityMetrics - the PowerShell module for SailPoint Identity Security API - Access Request Identity Metrics

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessRequestApprovals](https://www.powershellgallery.com/Packages/PSSailpoint.AccessRequestApprovals/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:16 by OpenAPI Generator Team

PSSailpoint.AccessRequestApprovals - the PowerShell module for SailPoint Identity Security API - Access Request Approvals

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessProfiles](https://www.powershellgallery.com/Packages/PSSailpoint.AccessProfiles/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:11 by OpenAPI Generator Team

PSSailpoint.AccessProfiles - the PowerShell module for SailPoint Identity Security API - Access Profiles

__Downloads__: 8 | __Repository__: 

## [PSSailpoint.AccessModelMetadata](https://www.powershellgallery.com/Packages/PSSailpoint.AccessModelMetadata/2.1.95) | 2.1.95

### Published: 12/04/2026 08:13:07 by OpenAPI Generator Team

PSSailpoint.AccessModelMetadata - the PowerShell module for SailPoint Identity Security API - Access Model Metadata

__Downloads__: 8 | __Repository__: 

## [DbaClientX](https://www.powershellgallery.com/Packages/DbaClientX/1.0.24) | 1.0.24

### Published: 12/04/2026 07:43:50 by Przemyslaw Klys

Query, stream and move data in SQL Server, PostgreSQL, MySQL, Oracle and SQLite from Windows PowerShell 5.1 and PowerShell 7: streaming results, fast bulk copy, SSMS-style GO scripts across many servers, metadata and plan-first table copies.

__Downloads__: 988 | __Repository__: https://github.com/EvotecIT/DbaClientX

## [Posh-ACME.net46](https://www.powershellgallery.com/Packages/Posh-ACME.net46/4.36.0) | 4.36.0

### Published: 12/04/2026 06:58:49 by Ryan Bolger

ACME protocol client for obtaining certificates using Let''s Encrypt (or other ACME compliant CA)
This is a custom build intended allow compatibility with .NET 4.6.1. It should not be used with PowerShell Core and you should only attempt to use RSA based key options.

__Downloads__: 7,708 | __Repository__: https://github.com/rmbolger/Posh-ACME

## [Posh-ACME](https://www.powershellgallery.com/Packages/Posh-ACME/4.36.0) | 4.36.0

### Published: 12/04/2026 06:34:51 by Ryan Bolger

ACME protocol client for obtaining certificates using Let's Encrypt (or other ACME compliant CA)

__Downloads__: 3,436,205 | __Repository__: https://github.com/rmbolger/Posh-ACME

## [EntraOps](https://www.powershellgallery.com/Packages/EntraOps/1.2.1) | 1.2.1

### Published: 12/04/2026 06:16:10 by Thomas Naunheim

EntraOps classifies and reports privileged access in Microsoft Entra ID, Azure RBAC, Identity Governance, Intune, Defender and Microsoft Graph app roles against the Enterprise Access Model (EAM). It exports privileged assets as JSON, Microsoft Sentinel watchlists and BloodHound data, provides Tenant Governance snapshots and offline reports, and provisions service-scoped landing zones (Service EM). Requires PowerShell 7.4+.

__Downloads__: 0 | __Repository__: https://github.com/cloud-architekt/EntraOps

## [RubrikSecurityCloud](https://www.powershellgallery.com/Packages/RubrikSecurityCloud/1.23.20261130) | 1.23.20261130

### Published: 12/04/2026 05:03:11 by Rubrik

PowerShell Module for Rubrik Security Cloud. GraphQL schema version: v20261130-22 .

__Downloads__: 123,510 | __Repository__: https://github.com/rubrikinc/rubrik-powershell-sdk

## [AsBuiltReport.Microsoft.Azure](https://www.powershellgallery.com/Packages/AsBuiltReport.Microsoft.Azure/0.4.0) | 0.4.0

### Published: 12/04/2026 04:16:48 by Tim Carman

A PowerShell module to generate an as built report on the configuration of Microsoft Azure.

__Downloads__: 16,358 | __Repository__: https://github.com/AsBuiltReport/AsBuiltReport.Microsoft.Azure

## [praxo-core-ps](https://www.powershellgallery.com/Packages/praxo-core-ps/0.11.3) | 0.11.3

### Published: 12/04/2026 02:49:27 by AxisVela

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

## [RadioArchive](https://www.powershellgallery.com/Packages/RadioArchive/0.11.0) | 0.11.0

### Published: 12/04/2026 02:24:34 by RadioArchive contributors

Manage a RadioArchive radio from PowerShell as one of its admins: sign in through its Authentik, and manage systems, talkgroups, units, groups and tags, call artwork and regions, attachments, recorders, retention and accounts, import and export the setup, see rejected calls, and save recordings, hidden talkgroups included.

__Downloads__: 0 | __Repository__: https://github.com/RIKIKU/RadioArchive

## [PowerShellUniversal.Component.CalendarKit](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.CalendarKit/1.0.0) | 1.0.0

### Published: 12/04/2026 01:13:15 by Stephen Valdinger

Calendar component for PowerShell Universal. Provides a full-featured calendar with day, week, month, and list views, event management, and server-driven refresh.

__Downloads__: 0 | __Repository__: https://github.com/steviecoaster/PowerShellUniversal.Component.CalendarKit

## [ParallelKit](https://www.powershellgallery.com/Packages/ParallelKit/4.3.0) | 4.3.0

### Published: 12/04/2026 00:13:29 by HalRiveria

Parallel runspace jobs, bounded external-process dispatch, and graceful Ctrl+C/window-close handling for Windows PowerShell 5.1 and PowerShell 7, with a Job Object so child processes die with the script. Windows only.

__Downloads__: 0 | __Repository__: https://github.com/HalRiveria/PowerShell-ParallelKit

## [Gerber.AzureDevOps](https://www.powershellgallery.com/Packages/Gerber.AzureDevOps/0.5.0) | 0.5.0

### Published: 12/03/2026 23:13:39 by AzureDevOps

Azure DevOps tools for Gerber, including repositories, branches, pipelines, and work items.

__Downloads__: 0 | __Repository__: 

## [IntuneHydrationKit](https://www.powershellgallery.com/Packages/IntuneHydrationKit/1.4.3) | 1.4.3

### Published: 12/03/2026 22:35:00 by Jorgeasaurus

Hydrates Microsoft Intune tenants with best-practice baseline configurations including policies, compliance packs, enrollment profiles, dynamic groups, security baselines, and conditional access starter packs.

__Downloads__: 894 | __Repository__: https://intunehydrationkit.com/

## [Network-Tools](https://www.powershellgallery.com/Packages/Network-Tools/1.2.0) | 1.2.0

### Published: 12/03/2026 21:41:56 by Network Engineering Tools Ryan Gubele

Network Tools 1.2 is a PowerShell 7.2+ toolkit for network engineers on Windows and Linux.

Measure network bandwidth with Invoke-BandwidthTest (Invoke-BWTest), including bidirectional TCP or UDP throughput, packet loss, round-trip time, jitter, and optional SVG and CSV recordings. It supports Network Tools peers and compatible iperf3, iperf2, and MikroTik btest endpoints. Thank you to Ryan Gubele (https://github.com/ryangubele) for writing the network bandwidth test.

Use Invoke-BandwidthMonitor (Invoke-BwMon) for live SNMP interface monitoring with bandwidth meters, error and discard counters, alerts, and grid, errors, and list views. Get-SnmpInterface provides interface inventory, sampled traffic rates, and error deltas for scripts. Both support SNMP v1, v2c, and v3.

Discover hosts with Invoke-NetworkScan, a parallel ping sweep that streams results and can resolve DNS names and MAC vendors. Test TCP connectivity with Test-TcpPort, identify MAC vendors with Resolve-MacVendor, convert CIDR prefixes with Convert-FromCidr, and send UDP broadcast traffic with Send-Stimulus.

Use Start-NetworkToolsWebUI for a browser-based interface to the network tools.

__Downloads__: 0 | __Repository__: 

## [Thycotic.SecretServer](https://www.powershellgallery.com/Packages/Thycotic.SecretServer/0.63.1) | 0.63.1

### Published: 12/03/2026 21:36:46 by Delinea Professional Services

Interact with the Secret Server REST API

__Downloads__: 388,841 | __Repository__: https://github.com/thycotic-ps/thycotic.secretserver

## [Devolutions.PowerShell](https://www.powershellgallery.com/Packages/Devolutions.PowerShell/2026.3.5) | 2026.3.5

### Published: 12/03/2026 20:07:01 by Devolutions

The Devolutions.PowerShell module is a set of cmdlets that allow administrators to manage Remote Desktop Manager, Devolutions Server and Devolutions Cloud using PowerShell. This module provides a simple and consistent interface for interacting with these products, making it easy to automate various tasks, such as creating and managing connections, sessions, and credentials, configuring security settings, and generating reports. The module can be easily integrated with other PowerShell modules, allowing administrators to automate tasks across multiple products and platforms, streamline their workflows and increase efficiency.

__Downloads__: 557,362 | __Repository__: https://devolutions.net/

## [ndt](https://www.powershellgallery.com/Packages/ndt/1.0.79) | 1.0.79

### Published: 12/03/2026 16:14:50 by NDT

NDT Deployment Toolkit - installs and configures an NDT deployment share.

__Downloads__: 43 | __Repository__: https://github.com/AB-Lindex/NDT-NextGenerationDeploymentToolkit

## [Basewiser](https://www.powershellgallery.com/Packages/Basewiser/2026.12.3.1554) | 2026.12.3.1554

### Published: 12/03/2026 15:57:56 by Basewiser

Installs the Basewiser portal in your own Azure subscription. The portal reads the Microsoft tenants you manage, with read-only access, and shows their security and licensing in one place. Run Install-Basewiser with the install code from your welcome email. Uninstall-Basewiser removes the portal again.

__Downloads__: 0 | __Repository__: https://basewiser.com/

## [elm-toolbox](https://www.powershellgallery.com/Packages/elm-toolbox/1.0.41) | 1.0.41

### Published: 12/03/2026 15:38:41 by Elliott Marter

Elliotts Toolbox

__Downloads__: 276 | __Repository__: 

## [TecticPS](https://www.powershellgallery.com/Packages/TecticPS/2.0.36) | 2.0.36

### Published: 12/03/2026 15:35:35 by Tectic

This is a collection of scripts used for day to day management of IT resources.

__Downloads__: 0 | __Repository__: https://github.com/JasonCook599/TecticPS

## [InforcerCommunity](https://www.powershellgallery.com/Packages/InforcerCommunity/1.3.0) | 1.3.0

### Published: 12/03/2026 14:55:43 by Roy Klooster

Community PowerShell module for the Inforcer API. Created by Roy Klooster. Not owned or officially maintained by Inforcer.

__Downloads__: 179 | __Repository__: https://github.com/royklo/InforcerCommunity

## [Artesian.PsModule](https://www.powershellgallery.com/Packages/Artesian.PsModule/0.1.0) | 0.1.0

### Published: 12/03/2026 14:01:08 by Mirko Petrelli

Artesian PowerShell Module

__Downloads__: 38 | __Repository__: 

## [Fortytwo.Collections.Criteria](https://www.powershellgallery.com/Packages/Fortytwo.Collections.Criteria/1.61.0) | 1.61.0

### Published: 12/03/2026 13:47:05 by Fortytwo

Client for the Fortytwo Galaxy Collections Criteria API, which allows you to create and manage collection criteria for various applications and services.

__Downloads__: 156 | __Repository__: 

## [HomeAssistantX](https://www.powershellgallery.com/Packages/HomeAssistantX/0.1.2) | 0.1.2

### Published: 12/03/2026 13:11:36 by Przemyslaw Klys

Task-oriented PowerShell access to Home Assistant Core and Supervisor through HomeAssistantX.

__Downloads__: 0 | __Repository__: https://github.com/EvotecIT/HomeAssistantX

## [PSCertificateEnrollment](https://www.powershellgallery.com/Packages/PSCertificateEnrollment/1.0.13) | 1.0.13

### Published: 12/03/2026 11:24:07 by Uwe Gradenegger

PowerShell Module for various PKI-related tasks.

__Downloads__: 49,774 | __Repository__: https://github.com/Sleepw4lker/PSCertificateEnrollment

## [TcXaeMgmt](https://www.powershellgallery.com/Packages/TcXaeMgmt/7.0.270) | 7.0.270

### Published: 12/03/2026 11:18:04 by Beckhoff

Cmdlets for Twincat ADS and device management for Powershell Core and Windows Powershell

__Downloads__: 61,710 | __Repository__: https://infosys.beckhoff.com/content/1033/tc3_ads_ps_tcxaemgmt/index.html

## [MyWebApi](https://www.powershellgallery.com/Packages/MyWebApi/0.8.0) | 0.8.0

### Published: 12/03/2026 10:44:49 by CPlugin

PowerShell module for CPlugin WebAPI: REST and real-time (SignalR) cmdlets that work with MetaTrader 4 and MetaTrader 5 servers - accounts, open positions, deposits, trade history, groups, symbols and server configuration for brokers. Product: https://mywebapi.com. Source: https://github.com/CPlugin/mywebapi.com-sdk-powershell. MetaTrader is a trademark of MetaQuotes Ltd.; this module is not affiliated with MetaQuotes.

__Downloads__: 0 | __Repository__: https://mywebapi.com/

## [adoscope](https://www.powershellgallery.com/Packages/adoscope/0.6.0) | 0.6.0

### Published: 12/03/2026 10:20:36 by Francesco Marotta

Read-only audit of an Azure DevOps Services organization: security, governance, hygiene and cost findings.

__Downloads__: 0 | __Repository__: https://github.com/cescomar/adoscope

## [Fostry](https://www.powershellgallery.com/Packages/Fostry/0.2.11) | 0.2.11

### Published: 12/03/2026 10:19:57 by Foste IT

Fostry from PowerShell: scripts and their runs, agents, alerts, monitors, variables, events and automations - as you, signed in or with a personal access token, or as an app; and inside an app Fostry runs, the app's own helpers.

__Downloads__: 0 | __Repository__: https://github.com/FosteIT/Fostry.Clients

## [PowerCraft.Continuity](https://www.powershellgallery.com/Packages/PowerCraft.Continuity/0.3.2) | 0.3.2

### Published: 12/03/2026 08:52:29 by The Code Kitchen

Saves the context of a working folder (Claude sessions and memory, GitHub Copilot chats, SpecStory history) from each machine into a repository of its own, with secrets masked and large sessions cut into segments, and writes the onboarding a new session starts from.

__Downloads__: 0 | __Repository__: https://github.com/The-Code-Kitchen/PowerCraft.Continuity

## [PSSailpoint](https://www.powershellgallery.com/Packages/PSSailpoint/2.1.94) | 2.1.94

### Published: 12/03/2026 08:23:22 by Sailpoint Developer Relations

PSSailpoint - the PowerShell module for IdentityNow

__Downloads__: 28,212 | __Repository__: 

## [PowerCraft.Sites](https://www.powershellgallery.com/Packages/PowerCraft.Sites/0.2.0) | 0.2.0

### Published: 12/03/2026 07:58:42 by The Code Kitchen

Markdown to static-website tool: a thin PowerShell shell over the PowerCraft.Sites.Core kernel. Builds a markdown content tree into a themed, file://-portable static site with deterministic output and machine-readable build reports.

__Downloads__: 0 | __Repository__: https://github.com/The-Code-Kitchen/PowerCraft.Sites

## [KubePS](https://www.powershellgallery.com/Packages/KubePS/1.3.3) | 1.3.3

### Published: 12/03/2026 06:43:19 by Oliver Galbraith

KubePS provides PowerShell commands for inspecting and troubleshooting Kubernetes clusters through the official Kubernetes .NET client. Select a cluster from your kubeconfig contexts and set a session-level default namespace, then retrieve and filter pods, deployments, ReplicaSets, namespaces, and nodes as concise summaries or full Kubernetes objects. Inspect node and pod metrics, allocated resources, and pod details; retrieve container logs or follow them as a live stream; and forward a local port to a pod. Requires PowerShell 7.4 or later. Metric commands require the cluster metrics API to be available.

__Downloads__: 0 | __Repository__: https://github.com/ollie-galbraith/KubePS

## [ZSVirt.PowerCLI](https://www.powershellgallery.com/Packages/ZSVirt.PowerCLI/0.1.0) | 0.1.0

### Published: 12/03/2026 04:47:03 by ZSVirt

ZSVirt management through the zsvirt CLI.

__Downloads__: 0 | __Repository__: https://github.com/ZSvirt/zsvirt-cli-go

## [PSBoombox](https://www.powershellgallery.com/Packages/PSBoombox/2.0.0) | 2.0.0

### Published: 12/03/2026 04:03:33 by Not Gary (Gregory F Martin)

PSBoombox is a native Windows PowerShell text-based media player.

__Downloads__: 0 | __Repository__: https://github.com/gregoryfmartin/PSBoombox

## [PSRPM](https://www.powershellgallery.com/Packages/PSRPM/2.1.0) | 2.1.0

### Published: 12/03/2026 02:14:40 by exh555

PSRPM (PowerShell Remote Process Manager) - Enterprise-grade, ultra-low-overhead, fileless remote and local process monitoring and management GUI built with WPF and native Reflection.Emit. Documentation & source: https://github.com/exh555/psrpm

__Downloads__: 0 | __Repository__: https://github.com/exh555/psrpm

## [365TUNE](https://www.powershellgallery.com/Packages/365TUNE/2.4.0) | 2.4.0

### Published: 12/02/2026 23:33:18 by Metawise Consulting LLC

365TUNE Security & Compliance Connector. Grants, checks and removes the access the 365TUNE assessment needs across Azure, Exchange Online, Teams, Microsoft Graph, Security & Compliance, SharePoint Online and Copilot Studio (Dataverse).

__Downloads__: 445 | __Repository__: https://365tune.com/

## [SecureMFA_DSAR_INTAKE](https://www.powershellgallery.com/Packages/SecureMFA_DSAR_INTAKE/3.0.1.1) | 3.0.1.1

### Published: 12/02/2026 23:09:39 by SecureMFA.com

SecureMFA DSAR Intake Portal with OTP.

Secure Data Subject Access Request (DSAR) intake SPA portal and API backend built on ASP.NET Core 10. Designed in alignment with data protection governance recommendations from authorities such as the UK Information Commissioners Office (ICO - https://ico.org.uk/) and the California Privacy Protection Agency (CPPA), the portal enables data subjects, third parties, and employees to submit formal data requests with supporting evidence. Key capabilities include email OTP identity verification, reCAPTCHA bot protection, WAF header validation, rate limiting, configurable validation rules, strict file upload controls, and automated storage of intake payloads, evidence files to Azure Blob Storage and self hosting in private Azure Cloud environment.

Prerequisites

- Azure App Service / Linux container host.
- OS with Windows x64 architecture or Linux x64.
- Minimum ASP.NET Core 10.0 Runtime.
- Azure Blob Storage account.
- Optional. Azure Communication Services.
- Optional. Azure FrontDoor Services.
- Optional. Azure App Configuration Services.
- Optional. Azure Application Insights

For quick start details visit https://www.securemfa.com/downloads/dsar-intake-portal-otp

__Downloads__: 0 | __Repository__: https://www.securemfa.com/

## [Shmuelie.Dsc](https://www.powershellgallery.com/Packages/Shmuelie.Dsc/0.2.0) | 0.2.0

### Published: 12/02/2026 23:09:34 by Shmueli Englard

Class-based DSC v3 resources for developer machine setup: directories, file copies, symbolic links, PowerShell modules, Copilot plugins/marketplaces, uv/Python/NuGet tooling, Chocolatey, scheduled tasks, local groups, and registry JSON.

__Downloads__: 0 | __Repository__: https://github.com/shmuelie/powershell-modules

## [VCF.RecoveryCoordinator](https://www.powershellgallery.com/Packages/VCF.RecoveryCoordinator/9.1.2.1003) | 9.1.2.1003

### Published: 12/02/2026 22:12:23 by Broadcom

PowerShell Module for VMware Cloud Foundation Recovery Coordinator (Instance Backup & Restore and Fleet Disaster Recovery)

__Downloads__: 0 | __Repository__: https://vmware.github.io/powershell-module-for-vmware-cloud-foundation-instance-recovery

## [M365DSC.CompositeResources](https://www.powershellgallery.com/Packages/M365DSC.CompositeResources/2.26.1202.100) | 2.26.1202.100

### Published: 12/02/2026 20:54:43 by Yorick Kuijs

DSC composite resource for configuring Microsoft 365

__Downloads__: 19,906 | __Repository__: https://github.com/ykuijs/M365DSC.CompositeResources

## [PowerShellUniversal.Component.Pivot.Demo](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Pivot.Demo/0.8.0) | 0.8.0

### Published: 12/02/2026 20:49:21 by eizedev

Showcase app for PowerShellUniversal.Component.Pivot: pivot reports on software release cycles (endoflife.date) and weather (Open-Meteo) with shipped snapshots or live data, your own CSV, JSON and Excel files read in the browser, the report as an Excel workbook or HTML file, rows from a pivotkit-server for the signed-in person, and a 5,000-row ticket report with templates, events, charts and page layouts; English and German.

__Downloads__: 0 | __Repository__: https://github.com/eizedev/powershell-universal-components

## [PowerShellUniversal.Component.Pivot](https://www.powershellgallery.com/Packages/PowerShellUniversal.Component.Pivot/0.13.0) | 0.13.0

### Published: 12/02/2026 20:13:52 by eizedev

Pivot report builder for PowerShell Universal apps: readers drag fields into rows, columns, values and filters and get a table or a chart, with date grouping, drill-down to the source rows, templates, undo, Excel, CSV, PNG, SVG and HTML export and the reader's own CSV, JSON and Excel files read in the browser; light and dark theme, English and German, fed straight from SQL DataTables, REST results and PowerShell objects.

__Downloads__: 0 | __Repository__: https://github.com/eizedev/powershell-universal-components

## [JSDR.Configuration](https://www.powershellgallery.com/Packages/JSDR.Configuration/9.0.1) | 9.0.1

### Published: 12/02/2026 19:17:53 by NetApp Inc.

PowerShell module for configuration of NetApp JetStream DR version 5.1.0

__Downloads__: 3,306 | __Repository__: https://www.jetstreamsoft.com/about/support/

## [Tecman.Tfs.Tools](https://www.powershellgallery.com/Packages/Tecman.Tfs.Tools/1.2.39.0) | 1.2.39.0

### Published: 12/02/2026 17:21:15 by Clever Dynamics

Functions to support Microsoft Dynamics 365 Business Central / Dynamics NAV development and integration with the Azure DevOps REST API

__Downloads__: 8,290 | __Repository__: 

## [PowerCraft.Word](https://www.powershellgallery.com/Packages/PowerCraft.Word/0.2.2) | 0.2.2

### Published: 12/02/2026 15:50:42 by The Code Kitchen

Markdown to Word: a thin PowerShell shell over the PowerCraft.Word.Core kernel. Renders markdown into a themed .docx with real figure captions, table of contents and list of figures fields, a token-substituted title page, deterministic output and a build report. Cross-platform, no Word, no COM, no Pandoc.

__Downloads__: 0 | __Repository__: https://github.com/The-Code-Kitchen/PowerCraft.Word

## [PowerCraft.Secrets](https://www.powershellgallery.com/Packages/PowerCraft.Secrets/2.3.0) | 2.3.0

### Published: 12/02/2026 15:18:25 by The Code Kitchen

Cross-platform secret management for PowerCraft tools: an encrypted store on disk, a folder per secret and one OpenPGP file per property, on the PowerCraft.Secrets.Core .NET kernel. No gpg installation needed.

__Downloads__: 25 | __Repository__: https://github.com/The-Code-Kitchen/PowerCraft.Secrets

## [PowerCraft.AI](https://www.powershellgallery.com/Packages/PowerCraft.AI/2.0.0) | 2.0.0

### Published: 12/02/2026 13:51:40 by The Code Kitchen

Unified multi-provider AI completion abstraction. One function call, any provider (OpenAI, Gemini, Anthropic).

__Downloads__: 21 | __Repository__: https://github.com/The-Code-Kitchen/PowerCraft.AI

## [Dune](https://www.powershellgallery.com/Packages/Dune/1.1.6) | 1.1.6

### Published: 12/02/2026 13:40:51 by yendico AG

Powershell Wrapper for Dune API (duneframework.com)

__Downloads__: 142 | __Repository__: 

## [DevOpsTools.AzureDevOps.PSRule](https://www.powershellgallery.com/Packages/DevOpsTools.AzureDevOps.PSRule/0.5.0) | 0.5.0

### Published: 12/02/2026 13:30:50 by Wesley Camargo

PSRule rules module for Azure DevOps project configuration best practices.
    This module helps to audit an Azure DevOps project for secure and best practice configuration.
    The module requires PSRule to be installed.

__Downloads__: 0 | __Repository__: https://github.com/wesleycamargo/DevOpsTools.AzureDevOps.PSRule

## [PSc8y](https://www.powershellgallery.com/Packages/PSc8y/2.60.0) | 2.60.0

### Published: 12/02/2026 07:43:43 by Reuben Miller

Cumulocity REST API

__Downloads__: 3,798 | __Repository__: https://reubenmiller.github.io/go-c8y-cli

## [Particular.ServiceControl.Management](https://www.powershellgallery.com/Packages/Particular.ServiceControl.Management/7.0.3) | 7.0.3

### Published: 12/02/2026 07:24:03 by Particular Software

ServiceControl Management

__Downloads__: 7,207 | __Repository__: https://github.com/Particular/ServiceControl

## [PsBash](https://www.powershellgallery.com/Packages/PsBash/0.15.7) | 0.15.7

### Published: 12/02/2026 06:37:15 by Andy Brummer

Real bash commands for PowerShell with typed objects. 76 commands (ls, grep, sort, awk, sed, jq, find, ps, du, tar, etc.) that accept real bash flags and return structured PowerShell objects while producing identical text output. Pipeline bridge pattern preserves typed objects through grep, sort, head, tail.

__Downloads__: 759 | __Repository__: https://github.com/standardbeagle/ps-bash

## [HtmlToMarkdown](https://www.powershellgallery.com/Packages/HtmlToMarkdown/1.2.18) | 1.2.18

### Published: 12/02/2026 06:01:00 by Brian Lalonde

Converts HTML to Markdown/CommonMark.

__Downloads__: 24,011 | __Repository__: https://github.com/brianary/HtmlToMarkdown/

## [AdoAzureHelper](https://www.powershellgallery.com/Packages/AdoAzureHelper/1.0.13) | 1.0.13

### Published: 12/02/2026 05:12:23 by Louis Wu

PowerShell Module for functions access Azure Resources using AAD Token

__Downloads__: 1,114 | __Repository__: 

## [AzureScout](https://www.powershellgallery.com/Packages/AzureScout/3.18.27) | 3.18.27

### Published: 12/02/2026 05:05:49 by Kristopher Turner

AzureScout — discover, inventory, and assess everything in your Azure environment from one command. Run Invoke-AzureScout with no parameters for a guided wizard, or drive it with switches: by default it inventories tenant-wide Azure ARM resources and produces the live React, Json, and JsonEvidence outputs; opt into Entra ID collection with -Scope All; add -Assessment to run a read-only CAF/WAF assessment. Detailed run logs capture debug and verbose diagnostics without adding console noise. See everything. Own your cloud. (Requires PowerShell 7 on PowerShell Core.)

__Downloads__: 34 | __Repository__: https://labs.hybridsolutions.cloud/azure-scout/

## [KlipAround](https://www.powershellgallery.com/Packages/KlipAround/1.0.4) | 1.0.4

### Published: 12/02/2026 04:52:26 by James Coe

KlipAround is a PowerShell module that implements a reliable, HDLC-inspired file transfer protocol over the clipboard.

__Downloads__: 0 | __Repository__: https://github.com/Synchronos/KlipAround

## [EntraAccessAudit](https://www.powershellgallery.com/Packages/EntraAccessAudit/1.4.0) | 1.4.0

### Published: 12/02/2026 02:46:17 by Riff Millar

A read-only audit of who can get into a Microsoft Entra ID tenant and how: privileged roles and PIM, stale and guest accounts, MFA coverage, app credentials and permissions, service accounts, Conditional Access gaps and tenant-wide settings. Reads Microsoft Graph with GET requests and .Read. scopes only, and writes HTML, CSV and JSON reports. Signing in needs Microsoft.Graph.Authentication; evaluating a saved snapshot needs nothing else.

__Downloads__: 0 | __Repository__: https://github.com/riffmillar-itadmin/entra-access-audit

## [QlikSenseCLI](https://www.powershellgallery.com/Packages/QlikSenseCLI/38.38.26230) | 38.38.26230

### Published: 12/02/2026 00:17:18 by Marc Collins

PowerShell module to interact with Qlik Sense QRS

__Downloads__: 511 | __Repository__: https://github.com/Nillth/QlikSenseCLI

## [PowerBGInfo](https://www.powershellgallery.com/Packages/PowerBGInfo/2.0.9) | 2.0.9

### Published: 12/01/2026 22:22:49 by Przemyslaw Klys

PowerBGInfo is a module that allows you to create background images with information about your environment.

__Downloads__: 612,914 | __Repository__: https://powerbginfo.com/

## [DesktopManager](https://www.powershellgallery.com/Packages/DesktopManager/5.1.0) | 5.1.0

### Published: 12/01/2026 21:58:30 by Przemyslaw Klys

Desktop Manager automates the Windows desktop: wallpapers and monitors, windows and their layouts, virtual desktops, audio and media, input and workspace recovery.

__Downloads__: 575,403 | __Repository__: https://github.com/EvotecIT/DesktopManager

## [AppVentiX](https://www.powershellgallery.com/Packages/AppVentiX/2026.1201.1700) | 2026.1201.1700

### Published: 12/01/2026 21:06:10 by AppVentiX

Provide extra functionality for AppVentiX.

__Downloads__: 1,605 | __Repository__: https://appventix.com/

## [ArtifactSigning](https://www.powershellgallery.com/Packages/ArtifactSigning/0.1.24) | 0.1.24

### Published: 12/01/2026 20:43:56 by James Parsons Jaxel Rojas Lopez

Enables the signing of a set of files with the Artifact Signing service.

__Downloads__: 14,127 | __Repository__: 

## [LibPhoneNumber.PWSH](https://www.powershellgallery.com/Packages/LibPhoneNumber.PWSH/0.0.2) | 0.0.2

### Published: 12/01/2026 20:33:32 by Craig Chamberlain

Exposes libphonenumber-csharp package itself ported from google's libphonenumber java package. Includes some helper Cmdlets

__Downloads__: 0 | __Repository__: https://github.com/CraigChamberlain/LibPhoneNumber.PWSH

## [AdminToolbox](https://www.powershellgallery.com/Packages/AdminToolbox/12.1.0.48) | 12.1.0.48

### Published: 12/01/2026 20:14:02 by Taylor Lee

Master module for a collection of modules. These modules are varied in their tasks. The overall purpose of them being to provide a powerfull Toolset to improve IT Admin workflows.

__Downloads__: 134,695 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox

## [AdminToolbox.SecOps](https://www.powershellgallery.com/Packages/AdminToolbox.SecOps/1.6.0.48) | 1.6.0.48

### Published: 12/01/2026 20:12:35 by Taylor Lee

Functions for Security Operations and Investigations

__Downloads__: 9,998 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.FortiWizard](https://www.powershellgallery.com/Packages/AdminToolbox.FortiWizard/2.23.0.48) | 2.23.0.48

### Published: 12/01/2026 20:12:30 by Taylor Lee

Functions that generate configuration scripts and manage FortiOS.

__Downloads__: 121,521 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.VMWareAutomate](https://www.powershellgallery.com/Packages/AdminToolbox.VMWareAutomate/4.10.0.48) | 4.10.0.48

### Published: 12/01/2026 20:11:18 by Taylor Lee

Functions to Automate Bulk VMWare Tasks

__Downloads__: 130,324 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.Remoting](https://www.powershellgallery.com/Packages/AdminToolbox.Remoting/1.11.0.48) | 1.11.0.48

### Published: 12/01/2026 20:11:07 by Taylor Lee

Functions for remote management and access.

__Downloads__: 129,818 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.Office365](https://www.powershellgallery.com/Packages/AdminToolbox.Office365/5.5.1.42) | 5.5.1.42

### Published: 12/01/2026 20:10:51 by Taylor Lee

Functions for working with Office365 and Azure modules

__Downloads__: 143,651 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.Networking](https://www.powershellgallery.com/Packages/AdminToolbox.Networking/2.25.1.28) | 2.25.1.28

### Published: 12/01/2026 20:10:38 by Taylor Lee

Network Troubleshooting Functions

__Downloads__: 422,586 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.MSGraph](https://www.powershellgallery.com/Packages/AdminToolbox.MSGraph/1.6.0.48) | 1.6.0.48

### Published: 12/01/2026 20:10:30 by Taylor Lee

Microsoft Graph interactive API Functions

__Downloads__: 114,860 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.FileManagement](https://www.powershellgallery.com/Packages/AdminToolbox.FileManagement/1.21.0.31) | 1.21.0.31

### Published: 12/01/2026 20:10:23 by Taylor Lee

File Management Functions

__Downloads__: 163,147 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.FFTools](https://www.powershellgallery.com/Packages/AdminToolbox.FFTools/4.18.0.48) | 4.18.0.48

### Published: 12/01/2026 20:10:13 by Taylor Lee

Expedite simple ffmpeg actions

__Downloads__: 235,988 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.Exchange](https://www.powershellgallery.com/Packages/AdminToolbox.Exchange/1.11.0.48) | 1.11.0.48

### Published: 12/01/2026 20:10:05 by Taylor Lee

Functions for Exchange Management

__Downloads__: 195,060 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.EndpointManagement](https://www.powershellgallery.com/Packages/AdminToolbox.EndpointManagement/4.16.0.48) | 4.16.0.48

### Published: 12/01/2026 20:09:57 by Taylor Lee

Functions for management of endpoints

__Downloads__: 183,440 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [AdminToolbox.ActiveDirectory](https://www.powershellgallery.com/Packages/AdminToolbox.ActiveDirectory/1.14.0.35) | 1.14.0.35

### Published: 12/01/2026 20:09:46 by Taylor Lee

Functions for Active Directory

__Downloads__: 200,737 | __Repository__: https://github.com/TheTaylorLee/AdminToolbox/

## [PSSync](https://www.powershellgallery.com/Packages/PSSync/1.5.0) | 1.5.0

### Published: 12/01/2026 18:22:32 by ShosMeister

A simple PowerShell directory synchronization utility inspired by rsync.

__Downloads__: 0 | __Repository__: https://github.com/ShosMeister/PSSync

## [AcuInstallerHelper](https://www.powershellgallery.com/Packages/AcuInstallerHelper/1.2.2) | 1.2.2

### Published: 12/01/2026 16:40:17 by Kyle Vanderstoep

PowerShell module for managing Acumatica ERP installations, sites, versions, and patches. Provides automated installation, site creation/removal, configuration management, and patch operations. Requires PowerShell 7.0 or higher.

__Downloads__: 419 | __Repository__: https://github.com/contou-consulting/acumatica-installerHelper

## [FileNet-IDM](https://www.powershellgallery.com/Packages/FileNet-IDM/2026.12.1) | 2026.12.1

### Published: 12/01/2026 14:56:59 by René Nyffenegger

A PowerShell module for FileNet COM objects

__Downloads__: 0 | __Repository__: 

## [EdgeProfileSync](https://www.powershellgallery.com/Packages/EdgeProfileSync/2.3.0) | 2.3.0

### Published: 12/01/2026 14:37:53 by Steven van Beek (based on EdgeProfiles by Michael Mardahl)

Fast backup, restore and multi-machine sync of Microsoft Edge profiles (bookmarks, settings, history, collections) without passwords or cookies.

__Downloads__: 0 | __Repository__: https://github.com/StevenVBeek/EdgeProfileSync

## [OdmApi](https://www.powershellgallery.com/Packages/OdmApi/2.1.460) | 2.1.460

### Published: 12/01/2026 13:24:50 by Quest Software Inc

PowerShell Management cmdlets for Quest OnDemand

__Downloads__: 8,845 | __Repository__: 

## [SCEPmanClient](https://www.powershellgallery.com/Packages/SCEPmanClient/3.2.0.0) | 3.2.0.0

### Published: 12/01/2026 11:58:23 by glueckkanja AG

PowerShell module to interact with SCEPman EST API

__Downloads__: 2,966 | __Repository__: https://scepman.com/

## [PS365](https://www.powershellgallery.com/Packages/PS365/0.7.14) | 0.7.14

### Published: 12/01/2026 11:31:24 by Bastien Perez

Module PS365

__Downloads__: 557 | __Repository__: https://github.com/bastienperez/PS365

## [FabricClientX](https://www.powershellgallery.com/Packages/FabricClientX/0.1.2) | 0.1.2

### Published: 12/01/2026 11:24:32 by Przemyslaw Klys

Microsoft Fabric and Power BI automation for PowerShell

__Downloads__: 0 | __Repository__: https://github.com/EvotecIT/DbaClientX

## [ResistorNetwork](https://www.powershellgallery.com/Packages/ResistorNetwork/1.1.0) | 1.1.0

### Published: 12/01/2026 09:37:12 by Pawel L.

Selecting a configuration of 1–3 resistors (series / parallel / mixed) to achieve a specified equivalent resistance.

__Downloads__: 0 | __Repository__: https://github.com/pzlgajowy/ResistorNetwork

## [M365Permissions](https://www.powershellgallery.com/Packages/M365Permissions/2.3.0) | 2.3.0

### Published: 12/01/2026 06:47:02 by Jos Lieben (jos@lieben.nu)

M365Permissions - Microsoft 365 & Azure Permission Scanner

For scheduled, unattended scans, every file and folder with unique permissions, escalation paths, a risk queue and change alerts, see the M365Permissions Cloud Edition (your own Azure subscription or hosted): https://m365permissions.com
Demo on a fictional company, no Azure subscription needed: https://demo.m365permissions.com/demo

This module reports on permissions across SharePoint, OneDrive, Entra ID, Teams, Exchange Online, Power BI, Power Platform, Azure RBAC, Azure DevOps and Purview, scores them with risk policies that include remediation advice, and compares scans over time.
It can scan multiple tenants and show an overview of all permissions for e.g. a specific user.

INSTALLATION:
    Install-PSResource -Name M365Permissions -Repository PSGallery

USAGE:
    Import-Module M365Permissions   # Opens GUI automatically in your browser

Free for non-commercial use. See https://jsolve.nl/commercial-use.html

__Downloads__: 6,692 | __Repository__: https://m365permissions.com/

## [Networkhorse](https://www.powershellgallery.com/Packages/Networkhorse/0.0.0.5) | 0.0.0.5

### Published: 12/01/2026 04:28:52 by Brian Lalonde

Useful https and network utilities.

__Downloads__: 58 | __Repository__: https://github.com/brianary/Networkhorse/

## [Locksmith](https://www.powershellgallery.com/Packages/Locksmith/2026.12.10219) | 2026.12.10219

### Published: 12/01/2026 02:20:06 by Jake Hildreth

A small tool to find and fix common misconfigurations in Active Directory Certificate Services.

__Downloads__: 16,975 | __Repository__: https://github.com/jakehildreth/Locksmith

## [DNSHealth](https://www.powershellgallery.com/Packages/DNSHealth/1.1.14) | 1.1.14

### Published: 12/01/2026 02:16:57 by John Duprey

CIPP DNS Health Check Module

__Downloads__: 606 | __Repository__: https://github.com/johnduprey/DNSHealth

## [ConsoleInk](https://www.powershellgallery.com/Packages/ConsoleInk/0.1.8) | 0.1.8

### Published: 12/01/2026 01:53:45 by Jon Davis

PowerShell module for rendering Markdown in the console using ConsoleInk.Net. Supports pipeline, string, and file input, with theming and color options.

__Downloads__: 82 | __Repository__: https://github.com/stimpy77/ConsoleInk.NET

## [PDS](https://www.powershellgallery.com/Packages/PDS/0.26.7) | 0.26.7

### Published: 12/01/2026 01:46:16 by itmvha

Personal Deploy Script

__Downloads__: 932 | __Repository__: 

## [psfdx](https://www.powershellgallery.com/Packages/psfdx/1.0.0) | 1.0.0

### Published: 11/30/2026 21:49:23 by Tony Ward

PowerShell commands for the Salesforce CLI (sf) that return PowerShell objects. The psfdx package installs every module: connection, users and permissions, APIs, data, metadata, logs, sandboxes and scratch orgs, development and tests, DevOps Center, packages, Agentforce and CLI plugins.

__Downloads__: 0 | __Repository__: https://github.com/tonygward/psfdx

## [EntraTest2](https://www.powershellgallery.com/Packages/EntraTest2/0.0.49) | 0.0.49

### Published: 11/30/2026 20:01:19 by shammu25

Entra test by gmail

__Downloads__: 0 | __Repository__: 

## [SysMaintainer](https://www.powershellgallery.com/Packages/SysMaintainer/1.0.3) | 1.0.3

### Published: 11/30/2026 17:33:44 by WindowsTools

System maintenance utilities: health checks, temp cleanup, and diagnostics for Windows administrators.

__Downloads__: 0 | __Repository__: https://github.com/windowstools/sysmaintainer

*Updated: Saturday, 05 December 2026 18:27:08 UTC*
