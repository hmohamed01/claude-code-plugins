# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2026-12-05] - Swift Developer Skill Sync and Agent Optimization

### Changed
- **swift-developer** v0.4.0 - Synced swift-knowledge skill with the standalone swift-development skill (`5d08064`)
  - SKILL.md rebuilt from upstream: Quick Start and Core Workflows sections, raw-markdown map of all 23 Swift Testing documentation pages, Swift Evolution URL construction, `WebSearch` fallback for directory discovery
  - `references/architecture.md` restored deep linking, coordinator usage, `NavigationView` (iOS 13-15), `POST` requests, and Combine integration examples
  - Scripts restored to upstream versions (inline comments only; no behavior change)
  - Agent documentation sources now use raw markdown URLs only, with URL-conversion and fallback rules
  - Agent gains the `WebSearch` tool for the documentation fallback
- **swift-developer** agent restructured for progressive disclosure
  - Description cut from 2,069 to 422 characters: prose trigger summary, with worked scenarios moved to a "When to invoke" body section
  - System prompt cut by roughly half: a "Before you... → Read" routing table replaces inline reference, script, and command listings
  - Swift Book URL table compressed to a single URL template plus topic list
  - Long files (`SKILL.md`, `architecture.md`) are read by section via Grep plus `offset`/`limit`; script usage is read from each script's header
  - Agent now knows the write hook's blocked patterns, so it fixes a blocked write instead of retrying it

### Removed
- **swift-developer** `references/best-practices.md` plugin-only sections (Code Style, Error Handling, Memory Management, Concurrency, Testing) — not present in upstream
- **swift-developer** agent's Swift Compiler Docs source — a `github.com` directory URL that WebFetch cannot parse
- **swift-developer** agent's inline Swift 6 concurrency examples and xcodebuild/simctl command blocks — duplicated `concurrency.md`, `xcodebuild.md`, and `simctl.md`

## [2026-09-12] - PowerShell Developer Documentation Lookup

### Added
- **powershell-developer** v0.2.0 - Synced with powershell-expert skill v1.2.0
  - `references/doc-sources.md` - routing map for all four MicrosoftDocs repositories, with verified URL templates, module inventories, case-sensitivity rules, and a 404 troubleshooting table
  - Agent now constructs raw `raw.githubusercontent.com` markdown URLs directly instead of searching for rendered Learn pages
  - Version-selection policy: pin the PowerShell edition from context; with no signal fetch both `7.5` and `5.1` and state parameter differences
  - Five-stage fallback chain (raw markdown → GitHub contents API → Learn → WebSearch → local `Get-Help`)
  - PSResourceGet cmdlets with no legacy equivalent documented in `powershellget.md`

### Changed
- **powershell-developer** agent: "Module Verification" section reworked into "Documentation Lookup"; output format now reports which sources were fetched and any cross-edition difference found

### Fixed
- `Save-PSResource -IncludeXml` was documented as including dependencies; it includes the PSGetModuleInfo.xml metadata file
- `Search-Gallery.ps1` passed `-Type` and `-Prerelease` to `Find-Module`, which accepts neither; the legacy path now uses `Find-Script` for scripts and `-AllowPrerelease`
- `Search-Gallery.ps1` left `$useLegacy` unassigned when PSResourceGet was present, failing under `Set-StrictMode`
- `Ensure-Module` example renamed to `Initialize-RequiredModule` — `Ensure` is not an approved verb

## [2026-02-18] - SQL Developer DSC Support

### Added
- **sql-developer** v0.1.2 - Added SqlServerDsc resource for deployment and configuration work
  - Agent references SqlServerDsc DSC module via WebFetch (wiki, README, schema.mof)
  - Covers SQL Server installation, Availability Groups, memory, MaxDOP, logins, roles, permissions
  - Skill updated with DSC documentation sources and verification guidance

## [2026-02-03] - SQL Developer Fix

### Fixed
- **sql-developer** v0.1.1 - Fixed hooks.json schema (was array, should be object with event names)

## [2026-02-03] - SQL Developer Plugin

### Added
- **sql-developer** plugin (v0.1.0)
  - Autonomous agent for SQL Server and T-SQL development
  - sql-knowledge skill with patterns, performance, security, data-types, and transactions references
  - Live syntax verification against Microsoft GitHub docs (MicrosoftDocs/sql-docs)
  - PostToolUse hooks for unsafe SQL pattern detection (injection, NOLOCK, cursors, non-SARGable)
  - Slash command `/sql-developer:sql-developer`

### Changed
- Updated marketplace.json to include sql-developer
- Updated root README.md with sql-developer in plugins table

## [2026-02-03] - Plugin Revisions

### Changed
- **swift-developer** v0.3.1
- **rust-developer** v0.2.1
- **powershell-developer** v0.1.1

### Fixed
- swift-developer force unwrap detection now works at end of line
- powershell-developer hook grep syntax error causing "0\n0" output
- Standardized rust-developer hook output format to match other plugins
- Consistent `${CLAUDE_PLUGIN_ROOT}` usage in all hooks.json files
- Replaced deprecated `TodoWrite` with `TaskCreate`/`TaskUpdate`/`TaskList` in all agents

## [2026-02-03] - New Plugin

### Added
- **powershell-developer** plugin (v0.1.0)
  - Autonomous agent for PowerShell scripts, modules, and Windows Forms/WPF GUIs
  - Skill imported from powershell-expert with best practices, GUI development, and PowerShellGet references
  - PreToolUse hooks for pattern detection (aliases, missing CmdletBinding, hardcoded credentials)
  - PowerShell Gallery module verification via WebFetch/WebSearch
  - Slash command `/powershell-developer:powershell-developer`

### Fixed
- rust-developer installation instructions now use marketplace format

## [2026-01-12]

### Added
- Demo image to root README showcasing plugin usage
- shields.io badges to all plugin READMEs (license, platform, language, Claude Code)
- Slash command support for swift-developer and rust-developer plugins

### Fixed
- Slash command format in all READMEs (plugin:command syntax)
- rust-developer hooks.json schema validation
- Usage examples updated to show inline task format

## [2026-01-10]

### Added
- **rust-developer** plugin (v0.2.0)
  - Autonomous agent for Rust development with cargo, clippy, async patterns
  - rust-knowledge skill with ownership, error handling, async, testing references
  - PreToolUse hooks for unsafe pattern detection
  - WebAssembly and web framework support (Axum, Actix, Rocket)
  - Utility scripts for project creation, testing, and linting

### Changed
- Removed version field from skill frontmatter (not required)

## [2026-01-05]

### Added
- **swift-developer** plugin (v0.2.0)
  - Autonomous agent for iOS/macOS development, Swift packages, SwiftUI
  - swift-knowledge skill with concurrency, testing, architecture references
  - PreToolUse hooks for unsafe Swift pattern detection (force unwraps, hardcoded secrets)
  - Apple documentation verification via WebFetch (GitHub-based sources)
  - Utility scripts for package creation, testing, formatting, and simulator management
- Monorepo structure with root README listing all plugins
- marketplace.json for plugin installation via Claude Code marketplace
- GitHub Sponsors configuration

### Changed
- Linked swift-developer agent to swift-knowledge skill for reference file access
- Simplified installation instructions to use marketplace

---

## Plugin Versions

| Plugin | Current Version | Initial Release |
|--------|-----------------|-----------------|
| swift-developer | 0.4.0 | 2026-01-05 |
| rust-developer | 0.2.1 | 2026-01-10 |
| powershell-developer | 0.2.0 | 2026-02-03 |
| sql-developer | 0.1.2 | 2026-02-03 |
