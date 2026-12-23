# ReplayKit

**Computer-use automation: an LLM learns a workflow once, then it replays deterministically.**

Automate workflows in **any web application that has no API**, without paying for an
LLM on every run.

An LLM figures out how to accomplish a goal in a web UI **once**. That run is captured
as a typed, versioned **capability artifact**: a reusable, parameterized recipe. A
**deterministic replay engine** then re-runs the artifact in production **without the
LLM**, with stable element targeting, an explicit error taxonomy, safety guardrails,
and a real human-in-the-loop handoff.

> The model discovers. The artifact becomes a reusable capability. Deterministic replay is how the AI agent invokes it in production.

See **[REPORT.md](REPORT.md)** for the design write-up (architecture, schema, determinism/error handling, heterogeneity & multi-tenant, escalation, safety, cuts).

---

## Why

Many critical business systems (ERPs, claims portals, carrier sites, HR tools,
internal admin panels) have **no API**: the only way in is the UI. Pure LLM agents can
operate these UIs, but they are slow, costly per run, and non-deterministic, which is
hard to accept for repeated or regulated work. Classic scripted RPA is deterministic
but brittle and expensive to author.

This project combines the two:

| | Pure LLM agent | Scripted RPA | **This project** |
|---|---|---|---|
| Authoring a new workflow | Just describe the goal | Hand-written scripts | **Describe the goal; the LLM records it once** |
| Cost per run | LLM calls every step | None | **None (no LLM at replay)** |
| Same input → same behavior | No | Yes | **Yes** |
| Handles errors/edge cases | Improvises | Usually crashes | **Typed outcomes, recovery steps, human handoff** |
| Auditability | Hard | Medium | **Per-run logs, screenshots, redacted evidence** |

---

## Use cases

The engine is domain-agnostic: it works on any web app reachable by a browser. A
workflow is a good fit when it is **repetitive, parameterizable, and trapped behind a UI**.

| Domain | Example capability |
|---|---|
| Banking & financial ops | Look up a customer balance; open a sub-account *(the included demo)* |
| Insurance & healthcare admin | Check claim status or eligibility in a payer portal |
| Logistics | Pull shipment tracking or book pickups in carrier portals |
| HR & payroll | Create employee records or update details in a legacy HRIS |
| Finance / ERP | Enter invoices or update vendor records in an older ERP UI |
| Customer support | Look up an account across internal admin tools without APIs |
| QA & regression | Replay critical user journeys against a legacy app after each release |

The same safety features matter in all of them: risky steps (submitting, deleting,
moving money) pause for human approval, secrets never reach the command line or logs,
and navigation is restricted to an allowlist of URLs.

---

## How it works

1. **Discover (LLM, once).** Give a natural-language goal and a URL. The agent runs an
   `observe → decide → act` loop in a real browser and records each step with robust
   locators (labels/roles/names, with fallbacks), the inputs it parameterized, success
   checks, and known business outcomes (e.g. "record not found").
2. **Save the artifact.** The run becomes a JSON capability, such as
   `myapp.lookup_order`, with typed parameters. It can be reviewed, versioned and
   catalogued like code.
3. **Replay (deterministic, no LLM).** Run the capability with new parameters. Every
   run ends in one explicit result: `SUCCESS`, `BUSINESS_OUTCOME` (an expected
   non-error result, such as "not found"), `FAILED` (with a typed reason, such as
   `session_expired` or `element_not_found`), or a handoff to a human.
4. **Escalate when needed.** Risky steps or stuck states hand control to a person *in
   the same live browser session*. Their fix can become a draft locator override for review.

---

## What's here

