# Frontend Design Standard

A reusable Claude Code skill that makes professional frontend design and verification the default.

## Automatic activation

Claude Code discovers skills from its configured skill directories and uses each skill's frontmatter `description` to decide when it is relevant. The description for `frontend-design-standard` explicitly covers frontend creation, editing, redesign, and review tasks, so Claude should activate it without a slash-command request.

Install globally for the current Claude Code user:

```bash
npx skills add klonz484/claude-skills --skill frontend-design-standard -g
```

Or install it into one project:

```bash
npx skills add klonz484/claude-skills --skill frontend-design-standard
```

Restart/reload Claude Code if the skill was installed while a session was already open. Confirm discovery by asking Claude to inspect its available skills, then give it a small frontend task without mentioning the skill.

## Taste Skill upstream

This skill is a companion standard, not a copy or fork of Taste Skill. Install the official Taste Skill separately using the current official instructions:

```
/plugin marketplace add Leonxlnx/taste-skill
/plugin install taste-skill@taste-skill
```

Official source: https://github.com/Leonxlnx/taste-skill

When installed, this companion skill tells Claude to use Taste Skill for relevant frontend work, while retaining independent quality, project-preservation, and verification requirements. The official Taste Skill's own README currently documents Node.js 22+ and Chrome/Edge/Chromium requirements for its browser-check scripts; verify the current upstream instructions before using those scripts.

## Scope

- Automatically relevant to websites, web apps, dashboards, ecommerce, booking flows, responsive UI, component work, redesigns, and frontend UX reviews.
- Not intended for backend-only changes, database migrations, APIs, or unrelated scripting.
- Preserves existing frameworks, functionality, product decisions, and project conventions.
- Requires honest reporting of tests and browser checks; no invented verification.

## Attribution and licence

This companion skill is original documentation and workflow guidance. It references and recommends the separately maintained Taste Skill project; it does not redistribute Taste Skill source code or assets.

Taste Skill: https://github.com/Leonxlnx/taste-skill  
Taste Skill licence: MIT (see the upstream repository's LICENSE file).

This repository's existing licence and terms continue to govern this companion skill.
