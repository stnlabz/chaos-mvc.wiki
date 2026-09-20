# ChAoS MVC Roadmap

This roadmap tracks completed ChAoS MVC milestones, the current released framework, active maintenance, planned developer tooling, and future development.

> **Current Release:** ChAoS MVC 1.2.1  
> **Current Status:** Stable  
> **Next Core Release:** Not assigned

## Status Key

- ✅ **DONE** — Completed and released
- 🔧 **MAINTENANCE** — Active maintenance of an established capability
- 🚧 **IN DEVELOPMENT** — Confirmed work currently being developed
- 📋 **PLANNED** — Accepted direction not yet completed
- 💡 **FUTURE** — Possible future direction without an assigned release

---

# Foundation

## ChAoS MVC Architecture

- [x] **DONE** — MVC application architecture
- [x] **DONE** — Protected Core framework under `/app`
- [x] **DONE** — Installation-owned userland under `/user`
- [x] **DONE** — Core routing
- [x] **DONE** — Controller and Model architecture
- [x] **DONE** — Database abstraction
- [x] **DONE** — Application configuration
- [x] **DONE** — Authentication and session handling
- [x] **DONE** — Administrative framework
- [x] **DONE** — User Module architecture
- [x] **DONE** — Administrative Module management
- [x] **DONE** — Installation-owned Theme architecture
- [x] **DONE** — Filesystem-backed Pages architecture
- [x] **DONE** — Centralized Core error handling
- [x] **DONE** — Core, Module, Theme, Page, and installation ownership boundaries

---

# Released

## v1.1.9 — Core/User Separation and Security

**Status:** ✅ **DONE**

ChAoS MVC 1.1.9 established the primary ownership boundary between the protected ChAoS MVC Core and installation-owned content.

### Core and User Separation

- [x] **DONE** — Establish `/user` as the installation-owned namespace
- [x] **DONE** — Move installation-owned Modules to `/user/modules`
- [x] **DONE** — Move installation-owned Themes to `/user/themes`
- [x] **DONE** — Preserve `/app` as the Core-owned application space
- [x] **DONE** — Establish Module ownership boundaries
- [x] **DONE** — Update Module discovery for userland Modules
- [x] **DONE** — Update Module routing for userland Modules
- [x] **DONE** — Update administrative Module handling
- [x] **DONE** — Protect Core and userland ownership boundaries
- [x] **DONE** — Reserve the Home route for the installation-owned Home Module
- [x] **DONE** — Remove obsolete Core controllers superseded by user Modules

### Authentication and Security

- [x] **DONE** — CSRF verification for authentication mutations
- [x] **DONE** — POST-only logout
- [x] **DONE** — POST-only protected account deletion
- [x] **DONE** — Hashed, expiring, single-use password-reset tokens
- [x] **DONE** — Login and password-recovery throttling
- [x] **DONE** — Session identifier regeneration after authentication
- [x] **DONE** — Secure session-cookie defaults
- [x] **DONE** — Administrative authorization boundaries
- [x] **DONE** — Output escaping across Core public and Admin views
- [x] **DONE** — Safe Markdown URL handling
- [x] **DONE** — Media upload MIME, size, and path protection
- [x] **DONE** — SQL identifier and parameter validation
- [x] **DONE** — Completed-installation protection for `/install`

### Themes

- [x] **DONE** — Installation-owned PHP Themes
- [x] **DONE** — `theme.json`
- [x] **DONE** — Theme header support
- [x] **DONE** — Theme navigation support
- [x] **DONE** — Theme footer support
- [x] **DONE** — Theme CSS assets
- [x] **DONE** — Theme JavaScript assets
- [x] **DONE** — Theme image assets
- [x] **DONE** — Theme icon assets
- [x] **DONE** — Confined Theme asset resolver
- [x] **DONE** — Theme asset delivery without copying Theme assets into `/public`
- [x] **DONE** — Active Theme selection through Site administration
- [x] **DONE** — Core Classic fallback Theme

