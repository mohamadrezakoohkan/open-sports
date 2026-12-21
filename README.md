# Open Sports — product documentation

A complete current product specification for an open-source sports matchmaking PWA.
**Open Sports is a working name derived from the repository, not recovered branding.**
This package documents the product; it contains no application implementation.

The owner resolved the product choices and delegated remaining small defaults.
**Historical coverage remains partial:** five original user turns were retrieved,
but four assistant reply bodies and earlier conversation history were unavailable.
Current decisions do not recover that missing history. See [source coverage](docs/sources/recovery-status.md).

## Long-term vision — the human fatigue economy

> **How can we continuously reduce the cost of delivering a valuable physical experience without reducing its quality?**

**Proposal — owner-defined concept, 21 December 2026.** This is a long-term vision for Open Sports, not a change to the free matchmaking MVP described below.

### 1. First principles

Humans need movement, physical exertion, rest and recovery. Sports and wellness facilities are ways to satisfy those recurring needs. Open Sports explores the economics of that cycle: earning revenue by making enjoyable physical activity and recovery more accessible, efficient and affordable.

```mermaid
flowchart LR
    A["Movement & sport"] --> B["Physical exertion"]
    B --> C["Rest & recovery"]
    C --> A
```

The goal is not to maximize exhaustion. It is to create value from voluntary, healthy activity and recovery.

### 2. Digital platform

A single place to discover, access, book and manage physical activity and recovery services:

| Activity | Experience |
|---|---|
| Padel | Play on outdoor or covered courts |
| Fitness | Train in gyms |
| Squash | Discover and access squash facilities |
| Spa & recovery | Access relaxation and recovery services, including a proposed men's spa |

The existing open-source matchmaking PWA is the starting point. Booking and broader service management belong to this long-term concept; they are not currently in the MVP.

### 3. Physical pilot

Acquire land in one city where the founder understands the local regulatory environment. Develop a pilot facility with both open-air and underground experiences.

![Conceptual architecture: outdoor padel, covered padel, food facilities and health-testing labs above ground; indoor fitness and an aquarium spa below ground](docs/assets/physical-pilot-food-health-labs.svg)

| Space | Design intent |
|---|---|
| Outdoor padel | Open-air courts |
| Covered padel | Sheltered courts for an alternative playing environment |
| Food & health-testing labs | A dedicated food area and health-testing laboratories; the exact food offering, test menu and operating model remain open |
| Underground indoor gym | An intentionally subterranean training environment |
| Underground spa | A recovery space featuring an aquarium; architecture, lighting and materials emphasize the feeling of being underground rather than disguising it |

An underground gym in La Moraleja, Madrid, is the architectural reference mentioned by the founder. Its exact name has not yet been verified.

The diagram is an original conceptual illustration, not a site plan, an engineering drawing or a depiction of the reference gym. Squash is part of the digital service vision; it has not yet been specified for the physical pilot.

### 4. Economic logic

```mermaid
flowchart TD
    A["Lower cost of delivering the experience"] --> B["More affordable and accessible services"]
    B --> C["Potential for higher demand"]
    C --> D["Better utilization and operating efficiency"]
    D --> E["Potential for profitability and scale"]
    D -.-> A
```

The business hypothesis is that lowering the cost per quality experience can attract more demand, improve utilization and create a repeatable, scalable model. Each link in the cycle needs to be tested; savings, demand and profitability are not guaranteed.

### 5. What remains open

- The pilot city, site and exact architectural reference.
- Land, construction, operations, regulatory feasibility and investment requirements, including those for food service and health-testing labs.
- Pricing, unit economics and how demand will be validated.
- When and whether booking, facilities and paid services enter the product roadmap.

**Source:** The founder's concept conversation on 21 December 2026, covering the digital sports platform, the economics of human exertion, a one-city physical pilot and its architectural program, including the subsequent instruction to replace the outdoor gym with food and health-testing labs. The economic diagram is a structured interpretation of the founder's idea, not a measured result.

---

## Read first

- [How to read all the documentation](docs/reading-guide.md)
- [Vision, users and principles](docs/product/vision-and-principles.md)
- [MVP scope](docs/product/mvp.md) and [requirements with acceptance criteria](docs/product/requirements.md)
- [Contact publication/privacy](docs/product/communication-and-privacy.md)
- [Journeys](docs/product/journeys.md) and [UX](docs/product/ux.md)
- [Decision history](docs/decisions/decision-log.md) and [selected derived defaults](docs/decisions/derived-defaults.md)
- [Domain model](docs/architecture/domain-model.md), [architecture](docs/architecture/technical-overview.md), [quality/security](docs/architecture/security-and-nonfunctional.md)
- [Resolved questions and deliberate deferrals](docs/planning/open-questions.md), [roadmap](docs/planning/roadmap.md)
- [Validation](docs/validation/validation-report.md), [traceability](docs/validation/traceability.md), [delivery](docs/delivery.md)
- [Complete document index](docs/README.md)

