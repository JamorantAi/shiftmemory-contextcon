# ShiftMemory — agents that remember across shifts

ContextCon (Yugabyte / Meko) entry, support-agents theme. Small shops lose
customers at shift change: a promise made in the morning is forgotten by the
evening. ShiftMemory gives four specialist agents — Intake, Order,
Aftercare, Handover — one shared, governed memory where **promises are
first-class memory objects** with expiry, policy justification and a decision
trace.

## Demo story
1. Morning: customer complains a drink spilled → Intake stores it, Aftercare
   promises a free replacement within 7 days (policy-cited, trace-linked).
2. Handover briefing pushes the open promise to the evening shift.
3. Evening: customer says only "I came for the replacement" → Order agent
   recalls shared memory and redeems. No repetition, no chat digging.
4. Owner asks "why free?" → decision trace expands complaint → policy →
   approving agent → time.
5. Control run with memory off fails the same script.

## Run
```bash
python3 agents.py            # offline demo, zero cost
python3 tests/test_agents.py # 2/2
```
Static web demo: `docs/index.html` (GitHub Pages ready).

## Memory layer
Agents depend only on `MemoryClient.remember/recall/trace/forget`
(`memory_client.py`). `LocalMemoryClient` runs the demo offline;
`MekoMemoryClient` is the ContextCon context layer (datapack per shop,
governed retrieval, decision tracing) — endpoint/auth filled from official
Meko docs at onboarding, agents unchanged. `schema.sql` is the structured
source of truth (shops/customers/tickets/promises/memory_events).

## Governance
Tenant isolation per shop/datapack, PII minimisation (phone tail + hash),
promise expiry, owner correct/delete (`forget`), every decision records the
memory ids it relied on.
