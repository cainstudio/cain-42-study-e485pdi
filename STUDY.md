# e485-pdi1-primitive-identification-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Primitive identification: discovering the operator a family needs.

| | |
|---|---|
| OMEGA seal | OMEGA-000001486 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T02:07:50Z |
| Merkle root | `2a5610ad90d74e50d2bdb1148254b8f8425534907a54b929722307df1e548a33` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **PRIMITIVE_DISAMBIGUATION_SUPPORTED** |
| Files | 8 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e485-pdi1-primitive-identification-2026-12-01/`.

## Contents

- `LIMITATIONS.md`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PDI1_PREREGISTRATION.json`
- `PDI1_RUN_REPORT.json`
- `REPORT.md`
- `SALTS_REVEALED.json`
- `verify_pdi1_offline.py`
