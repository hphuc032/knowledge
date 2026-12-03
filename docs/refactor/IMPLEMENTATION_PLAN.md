# Implementation plan

Phase 0 is the approval boundary. The [audit](REPOSITORY_AUDIT.md) establishes the baseline and the [migration map](MIGRATION_MAP.md) proposes a destination for every existing file. Phases 1–4 are pending explicit approval.

## Phase 1 — Move the tracked assets

1. Recheck Git status and the commit baseline. Use a clean checkout on a separate refactor branch based on the verified commit, keeping the existing local worktree and its untracked files intact.
2. Bring the Phase 0 reports into the refactor checkout. Check that the destination directories and files do not collide with existing content.
3. Create the approved topic paths and use `git mv` for each tracked PNG. Verify all ten SHA-256 values and confirm that Git detects the original-to-new paths as byte-identical renames.
4. Repair the README's existing image links and illustrative tree in the same migration so the intermediate layout remains navigable. If the owner approves inclusion and redistribution of the PDF, copy it to its proposed path and check its SHA-256 against the audit baseline.

## Phase 2 — Build the documentation

1. Turn the root README into the GitHub dashboard with the introduction, purpose, category and topic navigation, learning paths, visual notes, contribution guidance, structure and roadmap. Preserve the bilingual introduction and carry over the original topic coverage and learning sequence.
2. Add a topic README per migrated topic. Use the nine requested sections and embed each original visual note with a relative link. Mark unsupported or missing material as TODO. Keep any buffer-overflow additions focused on defensive concepts and mitigations.
3. Add `references.md` where useful. Separate existing citations, if found in the material, from newly researched references. Verify each new link against authoritative sources such as NIST, OWASP, MITRE ATT&CK, CIS or relevant vendor documentation.
4. Add `CONTRIBUTING.md` and the topic, lab and reference templates. Include a `LICENSE` once the owner approves the terms and confirms scope. Maintain GitHub-native Markdown and add directories when they have content.

## Phase 3 — Connect learning paths

Create the SOC Analyst, Penetration Testing and Cloud Security paths with the requested subjects in prerequisite order. Link documented topics using relative paths. Mark outstanding subjects and labs with plain-text TODOs so unfinished topics produce no broken links. Connect the optional networking note if approved.

## Phase 4 — Verify and hand off

1. Compare every migrated PNG's SHA-256 with the audit baseline and verify the expected source-to-destination relationships in Git. Check the PDF if it was added.
2. Validate Markdown and check relative targets, fragments, image embeds, case-sensitive paths and naming. Check for duplicate assets and unintended edits. Review the Git diff for any knowledge that was dropped from the original README or visual notes.
3. Create `docs/refactor/QA_REPORT.md` with the final tree, moved and created files, asset verification, link-check results, documentation status and outstanding TODOs. Leave changes for review without committing or pushing.

Phase 1 requires explicit approval. The PDF and license can remain pending while the approved migration proceeds.
