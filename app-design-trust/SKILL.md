---
name: app-design-trust
description: Improve a consumer app’s visual credibility and native feel with a small enforceable design system. Use whenever someone asks to fix app design, reduce vibe-coded appearance, improve trust or conversion, define design tokens, polish onboarding or paywalls, or review an iOS app interface.
---

# App design as a trust system

Users make a visual trust judgment before the product can explain itself. Fix consistency and native behavior before adding decoration.

## Set the system once

Create a `design.md` or equivalent source of truth containing:

- one font family and two weights;
- a 4px or 8px spacing scale;
- semantic colors for background, surface, border, primary text, secondary text, brand, brand-hover, and destructive states;
- one border-radius family;
- one icon set;
- a small shadow scale;
- animation and interaction rules;
- accessibility requirements and platform conventions.

Reference tokens everywhere. Do not hardcode component-level hex values or arbitrary spacing.

## Remove cheap tells

Audit for:

- default purple-to-blue gradients and generic hero layouts;
- inconsistent spacing, radii, icons, shadows, and typography;
- dead buttons and missing pressed, hover, loading, error, and disabled states;
- feature tours that delay the magic moment;
- screenshots that describe features instead of outcomes.

## Restore native feel

For iOS, check continuous corner curves where supported, meaningful haptics, tabular numerals for changing statistics, safe areas, native navigation, sheet-style secondary screens, no more than five primary tabs, and 44pt minimum tap targets. Follow the current platform guidance rather than freezing a historical visual style.

## Polish by revenue impact

1. App icon and first screenshots.
2. Onboarding and paywall.
3. First ten seconds inside the app.
4. Core product flow.
5. Settings and low-traffic surfaces.

Study strong apps in the same category before generating screens. Use their interaction patterns as references, not as permission to copy branding or assets. Generate tokens with a theme tool if helpful, then enforce the resulting system in code and review it weekly.

## 24-hour audit

1. Capture the first-run flow and paywall.
2. Mark every font, spacing, color, radius, icon, shadow, and interaction inconsistency.
3. Fix the shared token or component, not each symptom.
4. Recheck screenshots, onboarding, paywall, and first-use flow.
5. Ship; do not turn design tokens into a week-long hiding place.

## Output format

Return:

- design-system decisions;
- inconsistency checklist;
- native-feel checklist;
- funnel-priority fixes;
- weekly audit procedure.

## Source note

Synthesized from Tweet 2, with funnel prioritization from Tweets 1, 4, and 7. See `../references/source-map.md`.
