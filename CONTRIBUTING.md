# Contributing

This repository pairs visual notes with source-backed Markdown. Start with the [dashboard](README.md) to find the relevant topic.

## Document a change

1. Pick the closest topic and extend the existing material there. Use lowercase kebab-case for new topic paths.
2. Use the [topic template](templates/topic-template.md) and the approved nine-section structure. Keep claims traceable to existing material or a verified primary source. Mark unresolved claims and missing work with `TODO`.
3. Preserve original PNG bytes. Put topic-specific visuals in the topic's `images/` directory, give them descriptive alt text, and use relative paths such as `images/overview.png`. Record and compare SHA-256 hashes if a visual is moved.
4. Use the [reference template](templates/reference-template.md) for new source records. Keep original citations separate from sources added during research. Record the publisher, revision or version when available, and the date checked. Prefer official standards, vendor documentation, and primary research.
5. Use the [lab template](templates/lab-template.md) for defensive exercises. State the authorized environment, expected evidence, validation, and cleanup. For buffer overflows, focus on prevention, compiler protections, and verifying mitigations.

## Review checklist

- Preview the Markdown on GitHub or in a compatible renderer and check relative links and image embeds.
- Check that topic names and file paths match exactly, including case.
- Confirm that citations support the claims they accompany and that original visuals remain intact.
- Summarize the change, verification performed, and any remaining TODOs for the reviewer.