### Module Security

- [x] **DONE** — Module controller ownership validation
- [x] **DONE** — Module route declaration validation
- [x] **DONE** — Routable action validation
- [x] **DONE** — Administrative Module access boundaries
- [x] **DONE** — Confined Module controller, Model, and View loading
- [x] **DONE** — Package identity validation
- [x] **DONE** — Update metadata validation
- [x] **DONE** — Release integrity validation
- [x] **DONE** — Developer signing trust support
- [x] **DONE** — Inert Admin Module discovery
- [x] **DONE** — Per-Module maintenance locks

### Module Updating

- [x] **DONE** — Remote Module update discovery
- [x] **DONE** — Installed and available version comparison
- [x] **DONE** — Signed release verification
- [x] **DONE** — SHA-256 package verification
- [x] **DONE** — Authorized package-host enforcement
- [x] **DONE** — Bounded remote downloads
- [x] **DONE** — Confined ZIP archive validation
- [x] **DONE** — Controlled whole-Module source replacement
- [x] **DONE** — Preserve installation-owned trust metadata
- [x] **DONE** — Automatic restoration after failed activation
- [x] **DONE** — Version-specific database migration support
- [x] **DONE** — Database migrations contained within signed packages
- [x] **DONE** — Preserve existing Module data during migration
- [x] **DONE** — Temporary update workspace cleanup

### Error Handling

- [x] **DONE** — Centralized MVC error handling
- [x] **DONE** — Production-safe error pages
- [x] **DONE** — Server-side error reference identifiers
- [x] **DONE** — Error and log correlation
- [x] **DONE** — Site-styled error presentation
- [x] **DONE** — Dependency-free emergency error rendering

### Qualification

- [x] **DONE** — Existing installation migration
- [x] **DONE** — User Module qualification
- [x] **DONE** — Theme qualification
- [x] **DONE** — Administrative workflow qualification
- [x] **DONE** — Routing qualification
- [x] **DONE** — Signed Module update qualification
- [x] **DONE** — Database migration qualification
- [x] **DONE** — Existing data preservation qualification
- [x] **DONE** — Post-update Module operation qualification

---

## v1.2.0 — Updating and Lifecycle Management

**Status:** ✅ **DONE**

ChAoS MVC 1.2.0 completed the Core update lifecycle, expanded Module and Theme lifecycle management, and established verified release distribution.

### Core Updater

- [x] **DONE** — Update ChAoS MVC from Site administration
- [x] **DONE** — Authoritative remote Core release discovery
- [x] **DONE** — Installed and available version comparison
- [x] **DONE** — Core update compatibility validation
- [x] **DONE** — Update preflight
- [x] **DONE** — Core package download
- [x] **DONE** — Package SHA-256 verification
- [x] **DONE** — Files-manifest verification
- [x] **DONE** — Core package staging
- [x] **DONE** — Backup of the existing distributed Core
- [x] **DONE** — Controlled whole-Core replacement
- [x] **DONE** — Stage-based update progress
- [x] **DONE** — Administrative progress polling
- [x] **DONE** — Automatic restoration after failed update
- [x] **DONE** — One retained previous-Core rollback
- [x] **DONE** — Core-only `/app` release scope
- [x] **DONE** — Preserve `/app/core/config.php`
- [x] **DONE** — Preserve installation-owned `/app/data`
- [x] **DONE** — Preserve installation-owned public views
- [x] **DONE** — Preserve `/user/modules`
- [x] **DONE** — Preserve `/user/themes`
- [x] **DONE** — Preserve `/user/pages`
- [x] **DONE** — Preserve `/public`
- [x] **DONE** — Remove obsolete distributed Core files
- [x] **DONE** — Clean temporary update files
- [x] **DONE** — Live-domain Core update qualification

### Release Distribution

