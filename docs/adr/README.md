# Architectural Decision Records

Record significant configuration decisions using Architectural Decision Records (ADRs).

```text
docs/adr/
├── README.md                          -- this document. (you are here)
│
│                                      -- Available MADR templates:
├── 0000-ADR-template-bare-minimal.md  -- has the mandatory sections, without explanations
├── 0000-ADR-template-bare.md          -- has all sections, empty (no explanations)
├── 0000-ADR-template.md               -- has all sections with explanations
├── 0000-ADR-template-minimal.md       -- mandatory sections with explanations
│
│
│                                      -- Numbered decision records:
└── 0001-nil-flake-auto-archive.md
                                       -- Let nil fetch missing flake
                                          inputs instead of prompting
```

## Quick start

1. Choose an appropriate template.
2. Copy it into docs/adr. For each ADR, copy the template to nnnn-title.md and adapt.

Use the minimal templates for smaller decisions. Prefer the full template with all sections for larger or more contentious decisions.

## Writing ADRs

An ADR typically captures:

- Context and motivating constraints.
- Decision.
- Alternatives considered.
- Consequences.
- Decision status.

### MADR

Templates from https://github.com/adr/madr
