# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**Juno AI PM prototype** (HTML mock-up, opens in any browser):
https://hecmanuelochoa.github.io/juno-pm/02-prototype/juno-prototype.html

Source: [`juno-prototype.html`](juno-prototype.html). It follows the skill file in [`01-prompting/skill-file.md`](../01-prompting/skill-file.md) and uses only the five documents in [`Source documents_context files`](Source%20documents_context%20files).


## What it demonstrates

**The flow it proves:** on the Sources screen, a PM clicks **Run report**. Juno then reads the five RocketShip source documents and builds one table per source, using shared columns (Theme, Priority, Account, Owner) so the tables can be joined. It joins them by theme and drafts the risks and decisions that most deserve attention. Every claim names its source document in full, for example "Source: Sales Pipeline Snapshot (item 1)". Nothing goes to the PM team until the draft is marked as reviewed.

After the run, one page opens with the skill file's Format sections in this order:

1. **Product Snapshot Dashboard (top).** Quantitative tiles ($170k ARR on flagged accounts, 45 days to the Pearson Co renewal, 3 unscoped promises, 3 P0 roadmap items), engineering capacity by pod, qualitative signals, and a theme-by-source grid.
2. **Priorities and Key Insights (below).** 4 ranked risks and decisions, 1 item on track, and the missing data.
3. **Show overall table.** Collapsed by default. 8 themes joined across all sources.
4. **Show source tables.** Collapsed by default. One table per document (38 items). Item numbers match the citations.

Top bar: **Restart** (back to the Sources screen to run the report again), **Mark draft as reviewed**, and **Send draft to PM team for review**, which unlocks only after the draft is marked as reviewed. It asks for RocketShip email addresses and shows what recipients get: the draft, watermarked "Draft for review". (Prototype: no email is actually sent.) The sidebar jumps to each section.

**Guardrails from the skill file:**
- Uses only the five allowed sources, and every claim cites its source document by its full name.
- Missing values show as `[no info available]`, for example the Acme Corp deal value and the owners of Q4 items. Juno doesn't fill them in.
- Conflicting sources are flagged, not resolved: two reps gave Acme Corp different answers on TikTok.
- Draft only. There is no way to publish or share outside RocketShip. The draft goes only to the internal PM team, and only after the Juno user reviews it. Juno can never send the draft on its own. A PM can send the draft after marking it as reviewed.

## Debrief

- **What worked:** Writing specific details of how the sources must be processed and turned into usable data.
- **What broke / felt like a toy:** How the guardrails from the skill file translate into how the user interacts with Juno.
- **What I'd change next pass:** Explore the information from the source documents and context files into detail before working on the skill file.
