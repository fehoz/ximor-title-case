# ximor-title-case design notes

These design notes explain why ximor-title-case keeps its title case report sorted, small and free of runtime dependencies.

Goals: title case for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons, so the parser treats that case explicitly.
