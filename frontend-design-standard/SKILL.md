---
name: frontend-design-standard
description: Automatically use for any frontend design or implementation work, including websites, web apps, landing pages, dashboards, admin panels, ecommerce, booking flows, responsive interfaces, UI components, visual redesigns, and frontend UX reviews. Trigger whenever the task creates, edits, reviews, or materially changes a user-facing web interface, even if the user does not mention design or this skill. Do not trigger for backend-only work, APIs, database migrations, scripts, or purely visual assets with no interface.
---

# Frontend Design Standard

## Purpose

Make professional, distinctive, usable frontend design the default for this user's projects. Apply this skill proactively; the user must not need to request it by name.

## Mandatory start-of-task behaviour

1. Inspect the repository, framework, existing screens, design tokens, components, routes, and relevant project instructions before changing anything.
2. Identify the actual user, business purpose, primary action, content hierarchy, and device context from the brief and existing project. Ask one concise question only if a decision is genuinely blocking.
3. Preserve established product decisions, working behaviour, integrations, data contracts, accessibility, and visual identity unless the user explicitly requests a change.
4. If the official Taste Skill plugin is installed, invoke/use its `taste-skill:design-taste-frontend` skill for applicable work. If the installed skill's actual name differs, inspect the available plugin/skill list and use the verified name. Never claim it was invoked if unavailable.
5. If Taste Skill is not installed, continue with this standard; do not block work or pretend the external skill is present.

## Design direction

- Choose a clear, project-appropriate art direction before coding. Avoid generic AI landing-page patterns and arbitrary visual decoration.
- Create or extend a coherent design system: colour roles, typography scale, spacing, grid, radii, elevation, borders, states, and responsive breakpoints.
- Use purposeful composition, strong hierarchy, deliberate whitespace, readable line lengths, consistent alignment, and clear calls to action.
- Use genuine, relevant photography, product imagery, and brand icons where appropriate. Prefer project-provided assets and verifiable sources. Do not present stock imagery as the customer's own premises, staff, products, or work.
- Do not invent testimonials, ratings, customer logos, prices, addresses, opening hours, certifications, product capabilities, or business claims. Use clearly marked placeholders only when necessary.
- Use animation and micro-interactions sparingly to clarify state or add polish. Respect reduced-motion preferences.
- Keep effects appropriate to the product. Avoid unnecessary WebGL, heavy animation, or large assets, especially on mobile.
- Make mobile a first-class layout, not a squeezed desktop page.

## Implementation

- Work in the project's existing framework and conventions. Do not rewrite the stack merely to satisfy a design preference.
- Prefer reusable, accessible components and semantic HTML.
- Implement real interaction states: hover, focus, active, disabled, loading, success, empty, and error where relevant.
- Ensure forms have labels, validation, useful errors, and keyboard support.
- Maintain contrast, visible focus, sensible heading order, alt text, and touch target sizes.
- Avoid horizontal overflow, layout shifts, broken images, dead controls, and placeholder links.
- Preserve backend integrations and real data flows. Never replace working functionality with static mock UI without explicit approval.

## Verification gate

Before calling frontend work complete:

1. Run the project's available lint, typecheck, build, and relevant tests.
2. Start/serve the app and inspect it in a real browser when browser tooling is available.
3. Check at minimum desktop and narrow mobile widths (include approximately 390px); also check intermediate/tablet widths when relevant.
4. Inspect console errors, failed network requests, overflow, image loading, typography, spacing, alignment, contrast, and interactive states.
5. Exercise the primary user journey and important forms/buttons.
6. Fix all material defects found. If a check cannot be run, state exactly what was not verified and why.
7. Do not claim screenshots, browser tests, accessibility checks, or build checks passed unless they were actually performed.

## Scope and restraint

This skill is a default quality standard, not permission to expand scope. Keep changes focused on the requested outcome. Do not deploy, migrate production data, spend money, add paid services, change prices, or merge pull requests without the user's explicit approval. Prefer free/open-source tooling and existing project infrastructure.

## Completion report

Summarize the implemented UI, design decisions, files changed, checks actually run, remaining issues, and any approval needed.