- [x] **DONE** — Control-domain Core release builder
- [x] **DONE** — Verified Core ZIP generation
- [x] **DONE** — Core files-manifest generation
- [x] **DONE** — Core package SHA-256 publication
- [x] **DONE** — Authoritative `current.json` publication
- [x] **DONE** — Explicit minimum supported version
- [x] **DONE** — Required Core file validation
- [x] **DONE** — Rejection of public and userland package content
- [x] **DONE** — Release package scope enforcement

### Module Lifecycle

- [x] **DONE** — One retained previous Module filesystem release
- [x] **DONE** — Manual Module filesystem rollback
- [x] **DONE** — Explicit warning that filesystem rollback does not reverse SQL
- [x] **DONE** — Module Nuke
- [x] **DONE** — Removal of Module-owned database tables
- [x] **DONE** — Transactional Module quarantine before destructive cleanup
- [x] **DONE** — Restoration of live Module files after failed Nuke
- [x] **DONE** — Removal of retained Module snapshots during Nuke
- [x] **DONE** — Explicit lifecycle success and failure reporting
- [x] **DONE** — Administrative listing limited to Modules with public `admin()` methods
- [x] **DONE** — Service Module routing with declared index parameters

### Theme Updating

- [x] **DONE** — Remote Theme update discovery
- [x] **DONE** — Verify remote Theme identity against local `theme.json`
- [x] **DONE** — Compare installed and available Theme versions
- [x] **DONE** — Download Theme update packages
- [x] **DONE** — Verify Theme package SHA-256
- [x] **DONE** — Verify Theme publisher signatures
- [x] **DONE** — Stage Theme updates
- [x] **DONE** — Validate Theme package structure
- [x] **DONE** — Validate required Theme parts
- [x] **DONE** — Validate Theme PHP syntax
- [x] **DONE** — Activate validated Theme updates
- [x] **DONE** — Automatically restore failed Theme updates
- [x] **DONE** — Retain one previous Theme release
- [x] **DONE** — Manual Theme filesystem rollback
- [x] **DONE** — Clean temporary workspaces after success and failure
- [x] **DONE** — Preserve active Theme selection during updates
- [x] **DONE** — Theme updater qualification

### Publisher Verification

- [x] **DONE** — Shared Module and Theme release-signature contract
- [x] **DONE** — RSA-SHA256 publisher verification
- [x] **DONE** — Base64-encoded RSA public-key support
- [x] **DONE** — OpenPGP publisher verification
- [x] **DONE** — Isolated OpenPGP verification keyrings
- [x] **DONE** — Rejection of checksum-only publisher authentication
- [x] **DONE** — Cross-package-type signature separation
- [x] **DONE** — Preserve installation-pinned signing and network trust

### Site Administration

- [x] **DONE** — Site maintenance-mode control
- [x] **DONE** — Installation identity registration
- [x] **DONE** — Registration status and retry control
- [x] **DONE** — Registration limited to domain, ChAoS version, and PHP version
- [x] **DONE** — Optional Sentinel perimeter integration
- [x] **DONE** — Continue normally when Sentinel is not installed

---

## v1.2.1 — Pages, Discovery, and Security

**Status:** ✅ **DONE**  
**Released:** September 19, 2026

ChAoS MVC 1.2.1 added filesystem-backed Pages, expanded Markdown rendering, modernized public-resource discovery, introduced RSS and schema-validated Site Resource Declarations, and corrected public generation boundaries.

### Filesystem-Backed Pages

- [x] **DONE** — Installation-owned Pages under `/user/pages/{slug}`
- [x] **DONE** — `page.json` metadata
- [x] **DONE** — Markdown Page content
- [x] **DONE** — HTML Page content
- [x] **DONE** — Plain-text Page content
- [x] **DONE** — Passive JSON Page content
- [x] **DONE** — Clean root-level Page URLs
- [x] **DONE** — Core and Module routing priority over Pages
- [x] **DONE** — Draft and published states
- [x] **DONE** — Page creation through Admin
- [x] **DONE** — Page editing through Admin
- [x] **DONE** — Page slug changes
- [x] **DONE** — Page content-format selection
- [x] **DONE** — Theme-aware Page rendering
- [x] **DONE** — Recoverable Page deletion through `/user/pages/.trash`
- [x] **DONE** — Published Page discovery by Core generators

