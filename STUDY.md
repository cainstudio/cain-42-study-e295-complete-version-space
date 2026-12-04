# e295-complete-version-space-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000256 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T16:31:55Z |
| Merkle root | `74dcecc65471db00f40ec2c61902c2c6de4d9b0b6d70ae946854dd5a8babb5b2` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 11 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e295-complete-version-space-2026-11-25/`.

## Contents

- `E295_EXTERNAL_REVIEW_STATUS.json`
- `E295_FINAL_REPORT.md`
- `E295_MANIFEST.json`
- `E295_PREREGISTRATION.json`
- `E295_PREREGISTRATION_FREEZE.json`
- `E295_RUN_REPORT.json`
- `E295_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `WITHDRAWN.md`
- `verify_e295_offline.py`
