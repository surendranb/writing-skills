# Changelog

## 0.7.0 (2026-11-21)

- Added `de-ai` skill: removes the patterns that mark text as AI-written, per
  Wikipedia's "Signs of AI writing" guide — puffery, "serves as" for "is",
  tacked-on "-ing" analysis, negative parallelisms, reflexive triples, vague
  attributions, AI vocabulary, chatbot residue, and formula endings.
- Every other skill's `Verify` checklist now ends with a step to run `de-ai`
  on the draft before delivery.
- Updated skill count to 21 (14 frameworks + 7 voices) across manifests,
  `README.md`, `AGENTS.md`, and `llms.txt` (which still said 14).
- Added `microsoft-style` (Microsoft Writing Style Guide), `blameless-postmortem`
  (Google SRE Book ch. 15 and Workbook ch. 10), `prfaq-amazon` (Amazon Working
  Backwards PR/FAQ), and `brevity-briefing` (the format from Axios's *Smart
  Brevity*; not an Axios product).
- README: PyPI downloads badge, Claude Marketplace badge, and a Claude Code
  install block.

## 0.6.0 (2026-09-02)

- Added `orwells-rules` skill: George Orwell's 6 rules for clear, honest writing
  from his 1946 essay "Politics and the English Language" — eliminate dead
  metaphors and clichés, short Saxon words over long Latinates, ruthless
  cutting of verbal false limbs and operator phrases, active voice by default,
  ban foreign phrases and jargon, and the barbarism override.
- Updated skill count to 16 (9 frameworks + 7 voices) across all manifests
  (`plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`,
  `.codex-plugin/plugin.json`, `gemini-extension.json`, `package.json`,
  `pyproject.toml`, `README.md`, `AGENTS.md`).

## 0.5.1 (2026-08-27)

- Codex manifest (`.codex-plugin/plugin.json`) for native skill discovery
- Gemini extension manifest (`gemini-extension.json`)
- Usage examples table in README
- Manifest descriptions corrected (15 skills; skills-only identity)

## 0.5.0 (2026-08-18)

- Added `scott-adams` skill: Scott Adams' simplicity-is-persuasion method —
  curiosity-hook openers (information gap), ≤15-word single-thought sentences,
  prune intensifiers, actor before action. Source verified against the archived
  2007 post "The Day You Became A Better Writer" (Typepad offline since
  2025-09-30; post preserved on web.archive.org).
- Renamed `scott-adams-writer` → `scott-adams` (folder, frontmatter,
  README/AGENTS lists, marketplace counts: 15 skills, 8 frameworks + 7 voices).
- Deepened references: `gov-uk-style`, `google-dev-docs`, `asd-ste100` gained
  verified `references/REFERENCE.md` files (primary-source depth, load on
  demand) linked from each SKILL.md `## References` section.
- Added `.github/workflows/publish-npm.yml`: npm publish with provenance on
  `v*` tags (NPM_TOKEN secret). PyPI publishing continues via `release.yml`
  (trusted publishing, no token).

## 0.4.0 (2026-08-17)

- The MCP server and registry manifests moved to their own project,
  [writing-skills-mcp](https://github.com/surendranb/writing-skills-mcp).
- The Claude Code plugin manifest no longer configures a server.
- npm and PyPI packages contain `plugin.json` and `skills/` only.

## 0.3.0 – 0.3.5 (2026-08-15)

- Added an MCP server and registry manifests (moved to their own project in
  0.4.0 — see [writing-skills-mcp](https://github.com/surendranb/writing-skills-mcp)).

## 0.2.0 (2026-08-14)

World-class pass: discovery, correctness, and contribution infrastructure.

- **Fixed** two AP Stylebook fidelity errors in `journalism-ap`: percentages now
  use the % symbol with figures (AP adopted it in 2019; the skill taught the
  pre-2019 spelled-out rule), and the never-abbreviated months list is now
  complete (March, April, May, June, July — was missing March and April).
- **Added** `## Verify` checklists to all 7 voice skills — every skill in the
  repo now ends with a mechanical pass/fail gate, not just the frameworks.
- **Added** Claude Code discovery: `.claude-plugin/marketplace.json` +
  `.claude-plugin/plugin.json`. Install with
  `/plugin marketplace add surendranb/writing-skills`.
- **Added** CI validation (`scripts/validate_skills.py` + workflow): frontmatter,
  required sections, transform counts, line caps, manifest version sync, and
  marketplace/skills-folder sync — enforced on every push and PR.
- **Added** PyPI release workflow (trusted publishing, no tokens).
- **Added** AGENTS.md (agent-facing repo contract), CONTRIBUTING.md, and
  `template/SKILL.md`.
- **Changed** README: per-harness install matrix.

## 0.1.1 (2026-08)

Initial published state: 14 skills (7 frameworks, 7 voices), Agent Plugins 1.0
manifest, npm package.
