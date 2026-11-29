# LoRa Flood Sensors

LoRa-enabled flood sensors to detect street/drainage flooding and route
alerts to traffic diversion, built on the premise that the sensing problem
is largely solved (NYC's FloodNet is a direct precedent) and the real
challenge is the "last mile": getting a detection to the people and systems
that can act on it.

**Status: concept stage. No hardware built, no deployment.**

## Driver tree

1. **Detection** — water-level sensing at a fixed point (solved problem,
   see FloodNet precedent).
2. **Connectivity/power** — LoRa for long-range, low-power transmission from
   street-level nodes.
3. **Alert reach** — routing a detection to municipal authorities
   (Protección Civil) and navigation apps (e.g. Waze for Cities).
4. **Action/authority** — someone or something that can actually act on the
   alert (close a road, reroute traffic).

Steps 3 and 4 are the unsolved part of this problem, not step 1.

## The one rule that governs everything here

**The system never asserts a road is "safe" — only "flooding detected" or
"no data."** This is the single most important design constraint, because
the alternative (implying passability) creates liability and safety risk
that the sensing itself doesn't justify. See the
[Communitech safety framework](https://github.com/darthdexter/communitech/blob/main/docs/safety-regulatory-framework.md)
for why endorsement, not hosting, is the real risk.

## Framework classification

- Raw water-level data: **Tier 0** (publish immediately).
- Node build guides: **Tier 1** (publish with self-tagged safety notes —
  this involves outdoor electronics and water).
- Anything implying road passability: **not yet classified** — this needs a
  framework amendment before Communitech can accept this kind of claim at
  all, since the existing tiers don't cover "a claim about public
  infrastructure safety," which is closer to the practitioner-gated
  category than a standard physical build.

## Open next steps (none started yet)

- Deployment scan: survey what's already deployed where, so this doesn't
  duplicate existing municipal or FloodNet-style infrastructure.
- Concept one-pager for municipal outreach.
- Draft the framework amendment for the road-passability classification gap
  above.
- Municipal outreach draft (Protección Civil contact).
- Hardware/sensor comparison (deliberately deferred — the bottleneck is
  steps 3–4, not sensor selection).

## Continuity

See [Communitech's governance](https://github.com/darthdexter/communitech/blob/main/GOVERNANCE.md).
Everything here is openly licensed — see [LICENSE](./LICENSE) — so this
repo can be forked and continued by anyone regardless of who maintains it.