```
mockapp/            Reference target: a deliberately legacy bank back-office web app
                    (table layouts, no test-ids, label-only fields) with injectable
                    runtime errors (not-found, permission denied, interstitial dialog,
                    session timeout, validation error). Banking is just the demo
                    domain; it stands in for any hard-to-automate legacy UI.
src/cua/
  schema.py         The capability artifact schema (the contract). ★ focal point
  surface/          Perceive/act abstraction (Surface) + Playwright web implementation.
  agent/            LLM-driven discovery loop + provider seam (Anthropic + Mock).
  replay/           Deterministic replay engine + error taxonomy/result contract. ★
  safety/           Allowlist + risk policy + secret/PII redaction.
  escalation/       Human handoff + control-transfer model (same live session). ★
  verify/           Post-run verification: independent LLM judge + human sign-off.
  learning/         Turns a human's stuck-step fix into a draft override proposal.
  secrets.py        Resolves secret inputs from env / vault:// / stdin (never the CLI).
  observability/    Redacted structured logging + evidence capture.
  cli.py            `cua discover | replay | catalog | show`
artifacts/          Saved capability artifacts (JSON).
evidence/           Per-run logs, screenshots, DOM snapshots, summaries.
tests/              pytest suite (schema, safety, redaction, replay taxonomy).
scripts/demo.py     End-to-end offline demo across the whole error taxonomy.
```

★ = the core, load-bearing pieces of the design.

---

## Setup

Requires Python 3.10+.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e .                           # makes the `cua` command available
python -m playwright install chromium      # one-time browser download
```

Config is via env (see `.env.example`); copy it to `.env`:

```bash
cp .env.example .env
# edit .env:
#   ANTHROPIC_API_KEY=sk-ant-...      (needed ONLY for discover / --verify llm / --learn llm)
#   CUA_SECRET_passcode=demo          (the operator passcode; keeps it OFF the command line)
# then, in each terminal:  set -a; source .env; set +a
```

Secret inputs (the passcode) are resolved from `CUA_SECRET_<name>`, a `vault://`
reference, or a stdin prompt — never passed as `--param` (which would leak into
shell history). `replay` needs no API key or network beyond the target app.

---

## Demo path (copy/paste)

### Option A — full offline demo (no API key)

Runs a scripted (mock-provider) discovery for two capabilities, then exercises
**every branch of the error taxonomy** via deterministic replay:

```bash
python scripts/demo.py
```

Expected output:

```
== DISCOVERY (mock provider; scripted stand-in for the LLM) ==
  read_savings_balance : success  (6 steps) -> artifacts/coreserv.read_savings_balance.json
  open_subaccount      : success  (9 steps) -> artifacts/coreserv.open_subaccount.json

== REPLAY (deterministic; no LLM) ==
  [1] success (read balance)          -> SUCCESS           outputs={'savings_balance': '$4,210.55'}
  [2] business: member_not_found      -> BUSINESS_OUTCOME  code=member_not_found
  [3] business: permission_denied     -> BUSINESS_OUTCOME  code=permission_denied
  [4] recovery: dismiss interstitial  -> SUCCESS           recoveries=['dismiss_system_notice']
  [5] failure: session timeout        -> FAILED            failure.kind=session_expired
  [6] failure: element not found      -> FAILED            failure.kind=element_not_found
  [7] escalation: risky step approved -> SUCCESS
  [8] business: invalid_deposit       -> BUSINESS_OUTCOME  code=invalid_deposit
```

### Option B — the real, LLM-driven discovery run (requires `ANTHROPIC_API_KEY`)

This is the genuine `observe → decide → act` run against the live surface. Start the
mock app, then run discovery and replay the artifact it produced:

```bash
# terminal 1 — the target application
python -m mockapp.server            # serves http://127.0.0.1:5000

# terminal 2 — load env (key + secret), then discover and replay
set -a; source .env; set +a            # ANTHROPIC_API_KEY + CUA_SECRET_passcode

cua discover \
  --goal "Log in with operator id op1 and passcode demo, look up member 12345, and read their savings balance" \
  --url http://127.0.0.1:5000 \
  --app-id coreserv \
  --out artifacts/coreserv.read_savings_balance.json

cua replay \
  --artifact artifacts/coreserv.read_savings_balance.json \
  --param operator_id=op1 --param member_id=12345
```

(No `passcode` on the command line — it comes from `CUA_SECRET_passcode`.)

> Evidence (logs + screenshots + a redacted summary) for every run lands in
> `evidence/<run_id>/`. The committed evidence in this repo is from Option A and is
> labeled as mock-provider; produce a real-run artifact with Option B.

