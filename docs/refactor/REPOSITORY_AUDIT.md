# Repository audit

Phase 0 · 3 December 2026 · `hphuc032/knowledge`

## Scope and baseline

The local checkout is on `main` at `9171c55de7c22f42b7355b289a05dd423cc7fd76`, tracking the locally recorded `origin/main`. The configured remote is `https://github.com/hphuc032/knowledge.git`. The audit used the local working tree, index and committed tree. It did not fetch live remote state.

Before these reports were added, the worktree had ten unstaged deletions and eleven untracked files, with no staged changes. Each deleted PNG has a byte-for-byte counterpart under `Information-Sec-Base/`, verified by comparing the raw local Git blob ID with the blob ID at the tracked path in `HEAD`. The eleventh untracked file is a handwritten networking review PDF.

## Working tree before the audit reports

```text
knowledge/
├── README.md
├── Information-Sec-Base/
│   ├── IDS.png
│   ├── firewall&IDS.png
│   ├── symmetric_encryption.png
│   ├── access_control/access_control.png
│   ├── asymmetric_encryption/asymmetric_encryption.png
│   ├── authentication/authentication.png
│   ├── buffer_overflow/buffer.png
│   ├── database_sec/database_sec.png
│   ├── os_security/os_security.png
│   └── taxonomy_of_malware/taxonomy_of_malware.png
└── Networking-Base/
    └── On_tap_Mang_may_tinh_Bai_1_Review_viet_tay.pdf
```

`README.md` was the only Markdown file in both the initial worktree and `HEAD`. The committed tree also contains the same ten PNGs at the historical paths listed in the [migration map](MIGRATION_MAP.md). There was no existing license, contribution guide, learning path, template, or topic reference file. The README has a bilingual introduction, topic index and informal learning sequence. It cites no external sources.

## Asset inventory

Every PNG was confirmed by its file signature and IHDR header. Dimensions are width × height in pixels. SHA-256 values are for the inspected working-tree files, each of which matched its committed counterpart by Git blob ID.

| File relative to Information-Sec-Base/ | Dimensions | Bytes | SHA-256 |
| --- | ---: | ---: | --- |
| `IDS.png` | 1086 × 1448 | 2,408,553 | `7c81dcf5dea2e7f17ce190001dbb93bbc838d7de61e5d349fadc37b193963c38` |
| `access_control/access_control.png` | 1024 × 1536 | 2,224,313 | `347cc107ffc66ed2d768617432ae215e931614151bc9ef7b951faa63cfc3a01e` |
| `asymmetric_encryption/asymmetric_encryption.png` | 1122 × 1402 | 2,417,482 | `b9230823955018c128e840039813b798d2c02b9b5f13e124155561843b07436c` |
| `authentication/authentication.png` | 1055 × 1491 | 2,417,142 | `fa15fc2d97a149d87f108aeb99095d0ff36675ccd5ef6db0f5c6f971d7d243e1` |
| `buffer_overflow/buffer.png` | 1536 × 1024 | 2,270,944 | `0d7346c4ee6f9c88db4d85cea333986aca566e4d90ec8056ae7495aa3776adc1` |
| `database_sec/database_sec.png` | 1086 × 1448 | 1,804,739 | `05f44de6e34c5f302af5252036543d43676502d886c9fc0af41fe0a45d9d1651` |
| `firewall&IDS.png` | 1055 × 1491 | 2,035,834 | `45fc19c34e82c59457c59332495fea7c8546a658d1ded3151f932e3ec870be8c` |
| `os_security/os_security.png` | 1175 × 1339 | 2,046,909 | `54021ff0fa4abb5e4c9c0ee0c6225dc9091ba996256ec9e19c4e5a5c8b450ab1` |
| `symmetric_encryption.png` | 1122 × 1402 | 2,200,197 | `65bedf2860b51dddec1609d416a9eb56859afce264b880998525f6ea0a8ed00b` |
| `taxonomy_of_malware/taxonomy_of_malware.png` | 1055 × 1491 | 2,178,123 | `12397f6972f7f255643d5959e965c39c8cd284d65b23e8f591e3061f2d153ed5` |

The PDF is `Networking-Base/On_tap_Mang_may_tinh_Bai_1_Review_viet_tay.pdf`. Its header identifies PDF 1.3, it is 14,077,620 bytes, and its SHA-256 is `88e83400a3572b85883483514c42e9d9a9530138792497e28cd1ae3deceea5d1`. The audit verified its format and fingerprint. Ownership, redistribution status and contents still need review before tracking this local file.

No repeated asset basenames or exact duplicate files were found among the working-tree assets. The matches across Git and the worktree represent the same collection at different paths. Hashing checks byte equality. It does not evaluate near-duplicates or overlapping subject matter.

## Link check

Ten relative file links were found in the original README. All ten point to paths present in `HEAD`. All ten fail against the worktree because the PNGs currently live under `Information-Sec-Base/`. The README's illustrative tree also shows committed paths. The dashboard migration should point readers to the new topic pages, which will link to their own visual notes.

## Risks and decisions

| Issue | Handling |
| --- | --- |
| Existing local rearrangement | Preserve it and use a clean checkout on a separate branch after approval. Confirm the Git baseline before moving tracked assets. |
| Untracked networking PDF | Give it a proposed home as a topic-specific visual note. Confirm it belongs in the repository and may be shared before adding it. |
| Missing license | Record the choice as pending. Add a license once the owner selects terms and confirms the materials can be distributed under them. |
| Images are the principal source | Retain original bytes. Label gaps as TODO and verify primary sources before adding technical text. |

See the [complete migration map](MIGRATION_MAP.md) and [implementation plan](IMPLEMENTATION_PLAN.md).
