# YOURS + WRIGHT — Master Product Vision Baseline 001

**Status:** Master vision baseline / proposed product authority  
**Branch:** `yours/master-vision-baseline-001`  
**Purpose:** Establish the intended destination for YOURS + WRIGHT before implementation planning or composition.  
**Authority:** Product vision and architectural direction only. This document does not claim that every described capability exists, is tested, or is production-ready.

## 1. The central idea

**YOURS is a personal digital home where people can live their digital lives, create, work, connect, present themselves, build opportunities, and control what they share. WRIGHT is the creation and innovation engine inside that home: it helps people turn ideas into real projects, designs, experiences, prototypes, and products.**

YOURS gives a person's digital world a home. WRIGHT gives that person tools to create within it. Together they connect people, ideas, businesses, creative work, collaboration, and opportunity.

Brand language:
- YOURS: **Your world. Your people. Your possibilities.**
- WRIGHT: **If you can imagine it, begin building it.**
- YOURS + WRIGHT: **Your ideas deserve a place in the world.**
- Core principle: YOURS gives imagination a home; WRIGHT gives imagination the ability to become creation.

## 2. The four-part platform architecture

### 2.1 YOURS Core — identity, home, connection, and opportunity

YOURS is the primary member-facing ecosystem. It brings together:
- Personal identity, profiles, and customizable public presentation.
- Private personal Home and functional Rooms.
- Friends, relationships, communities, messages, and collaboration.
- Professional identity, portfolios, demonstrated skills, projects, services, and opportunities.
- Creator and business presence, products, services, customer relationships, and commerce.
- Discovery, publishing, events, showcases, and community participation.
- Privacy, permissions, account settings, and owner control.

YOURS is not simply a social feed, link page, or directory of tools. It is a unified digital home with distinct personal, creative, professional, social, and business environments.

### 2.2 WRIGHT Core — creation and innovation engine

WRIGHT is an integrated creation and engineering ecosystem, not merely a chatbot or image generator. It interprets a person's intent and helps coordinate suitable tools and workflows.

Core workflow:
**IDEA / DESCRIBE → INTERPRET → DESIGN → GENERATE → BUILD → EXPERIENCE → TEST → REFINE → PRESERVE → PUBLISH**

WRIGHT should support natural-language project definition, structured requirements, design, 2D/3D creation, asset workflows, simulation, testing, collaboration, iteration, project continuity, and export/publishing. AI is one capability within WRIGHT; professional tools, deterministic software, human expertise, and external engines remain important.

WRIGHT should be modular and model-agnostic. Candidate model providers include OpenAI, Anthropic, Gemini, DeepSeek, Qwen, and supported open models. Provider choice must remain replaceable rather than becoming the platform's identity or a single point of failure.

### 2.3 YOURS + WRIGHT Integration Core

The integration layer connects member identity and permissions to creation, collaboration, publishing, discovery, and commerce.

It should support:
- Entering WRIGHT from a YOURS account and returning to YOURS without losing context.
- Publishing selected WRIGHT work to a personal Master Room, portfolio, business page, showcase, or approved marketplace.
- Inviting collaborators with scoped permissions.
- Attribution of creators, contributors, reviewers, and authorized collaborators.
- Discovery of people and businesses seeking ideas, skills, designs, prototypes, or innovation.
- Notifications, project invitations, project handoffs, and collaboration records.
- Export and external integrations where supported.

The integration is bidirectional: YOURS members can create through WRIGHT, and WRIGHT creations can become part of the member's chosen public or professional presence on YOURS.

### 2.4 Unified Project & Asset Registry

This is a foundational platform service, not an optional filing cabinet. It preserves the identity, origin, evolution, contributors, permissions, and publication history of projects and assets.

A registry record should be able to represent:
- Stable project or asset identifier.
- Original creator and associated member/business.
- Original idea, user-provided description, requirements, and constraints.
- Collaborators and their roles/contributions.
- Source files, generated files, references, and linked assets.
- Version history, branches, revisions, and transformations.
- Ownership and rights declarations supplied by relevant parties.
- Access permissions, sharing scope, and revocation history.
- Tests, validation results, review records, and evidence.
- Publication, release, licensing, and commercialization status.

