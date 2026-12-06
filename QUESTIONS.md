# QUESTIONS.md — eight open/debt items from the Cayley–Dickson Ladder series

Source rule: every item is lifted from the volume's own open-problem section (CD3 §6.2), or its
own debt master table / boundary section (CD2 §8). The volume's wording is authoritative; this
file supplies selection, classification and tiering only.

**Court split before registration**: 8 mathematical, 0 physical, 0 falsification. The series has
no preregistered empirical prophecy and no world-interface sealable slice; forcing a physics or
FAL row would be a category error.

| cell | volume:locator | court | tier |
|---|---|---|---|
| MQ-1 | CD3:Q1 | mathematics | TIER-3 |
| MQ-2 | CD3:Q2 | mathematics | TIER-3 |
| MQ-3 | CD2:D-1 | mathematics | TIER-2 |
| MQ-4 | CD2:D-5 | mathematics | TIER-2 |
| MQ-5 | CD2:D-6 | mathematics | TIER-2 |
| MQ-6 | CD2:D-7 | mathematics | TIER-2 |
| MQ-7 | CD2:D-8 | mathematics | TIER-1 |
| MQ-8 | CD3:R3 | mathematics | TIER-2 |

## Mathematical cells

### MQ-1 (CD3:Q1) Universal bounded-degree completeness
- Source: CD3 §6.2 Q1.
- Proved range: identity patterns in the nonassociative algebra language L with at most 3 variables and total degree ≤4, levels n=1..6; no pattern outside P has first failure level 5 or 6.
- Open: for all degrees d, all m variables and all levels n, does an L-identity outside P exist with first failure level >4? Equivalently, is P complete over all L-identities?
- Receipt: a universal completeness theorem, or an explicit identity outside P with a new failure level.
- Certificate class: Pi.

### MQ-2 (CD3:Q2) Proliferation rate and wider counting objects
- Source: CD3 §6.2 Q2.
- Proved: ZD*(A(n+1)) properly contains ι(n)(ZD*(A(n))) for n≥4; addressed count Z(n) strictly increasing; Z(n+1)=4Z(n)+V(n).
- Open: define a non-cardinality structural measure for the full zero-divisor set ZD(A(n)) and compute its proliferation rate; make exact counts under that measure; relate it to the existing Z(n) count.
- Receipt: a structural measure + proved rate, or a no-go showing no such measure preserves the existing count.
- Certificate class: Pi.

### MQ-3 (CD2:D-1) Four-step strict decrease of the well-founded metric m
- Source: CD2 §8.2 D-1; status: not passed.
- Content: the primary metric “codimension of the centralizer of the witness element” gives m(w1..w5)=0,0,2,6,14, which does not strictly decrease at the first step; the alternative “minimal number of generators of the witness ideal” gives 1,1,1,1,1, flat.
- Open: a well-founded metric on the witness chain that strictly decreases at every step, without substituting an ad hoc metric after seeing the failure.
- Receipt: an explicit metric + step-by-step computation, or a no-go for the registered witness chain.
- Certificate class: Sigma.

### MQ-4 (CD2:D-5) Completeness entrance proposition
- Source: CD2 §8.6 D-5; status: pending proof.
- Content: §2.6 completeness entrance proposition remains unproved; the qualifier discipline is maintained and path (i) is the currently legal filing.
- Open: prove the entrance proposition, or register a precise counterexample that blocks it.
- Receipt: proof or counterexample with the qualifier path declared.
- Certificate class: Pi.

### MQ-5 (CD2:D-6) Universal part of the finite-relation certificate
- Source: CD2 §8.6 D-6; status: pending symbolic proof.
- Content: §3.3’s finite-relation certificate is only a finite certificate; the universal part has not been upgraded.
- Open: a symbolic proof of the universal part, or a boundary showing the finite certificate cannot be lifted.
- Receipt: symbolic proof, or an explicit finite-to-universal gap.
- Certificate class: Pi.

### MQ-6 (CD2:D-7) P4* comparability bridge
- Source: CD2 §8.6 D-7; status: pending proof.
- Content: clause two of Theorem 5.3 (P4* comparability bridge) is conditionalized; clause one is the legal form.
- Open: prove the bridge, or show the conditionalization cannot be removed.
- Receipt: proof of clause two, or a counterexample in the relaxed-preorder setting.
- Certificate class: Pi.

### MQ-7 (CD2:D-8) E-file machine-check backfill
- Source: CD2 §8.6 D-8; status: partially backfilled.
- Content: the explicit indices of the S zero-divisor witness and the alternativity carrier are pending machine-check backfill; the D-1 computation covers only the m-chain.
- Open: produce and register the explicit indices, or show the requested index is not well-defined under the canonical table.
- Receipt: machine-check output with explicit indices and residual, or a well-definedness no-go.
- Certificate class: Sigma.

### MQ-8 (CD3:R3) Non-real base fields and characteristic 2
- Source: CD3 §6.2 R3.
- Content: Schafer’s theorem applies to real Cayley–Dickson algebras; non-real base fields or characteristic 2 require separate checking.
- Open: extend the flexibility/power-associativity survival statement to a named non-real base field or characteristic 2, or show the extension fails.
- Receipt: a proved extension, or an explicit counterexample over the new base.
- Certificate class: Pi.

## Registering these

All eight enter `agent-math-ledger/rows/ROW-2026-0158..0165`, anchored at this corpus commit.
No physics or FAL row is created.

Tier-1 is a direct machine-check backfill; Tier-2 are theorem/debt-shaped; Tier-3 are the two
deep open problems of CD3 §6.2.
