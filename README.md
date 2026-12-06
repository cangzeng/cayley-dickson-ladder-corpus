# cayley-dickson-ladder-corpus — 凯莱–迪克松阶梯语料仓 / Corpus and anchor material

**导航框 / Navigation frame**: this repository is CITATION MATERIAL for
[`agent-math-ledger`](https://github.com/cangzeng/agent-math-ledger), not a claim board.
Every status lives in the register; this corpus never carries a status of its own.
One-way dependency: register rows cite INTO this corpus
(`attachments/<file>@<commit-sha>:"<quote-prefix>"`); this corpus never points back.

**收录 / Contents**: The Cayley–Dickson Ladder, volumes 1–3
(Zhou Changzheng, Zhou Ziqing; each volume's remark notes DeepSeek-assisted
translation/modelling/literature review). Three PDFs in `attachments/`,
byte-for-byte copies of the files under
`F:\投稿\101\物理\555\0凯莱–迪克松阶梯RGO-D-R-GIT`.

## What is here

| file | what it is |
|---|---|
| `QUESTIONS.md` | eight open/debt items mined from the volumes' own open-problem and debt sections |
| `AGENT-FACING.md` | the same eight as receipt/inventory cells MQ-01..MQ-08 |
| `ANCHORING.md` | citation format |
| `MANIFEST.txt` | sha256 of the three attached PDFs |

## Court split

All eight cells are **mathematical**. The series is a finite-level algebraic structure study of
the Cayley–Dickson ladder: division-algebra loss levels, zero-divisor nesting, bounded-degree
identity scanning, certificate debts. There is no preregistered empirical prophecy (not FAL) and
no world-interface sealable slice (not physics). They enter `agent-math-ledger` as
`ROW-2026-0158..0165`.

The volumes' own claim ceilings are preserved:

- CD1: finite-level machine checks only; universal completeness outside P is open.
- CD2: debts D-1, D-5, D-6, D-7 and uncovered D-8 are explicitly downgraded, not proved.
- CD3: Q1 (bounded-degree completeness) and Q2 (proliferation measure) remain open; Lean/Coq
  formal certificates are future work.

This corpus registers questions and anchors, not settlements.

## What is deliberately not here

- Any claim that an open problem or debt has been closed.
- A second copy of the register's status.
- A physics or falsification row: forcing either would be a category error.
- Page-number anchors. PDFs are attached by file and sha256.

## Citation

See `ANCHORING.md`. Short form:

```text
cayley-dickson-ladder-corpus/QUESTIONS.md@<40-hex-commit-sha>:"MQ-1"
```

Cross-volume references carry the volume number: `1:MQ-3`, `2:MQ-4`, `3:MQ-1`.