Preserve original source material and maintain lineage. A hash, timestamp, or registry entry is useful provenance evidence but does not, by itself, establish legal ownership, inventorship, patent priority, or copyright status.

## 3. YOURS Home, Rooms, and Master Room

YOURS uses a home metaphor as a functional privacy and navigation model.

- **Home:** the member's private headquarters and control plane.
- **Rooms:** private, purpose-built working environments with suitable tools and layouts.
- **Master Room:** the member's public, owner-curated presentation, portfolio, and community destination.
- **Connections:** scoped links among people, businesses, projects, resources, and authorized external services.

A visitor to a Master Room must not gain access to the owner's private Home, Rooms, drafts, connected accounts, private project metadata, or activity. Publishing selected work is different from granting workspace access. Sharing must be deliberate, scoped, revocable, and private by default.

Master Room customization should allow highly differentiated presentations: layout, typography, backgrounds, media, graphics, animation, interactive elements, portfolio arrangements, and supported 2D/3D experiences. Owners choose what is public and which visitor interactions are enabled.

## 4. WRIGHT environments

WRIGHT should expose specialized environments over shared creation infrastructure. Each environment has a clear purpose, its own suitable interface and tools, and honest capability status.

Initial environment catalog:
1. **StarWright** — space and aerospace concepts.
2. **CartWright** — automotive concepts and vehicle design.
3. **BoatWright** — marine craft and systems.
4. **PlaneWright** — aviation concepts and aircraft design.
5. **HouseWright** — architecture, buildings, and interiors.
6. **FarmWright** — agriculture, land planning, and farm systems.
7. **WRIGHT World** — immersive 3D worlds and interactive environments.
8. **LiveWright** — real-time collaboration and shared creation.
9. **WRIGHT Innovation** — general invention, product, and technology development.
10. **WRIGHT Design** — 2D/3D design, materials, textures, lighting, and visual workflows.
11. **WRIGHT Construction & Infrastructure Intelligence Simulator** — above-ground and underground infrastructure, telecommunications/fiber, electrical, water, sewer, drainage, civil/transportation, construction operations, GIS, digital twins, planning, and verification.

The catalog is extensible. Additional rooms and environments must be justified by a defined purpose, actual tool capabilities, interfaces, permissions, and verification plan.

### Construction and infrastructure truthfulness

Infrastructure views must distinguish **verified, surveyed, field-located, inferred, approximate, proposed, and unknown** assets. Do not present inferred or approximate underground conditions as verified. Use authorized records, surveys, field measurements, and permitted imagery. Safety-critical decisions require qualified professionals and applicable regulatory processes.

## 5. Human contribution and opportunity

YOURS + WRIGHT should expand people's ability to participate, create, contribute, collaborate, and pursue opportunity.

People may contribute ideas, designs, artwork, music, writing, research, practical skills, technical knowledge, programming, testing, products, services, and community work. Contributions should be attributable and may be recognized or compensated through real customer demand, agreements, licensing, business activity, or platform mechanisms. Participation does not guarantee income, and not every creative act needs to be monetized.

The platform should reduce unnecessary credential barriers by allowing people to demonstrate skills through portfolios, work samples, practical experience, projects, and tested competencies. This is not anti-education: regulated work still requires applicable licenses, qualifications, and professional oversight.

## 6. Human and machine collaboration

Automation and AI are tools that expand human capability; they are not the purpose of the platform and do not replace human authority.

- AI output is a proposal, not an authorization.
- Capabilities do not confer permission.
- Consequential actions require appropriate human approval.
- Project owners retain creative control and control over publication.
- Access must be scoped, logged where appropriate, and revocable.
- Safety-critical, regulated, financial, legal, and other high-impact workflows require safeguards and qualified human oversight.

## 7. Core member experience

A possible YOURS navigation structure includes:
- Home
- Discover
- Connect
- Create / WRIGHT
- Innovation
- Explore
- Marketplace
- Messages
- Notifications
- My Space / Master Room
- Business

The exact navigation can evolve, but it should keep the experience understandable and make creation a first-class part of YOURS.

Core journeys:
1. Create an account and establish a private Home.
2. Customize the Home and arrange Rooms.
3. Create or manage a project in an appropriate Room or WRIGHT environment.
4. Invite collaborators with scoped permissions.
5. Preserve the project and its asset/version lineage in the Registry.
6. Decide what to share and where.
7. Publish selected work to a Master Room, portfolio, business, showcase, or marketplace.
8. Connect with people and organizations around the work.
9. Return to Home and continue creating.