## Current product baseline

| Area | Behavior |
|---|---|
| Scope | Free public-match PWA; any sport; all cities in Spain, the UK and the Netherlands as pilot focus; other countries allowed |
| Accounts | Email/password, no email verification; email password reset |
| Public profile | Display name, per-sport skill, contextual roles, upcoming matches; no avatar or past-match list |
| Discovery | Map/distance, city, sport, date, skill, available places; soonest-start sort |
| Location | Public exact map pin plus venue/address/city; optional device origin or manual city/pin for distance |
| Joining | Signed-in, eligible, instant; no host approval; overlapping matches allowed without checks |
| Skill/places | Beginner/Intermediate/Advanced; host range or Any level; general and custom-role places can mix |
| Skill edits | Missing skill allowed for Any level; changing skill does not remove existing participation |
| Host | May organize without playing; playing host uses a place and ordinary eligibility |
| Deadline | One join/reconfirm deadline no later than start; leaving allowed anytime while participation is active |
| Role switch | Available before cutoff, capacity-safe; failure preserves the old place |
| Material edits | Before start, time/location edits release all places and require competitive reconfirmation by a new future deadline |
| Other edits | Capacity/role/skill-rule edits preserve every current player or require explicit removal first |
| Host controls | Edit, cancel, remove with reason; reason private to host/removed player; rejoin excluded until host lifts it; no transfer |
| Completion | Required start/end; time/location locked at start; auto-complete at end; terminal URLs show state only |
| Contacts | Owner-selected phone/email/WhatsApp/Telegram public on profiles and active match pages, including anonymous pre-join access; format checks only |
| Communication | External participant chat; in-app-only service notification list |
| Support | External GitHub Issues; no in-app reports, moderation or personal blocking |
| Deletion/retention | Immediate personal-data deletion; withdraw/cancel all unfinished matches; terminal details/notices expire after 30 days; backups within 30 days |
| Language/time | English/Spanish/Dutch; match-local time with explicit zone |
| PWA/quality | Installable, online-only match data/actions; offline screen; latest two stable Chrome/Safari/Firefox/Edge; responsive; WCAG 2.2 AA target |
| Age-related scope | No age restrictions, declaration, age fields/filters or age-related messaging |
| License/architecture | AGPL-3.0-only for code/docs; Supabase backend selected in DEC-061; remaining stack/operations choices open |

Private games, waitlists, recurring games, ratings, payments and venue booking are
deferred. Native chat, avatars, past-match lists and the other exclusions above are
outside MVP. The canonical [requirements](docs/product/requirements.md) include
testable behavior and edge cases.

## Evidence labels

**Confirmed** means an explicit user choice. **Proposal** means an unselected idea.
**Rejected** records an exclusion or incompatible option, with its scope.
**Open** identifies missing evidence or a deliberately unresolved implementation
choice. **Derived recommendation** marks new reasoning; defaults selected under
DEC-060 form the current baseline while retaining that label. Future ideas are
not silently adopted. See [CONTRIBUTING](CONTRIBUTING.md).

Former private contact grants, a leave cutoff, public past history, and proposed
moderation/verification features remain in history, not current requirements.

## Structure and maintenance

```text
README.md, AGENTS.md, CONTRIBUTING.md, CHANGELOG.md, LICENSE, LICENSE-STATUS.md
docs/
  product/       vision, MVP, requirements, journeys, communication/privacy, UX
  decisions/     decision log, selected defaults, template, superseded history
  sources/       exact conversation evidence, recovery limits, external references
  architecture/  domain model, Supabase backend mapping, quality/security
  planning/      resolved questions, deliberate deferrals, roadmap/future ideas
  validation/    scenarios, traceability, documentation and instruction reviews
  delivery.md
scripts/check_docs.py
.github/PULL_REQUEST_TEMPLATE.md
```

Read [AGENTS.md](AGENTS.md) before changes; run:

```sh
python3 scripts/check_docs.py
```

The checker validates files, local links/anchors, identifiers, acceptance sections
and traceability. Product acceptance scenarios are **Not run**: no app exists here.
It does not prove historical completeness, external-link health or legal compliance.

## Repository delivery

The [destination repository](https://github.com/mohamadrezakoohkan/open-sports) now
has `main`, including the reading guide. The Supabase selection update uses
`codex/select-supabase-mvp` and targets `main` through a PR. Earlier empty-repository
observations and archive/bundle delivery remain historical. See
[delivery status](docs/delivery.md) and the
[open hosting/retention and email gates](docs/planning/open-questions.md#q-019).
No application or provider resources have been created.

Licensed [AGPL-3.0-only](LICENSE); [license details](LICENSE-STATUS.md).
