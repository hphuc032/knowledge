# Proposed migration map

The target paths are relative to the repository root. In the current worktree, each of the ten historical PNG paths below has a byte-identical copy under `Information-Sec-Base/<historical path>`. Phase 1 should use the historical paths in a clean checkout as the inputs to `git mv`. These are proposed destinations.

| Historical path or current-only source | Proposed destination | Disposition |
| --- | --- | --- |
| `README.md` | `README.md` | Keep the path. Redesign the dashboard in Phase 2 and carry over the existing purpose and navigation. |
| `access_control/access_control.png` | `topics/01-security-fundamentals/access-control/images/overview.png` | Move unchanged |
| `authentication/authentication.png` | `topics/01-security-fundamentals/authentication/images/overview.png` | Move unchanged |
| `symmetric_encryption.png` | `topics/02-cryptography/symmetric-encryption/images/overview.png` | Move unchanged |
| `asymmetric_encryption/asymmetric_encryption.png` | `topics/02-cryptography/asymmetric-encryption/images/overview.png` | Move unchanged |
| `firewall&IDS.png` | `topics/03-network-security/firewall-ids/images/overview.png` | Move unchanged |
| `IDS.png` | `topics/03-network-security/intrusion-detection/images/overview.png` | Move unchanged |
| `os_security/os_security.png` | `topics/04-system-security/operating-system-security/images/overview.png` | Move unchanged |
| `database_sec/database_sec.png` | `topics/04-system-security/database-security/images/overview.png` | Move unchanged |
| `buffer_overflow/buffer.png` | `topics/05-exploitation/buffer-overflow/images/overview.png` | Move unchanged |
| `taxonomy_of_malware/taxonomy_of_malware.png` | `topics/06-malware-analysis/malware-taxonomy/images/overview.png` | Move unchanged |
| `Networking-Base/On_tap_Mang_may_tinh_Bai_1_Review_viet_tay.pdf` | `topics/03-network-security/networking-fundamentals/notes/computer-networking-lesson-01-review.pdf` | Conditional addition from the current worktree. Preserve original bytes and verify the checksum. |
| `docs/refactor/{REPOSITORY_AUDIT,MIGRATION_MAP,IMPLEMENTATION_PLAN}.md` | Same paths | Keep the Phase 0 records with the proposed branch changes. |

The seven historical topic folders are fully represented by their PNG rows. `Information-Sec-Base/` is a local grouping of those assets. `Networking-Base/` contributes only the conditional PDF. Git tracks files rather than directories, so the old containers have no separate migration entries.

The six requested topic categories cover all ten committed images. The optional networking-fundamentals topic gives the PDF a subject-specific home and can serve as an entry point for the SOC and penetration-testing paths. Use `assets/shared/` for future assets that are actually reused. Put `examples/` and `labs/` in a topic when material exists to populate them. Topic-level TODOs can cover the gaps in the meantime.

The [audit](REPOSITORY_AUDIT.md) records the asset checksums and current link failures. The [implementation plan](IMPLEMENTATION_PLAN.md) describes how to verify the approved moves.
