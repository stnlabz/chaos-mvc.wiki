
# Chaos MVC Roadmap

This roadmap tracks the development of Chaos MVC, including completed milestones, current development, and planned work.

> **Current Release:** Chaos MVC 1.1.9

**Status Key**

- ✅ **DONE** — Completed and released
- 🚧 **IN DEVELOPMENT** — Current development
- 📋 **PLANNED** — Planned development
- 💡 **FUTURE** — Future direction

---

## Foundation

### Chaos MVC Architecture

- [x] **DONE** — MVC application architecture
- [x] **DONE** — Core framework under `/app`
- [x] **DONE** — Core routing
- [x] **DONE** — Controller and model architecture
- [x] **DONE** — Database abstraction
- [x] **DONE** — Application configuration
- [x] **DONE** — Authentication and administrative framework
- [x] **DONE** — Module architecture
- [x] **DONE** — Administrative module management
- [x] **DONE** — Theme architecture
- [x] **DONE** — Centralized error handling

---

# Released

## v1.1.9 — Core/User Separation & Security

**Status:** ✅ **DONE**

Version 1.1.9 established the ownership boundary between the Chaos MVC Core and installation-owned content.

### Core / User Separation

- [x] **DONE** — Establish `/user` installation-owned namespace
- [x] **DONE** — Move installation-owned modules to `/user/modules`
- [x] **DONE** — Move installation-owned themes to `/user/themes`
- [x] **DONE** — Preserve `/app` as the Core-owned application space
- [x] **DONE** — Establish module ownership boundaries
- [x] **DONE** — Update module discovery for user-land modules
- [x] **DONE** — Update module routing for user-land modules
- [x] **DONE** — Update administrative module handling
- [x] **DONE** — Protect Core/user ownership boundaries

### Themes

- [x] **DONE** — Installation-owned PHP themes
- [x] **DONE** — `theme.json`
- [x] **DONE** — Theme header support
- [x] **DONE** — Theme navigation support
- [x] **DONE** — Theme footer support
- [x] **DONE** — Theme CSS assets
- [x] **DONE** — Theme JavaScript assets
- [x] **DONE** — Theme image assets
- [x] **DONE** — Theme icon assets
- [x] **DONE** — Theme asset resolver
- [x] **DONE** — Theme asset delivery without copying assets into `/public`

### Module Security

- [x] **DONE** — Module controller ownership validation
- [x] **DONE** — Module route declaration validation
- [x] **DONE** — Routable action validation
- [x] **DONE** — Administrative module access boundaries
- [x] **DONE** — Package identity validation
- [x] **DONE** — Update metadata validation
- [x] **DONE** — Release integrity validation
- [x] **DONE** — Module signing trust support

### Module Updating

- [x] **DONE** — Remote module update discovery
- [x] **DONE** — Version comparison
- [x] **DONE** — Signed release verification
- [x] **DONE** — SHA-256 package verification
- [x] **DONE** — Controlled module source replacement
- [x] **DONE** — Preserve installation-owned trust metadata
- [x] **DONE** — Module source rollback on activation failure
- [x] **DONE** — Version-specific database migration support
- [x] **DONE** — Database migration contained within signed package
- [x] **DONE** — Preserve existing module data during migration
- [x] **DONE** — Temporary update file cleanup

### Error Handling

- [x] **DONE** — Centralized MVC error handling
- [x] **DONE** — Production-safe error pages
- [x] **DONE** — Server-side error reference identifiers
- [x] **DONE** — Error/log correlation

### Qualification

- [x] **DONE** — Existing installation migration
- [x] **DONE** — User module qualification
- [x] **DONE** — Theme qualification
- [x] **DONE** — Administrative workflow qualification
- [x] **DONE** — Routing qualification
- [x] **DONE** — Signed module update qualification
- [x] **DONE** — Database migration qualification
- [x] **DONE** — Existing data preservation qualification
- [x] **DONE** — Post-update module operation qualification

---

# Current Development

## v1.1.10 — Updating & Maintenance

**Status:** 🚧 **IN DEVELOPMENT**

Version 1.1.10 builds on the ownership boundaries established by 1.1.9.

Its primary development areas are theme updating and the Chaos MVC Core update lifecycle.

### Administration

- [x] **DONE** — Post-1.1.9 administrative maintenance
- [x] **DONE** — Administrative migration fixes
- [x] **DONE** — Module administration fixes
- [x] **DONE** — Theme administration fixes

### Theme Updating

- [ ] **IN DEVELOPMENT** — Read remote theme update JSON
- [ ] **IN DEVELOPMENT** — Verify remote identity against local `theme.json`
- [ ] **IN DEVELOPMENT** — Compare installed and available versions
- [ ] **IN DEVELOPMENT** — Download theme update package
- [ ] **IN DEVELOPMENT** — Verify update package
- [ ] **IN DEVELOPMENT** — Stage theme update
- [ ] **IN DEVELOPMENT** — Run local validation
- [ ] **IN DEVELOPMENT** — Activate validated update
- [ ] **IN DEVELOPMENT** — Roll back failed update
- [ ] **IN DEVELOPMENT** — Clean `/tmp` after successful update
- [ ] **IN DEVELOPMENT** — Clean `/tmp` after failed update
- [ ] **IN DEVELOPMENT** — Theme `nuke` support from `/admin/themes`
- [ ] **IN DEVELOPMENT** — Bring `/admin/themes` into the established Admin Flow
- [ ] **IN DEVELOPMENT** — Theme updater qualification

