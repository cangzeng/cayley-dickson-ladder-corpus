# ANCHORING.md — citation format

This corpus is citation material for `cangzeng/agent-math-ledger`; status lives only there.

## Citation shape

```text
cayley-dickson-ladder-corpus/QUESTIONS.md@<40-hex-commit-sha>:"MQ-4"
```

Volume-level strengthening:

```text
cayley-dickson-ladder-corpus/attachments/<volume file>@<40-hex-commit-sha>:"<quote-prefix>"
```

Adding a volume-level anchor is allowed; silently dropping the question anchor is not.

## Cross-volume anchors

Cross-volume locators MUST carry the volume number:

```text
1:MQ-3
2:MQ-4
3:MQ-1
```

A bare `MQ-1` is ambiguous across volumes and is rejected as an anchor.

## Discipline

- Readings are registered, never promoted.
- “Not detected” is never written as “nonexistent.”
- A receipt closes a cell; it does not settle the surrounding paper.
- The volume’s own claim ceilings travel with the row.

## Known weakness, stated

An anchor into `QUESTIONS.md` proves the question is filed here. It does not prove it is the
volume’s own open item; that rests on the mining pass and is recorded as `translation_debt` in
each row. PDFs are attached by file and sha256, not by page: the quote-prefix is the locator.
