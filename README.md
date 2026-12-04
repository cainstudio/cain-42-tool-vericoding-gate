# CAIN-42 service — vericoding-gate

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Vericoding Gate -- formally verifies a code diff before it's allowed to merge.

**Status:** prototype service · **tests:** 1 test files, `============================== 9 passed in 1.53s ===============================` on this host.

## API

| Method | Path |
|---|---|
| POST | `/v1/verify/equivalence` |
| POST | `/v1/verify/contract` |
| GET | `/health` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================== 9 passed in 1.53s ===============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `ada-adaptive-conformal-2026-11-29` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `cfi-conformal-forecast-2026-11-29` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `rbc-robust-conformal-2026-11-29` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