### Markdown Rendering

- [x] **DONE** — Heading anchors
- [x] **DONE** — Bold and italic text
- [x] **DONE** — Strikethrough
- [x] **DONE** — Inline code
- [x] **DONE** — Variable-length fenced code blocks
- [x] **DONE** — Explicit links
- [x] **DONE** — Automatic URL linking
- [x] **DONE** — Blockquotes
- [x] **DONE** — GitHub-style alerts
- [x] **DONE** — Horizontal rules
- [x] **DONE** — Nested ordered and unordered lists
- [x] **DONE** — Task lists
- [x] **DONE** — Tables
- [x] **DONE** — Definition lists
- [x] **DONE** — Footnotes
- [x] **DONE** — Escaped Markdown characters
- [x] **DONE** — Controlled small text
- [x] **DONE** — Allowlisted named colors
- [x] **DONE** — Raw source HTML escaping
- [x] **DONE** — Unsafe URL-scheme rejection

### SEO and Public Discovery

- [x] **DONE** — Filesystem-authoritative Core route discovery
- [x] **DONE** — Inert user Module discovery
- [x] **DONE** — Published Page discovery
- [x] **DONE** — Sitemap generation
- [x] **DONE** — ROR generation
- [x] **DONE** — LLMS map generation
- [x] **DONE** — RSS generation from published Posts
- [x] **DONE** — RSS presentation stylesheet
- [x] **DONE** — Site Resource Declaration generation
- [x] **DONE** — Remote STN-Labz Site Schema validation
- [x] **DONE** — Admin discovery-resource refresh
- [x] **DONE** — Separate artifact generation from public presentation

### Site Resource Security

- [x] **DONE** — Prevent repeated unauthenticated Site Schema retrieval
- [x] **DONE** — Prevent repeated public resource discovery and filesystem replacement
- [x] **DONE** — Bootstrap a missing `public/site.json` once
- [x] **DONE** — Publish `site.json` with crawler-readable permissions
- [x] **DONE** — Serve the previously validated artifact on later requests
- [x] **DONE** — Reject symbolic-link substitution
- [x] **DONE** — Keep normal regeneration within the authenticated Admin refresh path

### Stock Modules

- [x] **DONE** — Correct Home Module file manifest
- [x] **DONE** — Confirm Home as a public Module without an Admin interface
- [x] **DONE** — Align Home signing metadata with the current trust contract
- [x] **DONE** — Align Example Module signing metadata with the current trust contract
- [x] **DONE** — Remove obsolete undeclared Example migration material
- [x] **DONE** — Preserve Example as the canonical lifecycle and CRUD reference

---

# Current Maintenance

ChAoS MVC 1.2.1 is the current stable release.

No additional Core feature release is assigned by this roadmap. Current work is limited to evidence-based maintenance, qualification, documentation, and correction of confirmed defects.

## Core Maintenance

- [ ] 🔧 **MAINTENANCE** — Continue live-domain regression testing
- [ ] 🔧 **MAINTENANCE** — Continue security review of Core trust boundaries
- [ ] 🔧 **MAINTENANCE** — Continue release-builder and updater qualification
- [ ] 🔧 **MAINTENANCE** — Continue Module and Theme lifecycle qualification
- [ ] 🔧 **MAINTENANCE** — Continue documentation alignment with released behavior

## Supported Upgrade Window

- [x] **DONE** — ChAoS MVC 1.2.1 supports automatic updating from 1.2.0
- [x] **DONE** — Reject automatic updates from installations older than the published minimum version
- [x] **DONE** — Preserve manual download and update paths for older installations
- [ ] **PLANNED** — Evaluate support for a consistent two-release automatic upgrade window

---

# Planned Development

## Developer Tooling