### Chaos MVC Core Updater

- [ ] **IN DEVELOPMENT** — Update Chaos MVC from site administration
- [ ] **IN DEVELOPMENT** — Remote Core release discovery
- [ ] **IN DEVELOPMENT** — Version comparison
- [ ] **IN DEVELOPMENT** — Update preflight
- [ ] **IN DEVELOPMENT** — Download Core package
- [ ] **IN DEVELOPMENT** — Verify package SHA-256
- [ ] **IN DEVELOPMENT** — Stage Core package
- [ ] **IN DEVELOPMENT** — Back up affected Core files
- [ ] **IN DEVELOPMENT** — Controlled application of update
- [ ] **IN DEVELOPMENT** — Real stage-based update progress
- [ ] **IN DEVELOPMENT** — Administrative progress polling
- [ ] **IN DEVELOPMENT** — Automatic refresh when update completes
- [ ] **IN DEVELOPMENT** — Rollback capability
- [ ] **IN DEVELOPMENT** — Optional explicitly declared database migration
- [ ] **IN DEVELOPMENT** — Update only Core-owned `/app`
- [ ] **IN DEVELOPMENT** — Preserve `/user/modules`
- [ ] **IN DEVELOPMENT** — Preserve `/user/themes`
- [ ] **IN DEVELOPMENT** — Preserve installation-owned libraries/content
- [ ] **IN DEVELOPMENT** — Clean temporary update files
- [ ] **IN DEVELOPMENT** — Core updater qualification

### Supported Upgrade Window

- [ ] **IN DEVELOPMENT** — Support automatic updating from the two previous releases
- [ ] **IN DEVELOPMENT** — Reject automatic updates from installations older than the supported update window
- [ ] **IN DEVELOPMENT** — Retain manual download/update path for older installations

---

# Planned Development

## Developer Tooling

### Module Builder

- [x] **DONE** — Module project creation
- [x] **DONE** — Standard Chaos MVC module structure
- [x] **DONE** — Module packaging
- [x] **DONE** — Module release generation
- [x] **DONE** — Project management
- [x] **DONE** — User-land Module Builder
- [ ] **PLANNED** — Complete live module project editing
- [ ] **PLANNED** — Complete project file operations
- [ ] **PLANNED** — Integrate Module Builder with developer certification
- [ ] **PLANNED** — Certification-aware release signing
- [ ] **PLANNED** — Developer artifact management

### Theme Builder

- [x] **DONE** — User-land Theme Builder
- [x] **DONE** — Standard user theme package generation
- [ ] **PLANNED** — Complete theme project editing
- [ ] **PLANNED** — Complete theme file operations
- [ ] **PLANNED** — Integrate Theme Builder with developer certification
- [ ] **PLANNED** — Certification-aware theme release workflow

---

# Developer Certification

Chaos MVC development tooling and certification are intended to work together.

Developers do not need certification to learn Chaos MVC or use its development tools. Certification establishes the authority to identify completed work as certified Chaos MVC development.

- [x] **DONE** — Chaos Theme Developer certification level established
- [x] **DONE** — Certified Module Developer certification level established
- [x] **DONE** — Chaos Certified Developer certification level established
- [x] **DONE** — Certification badges established
- [x] **DONE** — Public certification information
- [ ] **PLANNED** — Module Builder certification integration
- [ ] **PLANNED** — Theme Builder certification integration
- [ ] **PLANNED** — Certification-aware artifact signing
- [ ] **PLANNED** — Developer artifact retrieval
- [ ] **PLANNED** — Certification workflow qualification

---

# Developer Documentation

- [x] **DONE** — Developer documentation area
- [x] **DONE** — Example Module
- [x] **DONE** — Module development documentation
- [x] **DONE** — Theme development documentation
- [x] **DONE** — Development rules / Gateway of Compliance
- [ ] **PLANNED** — Continue supported public API documentation
- [ ] **PLANNED** — Expand certification documentation
- [ ] **PLANNED** — Expand updater development documentation

---

# Future

The following areas remain future development and are not assigned to a specific release by this roadmap.

- [ ] **FUTURE** — Continue expanding supported public Chaos MVC APIs
- [ ] **FUTURE** — Continue developer tooling integration
- [ ] **FUTURE** — Continue certification automation
- [ ] **FUTURE** — Continue module lifecycle improvements
- [ ] **FUTURE** — Continue theme lifecycle improvements
- [ ] **FUTURE** — Continue security hardening as the framework evolves

---

# Development Principle

Chaos MVC development follows one architectural principle:

> **Protect the core. Grow outward.**

The Core provides the framework.

Modules and themes provide the growth.