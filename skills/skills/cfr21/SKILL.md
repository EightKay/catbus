
---
name: cfr21
version: 0.1.0
description: FDA regulatory research using the eCFR API.
---

# CATBus-CFR21

## Purpose

Provide AI agents with source-grounded access to
Title 21 of the Code of Federal Regulations.

## Capabilities

- Search Title 21 by keyword.
- Retrieve specific regulatory sections.
- Return structured JSON results.
- Preserve regulatory currency dates.
- Provide direct government source links.

## Commands

Search:

python3 skills/cfr21/cfr21.py search "food labeling"

Retrieve:

python3 skills/cfr21/cfr21.py get 101.9

## Agent Requirements

1. Retrieve regulatory text before making claims
   concerning specific regulatory requirements.

2. Cite the applicable CFR section.

3. Identify the regulatory currency date.

4. Distinguish regulatory text from interpretation.

5. Never fabricate regulatory citations.

6. Do not treat search excerpts as complete
   regulatory provisions.

7. Disclose unsuccessful retrieval attempts.

8. Distinguish binding regulations from
   nonbinding FDA guidance.

9. Do not represent research output as a
   definitive legal opinion.

10. Preserve source URLs for human verification.

## Authority

This skill is read-only and does not authorize
agents to make regulatory submissions or binding
compliance determinations.
