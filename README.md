# Cybersecurity Knowledge Base

*Understand. Document. Practice. Defend.*

Nhung thu da hoc va thay thu vi, duoc tong hop thanh cac ghi chu truc quan ve an toan thong tin.

A visual knowledge base for core cybersecurity topics. This repository collects concise diagram-style notes as PNG images, grouped by subject for quick review and reference.

## Visual notes

Browse the six categories below for quick revision, presentation preparation, or a structured review of the fundamentals. Each link opens the original diagram. The [reference index](docs/references.md) lists supplemental reading by topic.

| Category | Topic | Visual note |
| --- | --- | --- |
| Security fundamentals | Access Control | [Open PNG](topics/01-security-fundamentals/access-control/images/overview.png) |
| Security fundamentals | Authentication | [Open PNG](topics/01-security-fundamentals/authentication/images/overview.png) |
| Cryptography | Symmetric Encryption | [Open PNG](topics/02-cryptography/symmetric-encryption/images/overview.png) |
| Cryptography | Asymmetric Encryption | [Open PNG](topics/02-cryptography/asymmetric-encryption/images/overview.png) |
| Exploitation fundamentals | Buffer Overflow | [Open PNG](topics/05-exploitation/buffer-overflow/images/overview.png) |
| System security | Database Security | [Open PNG](topics/04-system-security/database-security/images/overview.png) |
| System security | Operating System Security | [Open PNG](topics/04-system-security/operating-system-security/images/overview.png) |
| Malware analysis | Taxonomy of Malware | [Open PNG](topics/06-malware-analysis/malware-taxonomy/images/overview.png) |
| Network security | Firewall and IDS | [Open PNG](topics/03-network-security/firewall-ids/images/overview.png) |
| Network security | Intrusion Detection System | [Open PNG](topics/03-network-security/intrusion-detection/images/overview.png) |

## Suggested Learning Path

1. Authentication
2. Access Control
3. Symmetric Encryption
4. Asymmetric Encryption
5. Operating System Security
6. Database Security
7. Buffer Overflow
8. Firewall and IDS
9. Intrusion Detection System
10. Taxonomy of Malware

## Planned learning paths

- **SOC Analyst** — TODO: publish the role-based path.
- **Penetration Testing** — TODO: publish the role-based path.
- **Cloud Security** — TODO: publish the role-based path.

## Contributing

See the [contribution guide](CONTRIBUTING.md) for naming conventions, source verification, and preserving visuals. Use the [topic](templates/topic-template.md), [lab](templates/lab-template.md), and [reference](templates/reference-template.md) templates as starting points.

## Repository structure

```text
knowledge/
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── references.md
│   └── refactor/             # Audit, migration map, and implementation plan
├── templates/                # Topic, lab, and reference templates
└── topics/
    ├── 01-security-fundamentals/
    ├── 02-cryptography/
    ├── 03-network-security/
    ├── 04-system-security/
    ├── 05-exploitation/
    └── 06-malware-analysis/  # Each topic stores its original PNG in images/
```

## Roadmap

- Approve the topic-page structure and add source-backed Markdown alongside the visual notes.
- Add documented defensive exercises and publish the three role-based learning paths.
- Extend the collection with application security, cloud security, and SOC and blue-team material.
