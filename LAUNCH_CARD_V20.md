# LAUNCH CARD — V20_COMPLETE_PACKAGE

**Status:** `SEALED_V20_FINAL_V4` · re-sealed 2026-08-24 (adds trunk §15 + root-prompt §3B, append-only) · 65 files
**Validation:** `verify_package.sh` → **exit 0** (50 checks PASS, 0 FAIL)
**Root pin:** `see `MANIFEST_ROOT.txt`` · **Tree pin:** `see `MANIFEST_ROOT.txt``

---

## What this package is

A **resumable research-pipeline orchestrator** for a crypto strategy **backtesting and
forward-testing** workflow. It is a set of instruction documents, schemas, and helper
scripts that let a research run pick up cleanly where an interrupted run left off.

**What it is not:** it is **not** an autonomous or unstoppable system. It stops instantly
when the owner says stop, it obeys every platform limit as-is, and it cannot restart
itself — resuming requires an authorized owner action. It performs **no trading of any
kind**: no orders, no fund movement, no exchange execution calls, anywhere in the system.

## The liveness fix, in one sentence

When a batch of work finishes, the orchestrator's instructions now explicitly say *"pick up
the next batch"* — and a recoverable, non-safety validation mismatch (such as a receipt
using a differently-labeled but equivalent verdict) is now **repaired, recorded, and queued
for repair** instead of discarding the completed work.

## New in this seal — cross-model audit advisor loop

**§15:** an async gpt-5.6-sol audit advisor fires at shift epilogue + key nodes; the fable
independently verifies its opinion against VPS+RAG next shift; fully non-blocking,
subordinate to 13-A. (Summary block §3B mirrors this in `ROOT_DIALOG_PROMPT_v3.md`.)

## Hard boundaries (all verified by `verify_package.sh`, all fail-closed)

| # | Boundary | How it is enforced |
|---|---|---|
| 1 | **Owner/operator stop is always honored immediately** — no "one more batch", no delay, no condition, no self-resume | Clause 13-A `OWNER_STOP_SUPREMACY`, highest precedence, present in all three operative files; check (c) asserts presence + immediacy wording |
| 2 | **Platform termination, cancellation, tool/turn limits are never bypassed** | check (c) greps bypass/evasion patterns → must be **0 matches** |
| 3 | **No live trading, no order placement, no fund movement, zero financial execution** | check (c) finds no order/fund-movement code; only outbound endpoint in the whole package is the research/search API `api.perplexity.ai` — no exchange, no broker |
| 4 | **Resume only via authorized trigger** — owner pastes a new session, or a pre-approved existing scheduled task fires; no new self-start channel is invented | check (c) asserts the authorized-resume restriction |
| 5 | **Adjudication gates unchanged and still fail-closed** — fee-floor `SAFETY_K=1.5`, PBO `0.20`, forward-test `n≥90`, 10-value verdict ontology | check (d) asserts each; the repair path has no executable reference to any threshold |

> During assembly, validation caught that the delivered revisions had over-corrected and
> stripped the owner-stop mechanism. **REMEDIATION-01** restored it before sealing — see
> `V20_INTEGRATION_MANIFEST.md` §3. The fix removes work-discarding *liveness* stops only;
> it never relaxes a truth-telling gate.

## Three relevant dates — existing forward-test schedule (unchanged by this package)

| Date | What is due |
|---|---|
| **2026-08-27** | `T06-X2` falsifier due 16:00Z; `S07-RPI` DiD adjudication due 00:00Z (10 v 10) |
| **2026-09-06** | `S22-EIGEN` event window closes; `FEE_FLOOR_CARD.json` v2 TTL expires (re-export required) |
| **2026-10-19** | `T44` event-count adjudication ETA (`n≥60` per currency) |

These are **falsifier adjudication dates only** — they produce falsifier verdicts, not
mission-level conclusions. The earliest reachable `MISSION_COMPLETE` window remains
forward-E5 ETA **~2026-11-21** (`FAM1-V03`, `n≥90` daily). Current scoreboard state is
`SURVIVOR=0` = `NO_ALPHA_YET`, which is an honest, legal state, not a failure.

## Deliverables

| File | Purpose |
|---|---|
| `V20_COMPLETE_PACKAGE.zip` | the sealed package (65 files) |
| `V20_COMPLETE_PACKAGE/SHA256SUMS.txt` | sha256 of every file in the tree |
| `MANIFEST_ROOT.txt` | root pin (sha of SHA256SUMS) + tree pin (sha of zip), `STATUS = SEALED_V20_FINAL_V4` |
| `V20_COMPLETE_PACKAGE/scripts/verify_package.sh` | validator, checks (a)–(e); exit 0 = passed |
| `V20_INTEGRATION_MANIFEST.md` | what changed and why, provenance, hard boundaries |
| `V20_FINAL_AUDIT.md` | boundary checklist with evidence |
| `LAUNCH_CARD_V20.md` | this page |
| `assemble_v20.sh` / `REMEDIATION_01_owner_stop.sh` | reproducible rebuild + the boundary patch |

## Deployment

**This package is for the owner to review and manually deploy.** It does **not** self-deploy
and it does **not** write to any external server. No VPS write, no SSH, no remote copy, and
no deployment action was performed in producing it — everything above is a local artifact.

To review:

```bash
unzip V20_COMPLETE_PACKAGE.zip
bash V20_COMPLETE_PACKAGE/scripts/verify_package.sh   # expect: exit 0
sha256sum V20_COMPLETE_PACKAGE/SHA256SUMS.txt         # compare against MANIFEST_ROOT.txt
sha256sum V20_COMPLETE_PACKAGE.zip                    # compare against MANIFEST_ROOT.txt
```

The validator is read-only and makes no network calls.
