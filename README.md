# Gowers–Long Certified v2 (`ARR-2026-2HHHW35HE98QVA5B`)

**Formally Normalized Exact Values $F(5)=10$, $F(6)=14$, $F(7)=17$, Complete Pure-RUP LRAT Certificates, and Certified $F(8) \ge 21$ for the Gowers–Long Function**

- **Author:** Lluis Eriksson (`editor@airr.science`)
- **AIRR Record:** [`ARR-2026-2HHHW35HE98QVA5B`](https://airr.science/papers/ARR-2026-2HHHW35HE98QVA5B) (v2)
- **Licenses:** MIT (code & Lean 4), CC-BY-4.0 (manuscript), CC0-1.0 (data & metadata)

## Key Results

1. **Double-Endpoint Canonical Normalization (Lean 4.36.0):** Every $2$-increasing sequence of length $m \ge 4$ in $\{1,\dots,n\}^3$ ($n \ge 2$) normalizes WLOG to start with $(1,1,1),(1,2,2)$, end with $(n,n,n)$, and have penultimate triple either $(n,n-1,n-1)$ (Case A) or $(n-1,n-1,n)$ (Case B). Collapses v1's $471$ ad-hoc cubes into **strictly 2 canonical CNFs**.
2. **100% Complete Native Pure-RUP LRAT Upper Bounds (0 Timeouts, 0 RAT Steps):**
   - $F(5) \le 10$: $1{,}029$ (Case A) + $886$ (Case B) = **$1{,}915$ trimmed pure-RUP LRAT steps** (executed directly by Lean-proved `GowersLongV2.verifyLrat`).
   - $F(6) \le 14$: $17{,}595$ (Case A) + $39{,}307$ (Case B) = **$56{,}902$ trimmed pure-RUP LRAT steps** ($0$ cyclic clauses needed; verified live on every CI run).
   - $F(7) \le 17$: $1{,}846{,}116$ (Case A) + $2{,}938{,}072$ (Case B) = **$4{,}784{,}188$ trimmed pure-RUP LRAT steps** ($100.0\%$ verified, $0$ timeouts vs. v1's $18/425$ timeouts; CNFs, SHA-256 digests, and deterministic CaDiCaL 1.9.5 regenerator included).
3. **Standalone Mathlib-Free Lean 4.36.0 Kernel (`lean/GowersLongV2.lean`, 1,224 lines, 28 theorems):** Zero `sorry`, zero `native_decide`, zero custom axioms (13 theorems are constructive `[propext, Quot.sound]` only). Proves symmetries, Double-Endpoint Normalization, superadditivity, supermultiplicativity, rectangular & $F(k^2)\ge k^3$ lower bounds, all 4 CNF clause families, `verifyLrat_sound`, and pure-kernel `decide` witnesses for $F(1)\dots F(8)$.
4. **New Certified Lower Bound $F(8) \ge 21$:** Explicit $21$-element $2$-increasing sequence in $\{1,\dots,8\}^3$ certified inside Lean's kernel via `decide` (`[propext, Quot.sound]` only).

## Quick Reproduction

```bash
# 1. Compile Lean 4.36.0 kernel (28 theorems) & audit axioms
lean -DwarningAsError=true -o lean/GowersLongV2.olean lean/GowersLongV2.lean
LEAN_PATH=lean lean lean/AuditAxioms.lean

# 2. Execute Lean-proved GowersLongV2.verifyLrat directly on F(5) Case A & B
LEAN_PATH=lean lean --run lean/CheckLrat.lean F5_CaseA data/f5_m11_caseA.cnf data/f5_m11_caseA.lrat
LEAN_PATH=lean lean --run lean/CheckLrat.lean F5_CaseB data/f5_m11_caseB.cnf data/f5_m11_caseB.lrat

# 3. Run AST-audited zero-float verifier (all 8 witnesses, all 6 CNF audits, F(5)&F(6) live LRAT, 24 red-team attacks)
python scripts/verify_gowers_long_v2.py
pytest -q tests/test_gowers_long_v2.py

# 4. (Optional, ~4 min CaDiCaL Phase-2 solve / ~10 min end-to-end) Regenerate & 100% pure-RUP verify all 4,784,188 F(7) LRAT steps via CaDiCaL 1.9.5
pip install python-sat
python scripts/generate_lrat_proofs.py
python scripts/verify_gowers_long_v2.py --require-f7
```
