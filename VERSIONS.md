# Versions

## v1.2.0 — Email Copywriting: 10 Patterns from 1,200+ Campaigns

Updated `email-copywriting` with findings from an AI-agent analysis of 1,200+ campaigns and 8M+ sends across multiple markets.

New guidance:
- Subject lines: 6 words or fewer (every top-open-rate email met this)
- The "without / even if" hook framework: [Outcome] + without/even if + [Sacrifice]
- Opening hook must deliver or promise the core outcome in the first sentence, with market-specific specificity (dollar figures for income markets, transformation metrics for skill markets)
- Sacred differentiator: define your unique mechanism before writing, use it in every email
- Kill the #1 objection in every send (present in 90%+ of winners)
- Story-driven emails beat tactical ones on click-through by 2-3x
- Testimonials need measurable outcomes (30-50% higher click-through than emotional ones)
- Fear-of-inaction framing converts better than promise of gain
- Email-to-landing-page congruence (conversion can double from alignment alone)
- No aspirational CTAs; paid-offer CTAs follow price + action + specificity

Also adds a new scenario on differentiating me-too email copy.

## v1.1.0 — Deliverability Skill Consolidation

- Merged `deliverability-audit` and `deliverability-guide` into `email-deliverability-expert-skill`, which now has two modes: audit (proactive setup review with severity-ranked findings) and diagnose & fix (the SendPost Way)
- Removed the standalone `deliverability-audit` and `deliverability-guide` skills
- Updated README, CLAUDE.md, AGENTS.md, and marketplace.json to match
- Skill count is now 13

## v1.0.1 — Marketplace & Layout Fix

- Added `.claude-plugin/marketplace.json` for `/plugin marketplace add` support
- Flattened `infrastructure/deliverability-audit` to `deliverability-audit` for consistent skill layout
- Updated all references across README, CLAUDE.md, AGENTS.md
- Fixed VERSIONS.md reference from nonexistent `manifest.json` to `marketplace.json`
- Removed orphaned `skills/infrastructure/` directory

## v1.0.0 — Initial Release

15 email marketing skills covering deliverability, compliance, campaign strategy, copywriting, automation, analytics, and ESP operations.

### Skills

- `ab-testing` — Email A/B testing
- `api-campaign-builder` — SendX API campaign management
- `campaign-strategy` — Campaign type selection
- `compliance-navigator` — Email privacy law compliance
- `deliverability-guide` — Authentication, reputation, inbox placement
- `email-analytics` — Metric interpretation and actions
- `email-copywriting` — Subject lines, preview text, body copy
- `email-deliverability-expert-skill` — Advanced deliverability diagnosis
- `esp-hardbounce-unlock` — Hard bounce unlock evaluation
- `esp-malicious-behavior` — Malicious sender investigation
- `industry-playbooks` — Vertical-specific email strategies
- `deliverability-audit` — Full deliverability audit
- `list-growth-engine` — List building
- `smart-segmentation` — List segmentation and targeting
- `workflow-automation` — Automated email sequences

### Repo files

- `CLAUDE.md` — Claude Code project context
- `AGENTS.md` — Codex/Cursor/Windsurf context
- `.claude-plugin/marketplace.json` — Plugin marketplace support
- `CONTRIBUTING.md` — Contribution guidelines
- `SKILL_TEMPLATE.md` — Template for new skills
- `validate-skills.sh` — Frontmatter validation script
