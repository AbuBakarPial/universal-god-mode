# Changelog

All notable changes to Universal God Mode. Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

---

## [v4.0.0] — Honest, lean, cross-platform rewrite

The previous versions (v2026.x) contained fabricated model context numbers and a "v2026.13" version tag that didn't match anything in the public repo. v4.0 is a clean rewrite focused on **what actually works** and **what can be honestly claimed**.

### Changed
- **20 laws → 10 laws.** The original 20 had overlap (Law 7 banned filler phrases, Law 13 banned filler *structure* — both are now folded into Law 4 "No filler" + Output discipline in the protocols). New 10 laws are sharper, non-overlapping, and easier for the model to actually follow mid-conversation.
- **40 commands → 12 commands.** The previous 40 had aliases, near-duplicates, and commands the model would forget by message 5. The new 12 are the ones that actually get used and remembered.
- **Removed fabricated model context numbers.** Previous versions claimed specific context sizes (e.g. "GPT-5.5 1M," "DeepSeek V4 1M," "Kimi K2.6 256K") that weren't backed by anything verifiable and violated the file's own anti-hallucination law. Replaced with honest, conditional language ("check current docs for exact numbers").
- **Removed fictional version tag** "v2026.13." Replaced with honest semver (v4.0.0).
- **Renamed files for clarity** — kept the platform-specific files; tightened the condensed versions to match the master.
- **`SKILL.md` is now a proper Claude Skill** with correct YAML frontmatter (`name`, `description`, `version`, `license`).

### Added
- **Honest scope section** in the README — explicit list of what God Mode does and doesn't do (no "world-class expert" claims, no hidden-capability claims, no jailbreak claim).
- **Verify-it-works check** in every platform file — `List every slash command and what it does.` is the canonical activation test.
- **Claude Code note** in `SKILL.md` — `gm:` prefix for commands that collide with host commands (`/plan`, `/reset`, `/verify`).

### Removed
- Marketing-heavy badge stacking in the README (kept the ones that are honest).
- "40 commands" / "20 laws" boast — these were bloat, not features.
- Fictional platform context table.

### Result
Every claim in the file is now something a careful reader can verify. Every rule does work the model can actually do. Every command is one a user is likely to type in a real session.

---

## [v3.x / "v2026.x"] — Previous generations (deprecated)

Earlier versions of this project had: 20 laws, 40 commands, fictional "v2026.13" version, fabricated model context numbers, and heavy marketing. Some of the structural ideas (3 Presumptions, Precedence rules, Injection defense) carried forward — those genuinely work. The bloat and the fabricated specifics didn't, and they were cut in v4.0.

If you have an older version installed in a Project or custom instructions, replace it with the v4.0 condensed version for the relevant platform.

---

*v4.0.0 — every line earns its place. Every claim is honest. No more, no less.*
