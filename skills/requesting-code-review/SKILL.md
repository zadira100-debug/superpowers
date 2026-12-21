---
name: requesting-code-review
description: Use when an independent review would help assess changes against requirements, especially for consequential, complex, or integration-bound work.
---

# Requesting Code Review

## When review helps

Consider an independent review when changes are broad, high risk, security-sensitive, difficult to verify, or about to be integrated into a shared destination. Follow project guidance and the user's preference. A review is optional when unavailable or disproportionate to a small, clear change.

## Choose a review method

First check whether a suitable reviewer tool is available and authorized. If so, provide a focused description of the change, requirements, and exact files or revision range. Do not promise isolated context or a model capability unless the tool guarantees it.

If no independent reviewer is available, review the relevant diff yourself as a separate pass when useful. Be clear about the limits of self-review.

## Prepare useful context

Include:

- What changed and why
- Requirements or approved design to compare against
- The relevant file list or exact base and head revisions, if using Git
- Areas where mistakes would have the greatest impact

Avoid sending unrelated conversation history or sensitive data. Use the reviewer's expected format when one exists.

## Act on feedback

Evaluate each finding against the code and requirements. Fix substantiated issues within scope, explain reasoned disagreements, and ask the user when feedback implies a material scope or behavior change. Choose verification proportionate to each fix and report what was actually checked.

Do not apply severity labels unless the project or reviewer format uses them. Do not claim review occurred if no reviewer inspected the work.
