---
name: web-design-guidelines
description: Use this skill to audit UI code against web interface best practices. Triggered when users ask to "review my UI", "check accessibility", "audit design", "review UX", or "check my site against best practices". Fetches 100+ rules covering accessibility, performance, and UX from the web-interface-guidelines ruleset, then cross-references the user's code and reports findings.
---

Fetch the latest web interface guidelines ruleset:

```
https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md
```

Then audit the user's UI files against every rule in the fetched guidelines.

## Steps

1. Fetch the guidelines from the URL above using WebFetch.
2. If the user provided specific files, read them immediately. Otherwise, ask the user which files to review.
3. Read each target file and cross-reference the code against all rules in the guidelines.
4. Report each violation in `file:line — rule description` format.
5. Group findings by category (accessibility, performance, UX, etc.) if the guidelines define categories.
6. If no violations are found, confirm the files pass all checked rules.

## Output format

```
### Accessibility
- src/components/Button.tsx:14 — Interactive element missing accessible label (aria-label or visible text)

### Performance
- src/pages/index.tsx:32 — Image missing explicit width/height, causes layout shift

### UX
- src/components/Form.tsx:8 — Input field has no associated <label> element
```

Keep findings concise. Do not repeat the rule text verbatim — summarise the issue and point to the exact location.