### Module Builder

- [x] **DONE** — Module project creation
- [x] **DONE** — Standard ChAoS MVC Module structure
- [x] **DONE** — Module packaging
- [x] **DONE** — Module release generation
- [x] **DONE** — Project management
- [x] **DONE** — Userland Module Builder
- [x] **DONE** — RSA-SHA256 release signing
- [x] **DONE** — OpenPGP release signing
- [x] **DONE** — Complete live Module project editing
- [ ] **PLANNED** — Complete project file operations
- [x] **DONE** — Integrate Module Builder with developer certification
- [x] **DONE** — Certification-aware release signing
- [ ] **PLANNED** — Developer artifact management

### Theme Builder

- [x] **DONE** — Userland Theme Builder
- [x] **DONE** — Standard user Theme package generation
- [x] **DONE** — RSA-SHA256 release signing
- [x] **DONE** — OpenPGP release signing
- [ ] **PLANNED** — Complete Theme project editing
- [ ] **PLANNED** — Complete Theme file operations
- [x] **DONE** — Integrate Theme Builder with developer certification
- [ ] **PLANNED** — Certification-aware Theme release workflow
- [ ] **PLANNED** — Developer Theme artifact management

### Theme Lifecycle

- [ ] **PLANNED** — Theme Nuke support from `/admin/themes`
- [ ] **PLANNED** — Define Theme-owned data cleanup if Theme-owned data is introduced
- [ ] **PLANNED** — Complete destructive Theme lifecycle qualification

---

# Developer Certification

ChAoS MVC development tooling and certification are intended to work together.

Developers do not need certification to learn ChAoS MVC or use its development tools. Certification establishes the authority to identify completed work as certified ChAoS MVC development.

- [x] **DONE** — Chaos Theme Developer certification level established
- [x] **DONE** — Certified Module Developer certification level established
- [x] **DONE** — Chaos Certified Developer certification level established
- [x] **DONE** — Certification badges established
- [x] **DONE** — Public certification information
- [x] **DONE** — Module Builder certification integration
- [x] **DONE** — Theme Builder certification integration
- [x] **DONE** — Certification-aware artifact signing
- [ ] **PLANNED** — Developer artifact retrieval
- [ ] **PLANNED** — Certification workflow qualification

---

# Developer Documentation

- [x] **DONE** — Developer documentation area
- [x] **DONE** — Canonical Example Module
- [x] **DONE** — Module Creation Guide
- [x] **DONE** — Module development documentation
- [x] **DONE** — Theme development documentation
- [x] **DONE** — Theme update contract
- [x] **DONE** — Release-signature contract
- [x] **DONE** — Pages documentation
- [x] **DONE** — Markdown rendering documentation
- [x] **DONE** — SEO and discovery documentation
- [x] **DONE** — Development rules and Gateway of Compliance
- [ ] **PLANNED** — Continue supported public API documentation
- [ ] **PLANNED** — Expand certification documentation
- [ ] **PLANNED** — Expand updater development documentation
- [ ] **PLANNED** — Publish additional lifecycle qualification procedures

---

# Future

The following areas remain future directions and are not assigned to a specific release.

- [ ] 💡 **FUTURE** — Continue expanding supported public ChAoS MVC APIs
- [ ] 💡 **FUTURE** — Continue developer tooling integration
- [ ] 💡 **FUTURE** — Continue certification automation
- [ ] 💡 **FUTURE** — Continue Module lifecycle improvements
- [ ] 💡 **FUTURE** — Continue Theme lifecycle improvements
- [ ] 💡 **FUTURE** — Continue Pages lifecycle improvements
- [ ] 💡 **FUTURE** — Continue public resource and schema integration
- [ ] 💡 **FUTURE** — Continue security hardening as the framework evolves

---

# Development Principle

ChAoS MVC development follows one architectural principle:

> **Protect the Core. Grow outward.**

The Core provides the framework.

Modules, Themes, and Pages provide the growth.