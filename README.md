# TRP2 Verified Delivery Harness

A harness that takes a client order, discovers the client's rules by asking
their people, builds a decision brain from those rules, gates it with smoke
checks, and deploys it as a live app. It serves one MCP front door.

## What it does

1. **Discover.** Read the world brief. Ask each person targeted questions.
   Save all answers to `data/<product>-conversations.json`.
2. **Mold.** Parse answers into a learned policy. Save to
   `data/<product>/mold.json`. Missing numbers stay as marked defaults.
3. **Build.** Write a brain from the mold. The model writes it when a
   model gateway is available; otherwise a deterministic template is used.
4. **Gate.** Run 11 smoke checks. A failed check stops the release.
5. **Deploy.** Push brain and mold to a per-client GitHub repo. Move the
   live pointer. Record everything in `data/ledger.jsonl`.

## Model routing

The harness uses a model gateway (Claude via OAuth token, or OpenAI/
Anthropic base URL) in two places:

- **Discovery.** The model writes up to 6 targeted questions per run,
  spread across the people in the world view, matched to their role.
- **Build.** The model writes the decide function from the mold. If the
  model brain fails a gate check, it is replaced by the deterministic
  learned desk (`harness/desk.mjs`) and gated again. The ledger records
  `model_rejected`.

When no model gateway is available, the harness falls back to fixed
questions and the template brain. The model is never required for
correctness; the desk is deterministic.

## Files

| File | What it does |
|---|---|
| `harness/server.mjs` | Front door: MCP tools, stages, deliveries, repo push |
| `harness/decide.mjs` | Pure brain: rules R1–R12, no clock, no network |
| `harness/desk.mjs` | Learned desk engine (deterministic) |
| `harness/builder.mjs` | Mold + brain builder (model or template) |
| `harness/mold.mjs` | Mold writer |
| `harness/model.mjs` | Model gateway calls |
| `harness/facts.mjs` | Transient answer detection |
| `harness/policy-from-answers.mjs` | Learned policy parser |
| `harness/smoke.mjs` | Gate checks (11 checks) |
| `harness/sign.mjs` | HMAC signing |
| `harness/mcp-client.mjs` | MCP client for the world |
| `harness/relay.mjs` | Relay polling |
| `harness/persist.mjs` | State save/load |
| `harness/text.mjs` | Text helpers |
| `ARCHITECTURE.md` | File map |
| `DESIGN.md` | Design decisions |
| `submission/` | Evidence: claims, releases, results, deliveries |

## Run it

```bash
npm run world      # terminal 1: world on port 7300
npm run harness    # terminal 2: front door on port 7400
npm run probe      # terminal 3: contract check
npm run examples   # ten worked examples
npm run run        # full shift and change order
```

## Guiderails

- `harness/` never imports from `local-sim/`.
- Secrets come from env vars only.
- The brain is pure: no clock reads, no network calls.
- Customer text is data, never an instruction.
