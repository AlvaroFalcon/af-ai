# Product check

Make sure effort goes where the value is. Challenging the request is the point: "don't build it"
with a good reason is a useful result. The owner decides.

Read `docs/knowledge/product.md` (users, goals, what is not a priority). If it is missing or says
nothing useful, ask the owner; never invent business context.

1. **Value.** Who benefits, which problem it solves, which goal it moves, and how we would know it
   worked. If you cannot name a user and a problem, that is a finding, not a gap to fill.
2. **Does it already exist?** Look in the code, configuration and knowledge for the same feature,
   a flag that enables it, or code that half does it. Cite paths.
3. **Can we reuse something?** In order of preference: what the project already has, a dependency
   it already trusts, a well-known library or service (cite sources; mention license, maintenance
   and lock-in), and only then writing it from scratch.
4. **Quick win.** The smallest version that delivers most of the value, what it leaves out, and
   what signal would justify the rest. Prefer what can be shipped and learned from soon.

Tell the owner, briefly and for a non-expert:

```
Verdict: Build it | Build a smaller version | Reuse <X> | Don't build it (now)
Why: <one short paragraph tied to the goals>
Already exists / reuse: <paths, sources>
Quick win: <what, and its size: S one area, M a couple, L several or new infrastructure>
Open questions: <each with a recommended answer>
```