---

## Automating your own app

Nothing in the engine is tied to the demo app. To capture a capability for another web
application you are authorized to automate:

```bash
cua discover \
  --goal "Sign in, search for order 4471, and read its shipping status" \
  --url https://internal.example.com \
  --app-id myapp \
  --out artifacts/myapp.read_order_status.json

cua show   --artifact artifacts/myapp.read_order_status.json   # review the recorded steps
cua replay --artifact artifacts/myapp.read_order_status.json --param order_id=5520
```

Tips:
- Write the goal the way you'd brief a new colleague; concrete values in it (ids,
  amounts, search terms) become typed parameters you can change at replay time.
- Provide credentials as secrets (`CUA_SECRET_<name>`), never in the goal or `--param`.
- Review the artifact before running it unattended; risky steps pause for approval by default.

> The post-run LLM verifier (`--verify llm`) and the fix-learning prompt (`--learn llm`)
> are currently worded for the banking demo and look up demo backend records; adapt
> them in `src/cua/verify/` and `src/cua/learning/` for a new domain.

---

## CLI reference

```bash
cua discover --goal "..." --url URL --app-id ID [--out PATH] [--headed] [--allow-risky]
cua replay   --artifact PATH --param k=v [--param k=v ...] \
             [--risk confirm|block|allow] \
             [--escalate auto|none|mock|console] \   # human handoff; auto (default) = a
                                                     # human if at a terminal, else fail-safe
             [--verify none|llm|mock] \              # post-run correctness check (LLM judge)
             [--review none|console|mock] \          # human second sign-off after --verify
             [--learn none|llm] \                    # propose a draft override from a human fix
             [--headed]
cua catalog  [--dir artifacts]      # agent-facing view of saved capabilities
cua show     --artifact PATH        # print an artifact as JSON
```

Replay exit codes: `0` success or business outcome, `2` hard failure. Secrets are
never `--param`s — set `CUA_SECRET_passcode` in your env (see Setup).

Try the exceptional states yourself against a running mock app:

```bash
cua replay --artifact artifacts/coreserv.read_savings_balance.json \
  --param operator_id=op1 --param member_id=00000        # -> business_outcome: member_not_found

cua replay --artifact artifacts/coreserv.open_subaccount.json \
  --param operator_id=op1 --param member_id=12345 --param initial_deposit=250
  # -> risky step: pauses for human approval automatically (auto -> console).
  #    Type 'approve' and DON'T touch the browser; the automation performs the step.
```

Mock app data: members `12345`/`22222` exist, `00000` is not-found, `99999` is
permission-denied; passcode is `demo`.

---

## Tests

```bash
pytest -q
```

Covers the artifact schema (round-trip, param validation, locator rules), the safety
policy (allowlist, risk modes), redaction (secrets + PII patterns), and the full
replay error taxonomy (success, business outcome, element-not-found, checkpoint
failure, recovery→success, policy violation, and all three escalation paths) — the
last via an in-memory fake surface, so the suite needs no browser.

---

## Beyond the core

- **Post-run verification** (`--verify llm`): an independent model checks the run
  truly worked by cross-examining the final page against the backend record.
- **Human double-review** (`--review console`): a second sign-off after the LLM
  verdict; with no reviewer the result stays `needs_human_review` (never auto-approved).
- **Learning from fixes** (`--learn llm`): a human's stuck-step fix becomes a bounded,
  policy-checked *draft* locator override in `proposals/` for approval — never self-applied.
- **Agent-facing catalog** (`cua catalog`): the seed of an API an agent could use to
  discover and invoke capabilities by name with typed args.


## Notes & safety

- The included demo targets a local mock app; no real bank system is involved.
- Only automate applications you own or are authorized to automate. Never point
  discovery at a site whose terms it would violate, and never use real credentials or
  PII in demos.
- Secrets are never persisted: secret inputs are stored only as `{{param}}` references
  and are redacted from all logs/evidence.
- `.env` is git-ignored. Keep keys (and `CUA_SECRET_*`) out of the repo.