## 8. Shared platform services

The platform should be modular, with documented service boundaries:
- Identity, authentication, account lifecycle, and sessions.
- Home, Room, and environment registry.
- Authorization, privacy, consent, and access revocation.
- Personalization and workspace layouts.
- Project and asset registry, versioning, and lineage.
- Secure storage and media processing.
- WRIGHT orchestration and model/provider adapters.
- 2D/3D rendering and simulation adapters.
- Collaboration, messaging, and notifications.
- Publishing, discovery, commerce, and business services.
- Audit, observability, backup, and continuity.
- Search and analytics with privacy controls.

Potential technologies are implementation choices, not commitments: React/TypeScript, modular APIs, relational data storage, object storage, search, event/audit records, and suitable 3D/creative engines such as Three.js, React Three Fiber, Babylon.js, Blender, Unreal, Unity, or Godot. Select engines by use case; do not force every environment into one renderer or runtime.

## 9. Business model direction

Potential revenue sources include optional premium memberships, advanced WRIGHT subscriptions or usage credits, business memberships, marketplace fees, creator subscriptions, digital products, enterprise licensing, and commercial services.

Core social participation should not require paid AI generation. Pricing must be transparent, and platform participation must not imply guaranteed earnings.

## 10. Privacy, safety, and trust requirements

- Private by default; public only by deliberate action.
- Least-privilege authorization and secure, revocable integrations.
- Use official OAuth/API contracts and permitted embeds; never collect external account passwords or scrape restricted services.
- Keep secrets and refresh tokens out of browser code and source control.
- Do not expose private room registries or project metadata through public profile APIs.
- Preserve auditability for grants, publications, revocations, and consequential changes.
- Respect accessibility, provider terms, age-related requirements, privacy law, and applicable regulation.
- Distinguish prototype, planned, implemented, tested, verified, deployed, and production-qualified states.

## 11. Product status discipline

Every capability must carry an honest status:
- **VISION** — desired future capability.
- **PLANNED** — defined but not implemented.
- **IN DEVELOPMENT** — implementation underway.
- **IMPLEMENTED / UNVERIFIED** — code exists, but acceptance evidence is incomplete.
- **TESTED** — defined tests passed in a stated environment.
- **VERIFIED** — independent or repeatable evidence supports the stated claim.
- **DEPLOYED** — running in a named environment.
- **PRODUCTION-QUALIFIED** — operational, security, privacy, reliability, and release gates have been satisfied.

A room card, placeholder, catalog entry, AI description, or mockup is not proof that its underlying engine exists.

## 12. Build and preservation doctrine

- Inspect before modifying.
- Clone before composition; preserve original sources.
- Keep historical branches and source lineage.
- Build the master baseline on its own branch.
- Reuse existing code only after review of behavior, dependencies, security, and tests.
- Make additive, reversible changes wherever possible.
- Keep YOURS and WRIGHT modular while preserving their integration.
- Never overwrite or delete prior work merely to make the new architecture look clean.
- Record implementation decisions, source provenance, tests, and verification separately.
- Do not claim Lovable or other generated project files have been imported until the actual source export is received and inspected.

## 13. Existing product records incorporated

This master baseline consolidates and extends the existing product-vision and architecture material already present in this repository, including:
- `docs/YOURS_PRODUCT_VISION_README.md`
- `docs/YOURS_ARCHITECTURE_BASELINE.md`
- `docs/YOURS_FOUNDATION_STATUS.md`
- `docs/PRODUCT.md`
- `docs/ATELIER.md`
- `docs/SECURITY.md`
- `docs/COMPLIANCE.md`
- `docs/SPIRE.md`

Those records remain in the repository as historical and technical references. This master document does not silently replace their original contents.

## 14. Guiding statement

**We are building tools that help humanity decide what it wants to become.**

YOURS gives people a place to belong, express themselves, connect, and pursue opportunity. WRIGHT helps them turn imagination into work they can experience, refine, share, and build upon. The platform exists to expand human possibility while preserving human choice, ownership claims, privacy, and authority.
