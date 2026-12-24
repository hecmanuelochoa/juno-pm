# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

**Juno AI PM prototype** (HTML mock-up, opens in any browser):
https://hecmanuelochoa.github.io/juno-pm/02-prototype/juno-prototype.html

Source: [`juno-prototype.html`](juno-prototype.html). It follows the skill file in [`01-prompting/skill-file.md`](../01-prompting/skill-file.md) and uses only the five documents in [`Source documents_context files`](Source%20documents_context%20files).

Earlier versions:
- Low-fi wireframe of the same flow: [`prototype.html`](prototype.html) (https://hecmanuelochoa.github.io/juno-pm/02-prototype/prototype.html)
- First concept, a feedback review console: [`juno-prototype.dc.html`](juno-prototype.dc.html) (runs only inside the Claude Design viewer)

## What it demonstrates

**The flow it proves:** on the Sources screen, a PM clicks **Run analysis**. Juno then reads the five RocketShip source documents and builds one table per source, using shared columns (Theme, Priority, Account, Owner) so the tables can be joined. It joins them by theme into an overall table and drafts a ranked summary of the risks and decisions that most deserve attention. Every claim cites its source line, for example `[PIP-1]`. Nothing can be shared until a PM marks the draft reviewed.

After the run, the report opens on the Summary. The sidebar has four report views, matching the skill file's Format section:

1. **Summary.** 4 ranked risks and decisions, 1 item on track, and the missing data, each with citations.
2. **Dashboard.** Quantitative tiles ($170k ARR on flagged accounts, 45 days to the Pearson Co renewal, 3 unscoped promises, 3 P0 roadmap items), engineering capacity by pod, a theme-by-source matrix, and qualitative signals.
3. **Overall table.** 8 themes joined across all sources.
4. **Source tables.** One table per document (9, 10, 8, 5 and 6 line items).

**Guardrails from the skill file:**
- Uses only the five allowed sources, and every claim is cited.
- Missing values show as `[no info available]`, for example the Acme Corp deal value and the owners of Q4 items. Juno doesn't fill them in.
- Conflicting sources are flagged, not resolved: two reps gave Acme Corp different answers on TikTok.
- Draft only. "Share with PM team (internal)" unlocks only after "Mark as reviewed by PM". "Publish externally" is always blocked.

## Debrief

- **What worked:** _____
- **What broke / felt like a toy:** _____
- **What I'd change next pass:** _____
