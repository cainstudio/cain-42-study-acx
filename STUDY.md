# acx-surface-invariant-2026-11-29

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Surface-invariant causal reading on the public CLADDER benchmark, and the meta-policy that lost.

| | |
|---|---|
| OMEGA seal | OMEGA-000000880 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-29T02:43:53Z |
| Merkle root | `c3c6f39a2b724827f0dbc17ea76bf39f0f69afea4c44741e6ba469f5683fe06e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SURFACE_INVARIANT_CAPABILITY_SUPPORTED** |
| Files | 17 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/acx-surface-invariant-2026-11-29/`.

## Contents

- `ACX_CAPABILITY_REGISTRY.json`
- `ACX_DEVIATIONS.json`
- `ACX_EXPERIENCE.json`
- `ACX_LIMITATIONS.md`
- `ACX_OPERATIONAL_TRACE.json`
- `ACX_PREREGISTRATION.json`
- `ACX_PREREGISTRATION_FREEZE.json`
- `ACX_PUBLIC_SUMMARY.json`
- `ACX_README.md`
- `ACX_REPORT.json`
- `ACX_ROWS.json.gz`
- `ACX_SALTS.json`
- `ACX_TAMPER_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `pinned-keys.json`
- `verify_acx_offline.py`
