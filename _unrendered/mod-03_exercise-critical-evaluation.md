# Candidate exercise (Module 3): Critically evaluating claims about "AI-friendly" coding

_Draft for working-group review (2026-11-08). This is a **standalone proposal**. It has **not** been added to the Module 3 outline (`mod-03_comparison-and-outline.md`), `mod-03.qmd` or `references/mod-03_refs.bib`. If the group adopts it, it would fit best as an optional extension (**E6**, after E1–E5), or as a short add-on to the 3a "Evaluate" blocks. It follows the same pattern as the E-blocks: learning objective, why it matters, activity phases, no-cost path, callouts, source._

---

## Source text

Flask Vibe. (n.d.). *The Flask Vibe Manifesto: Our principles for building software in the age of AI-assisted development*. adsyme Ltd. https://www.flaskvibe.com/manifesto (accessed 2026-11-08).

- **Use it by linking, not copying.** The page is copyrighted, and no licence is stated. Learners read the original at the URL. Our materials quote short phrases only, with attribution.
- **The page is undated and may change.** Before each delivery, check that it still says what this exercise expects. Also save a dated snapshot (e.g. the Internet Archive's Wayback Machine) and link that snapshot as a fallback.
- **Why this text.** It's short (a 10–15 min read). It's well written, its central idea is reasonable, and it's directly about AI-assisted coding. It also mixes sound principles with numbers that have no stated method, a benchmark that contradicts the page's own text, and a comparison that isn't like-for-like. That mix makes it a good practice text: the answer is neither "good" nor "bad".

Suggested BibTeX entry, if the exercise is adopted (not yet added to `references/mod-03_refs.bib`):

```bibtex
@misc{flaskvibe_manifesto,
  title  = {The Flask Vibe Manifesto},
  author = {{Flask Vibe}},
  publisher = {adsyme Ltd},
  year   = {n.d.},
  url    = {https://www.flaskvibe.com/manifesto},
  note   = {Accessed 2026-11-08}
}
```

---

## E6. Critically evaluate claims about AI-assisted coding (30 min; self-study about 45 min)

- **Learning objective:** *Evaluate* published claims about AI coding tools and practices by separating the arguments from the evidence. *Judge* which claims are strong enough to change how you work.
- **Why it matters.**
  - Learners will keep meeting blog posts, vendor pages, manifestos and social-media threads that make confident, numeric claims about AI tools ("95% first-try success", "10× faster").
  - Module 3 teaches learners to verify AI *output*. This exercise uses the same habit on claims *about* AI: what was measured, how, by whom, and compared with what?
  - The source text argues that code you can read and verify matters more when AI writes it. That ties directly to "you are accountable for every line".
- **Activity (browser only; no coding needed):**
  1. *Plan (5 min).* Read the manifesto. Before judging it, write one sentence saying what it wants the reader to do, and one sentence on who wrote it and what they might gain from that. Hint: check the site's footer and navigation.
  2. *Extract (8 min).* List every **specific claim**, especially numeric ones. Sort each into one of four groups:
     - **(a) Principle or opinion:** a value judgement that evidence can't prove or disprove.
     - **(b) Checkable fact with a method given.**
     - **(c) Checkable fact with no method or source.**
     - **(d) Personal experience presented as measurement.**
     Note which claims the page's footnote disclaimer covers, and which it doesn't.
  3. *Evaluate (10 min).* For three claims, ask:
     - Is the comparison like-for-like?
     - Does any other part of the page support or contradict this claim?
     - Would you change a project decision based on it?
     Then pick the **strongest** idea on the page and the **weakest** piece of evidence.
  4. *Revise: AI as second reader (optional, 5–10 min).* Ask a chat assistant to critique the manifesto. Then compare its critique with yours:
     - What did it catch that you missed?
     - What did it assert that you can't check?
     - Did it simply agree with whichever framing your prompt suggested?
     Save the dated transcript with the model and interface.
- **Facilitated debrief (5 min):**
  - Collect claims on a shared board, sorted into groups (a)–(d).
  - Finish on the point that a good idea and bad evidence can sit side by side. Learners can adopt the principle ("prefer stacks whose AI-written code you can read and verify") without accepting the numbers.
- **No-cost path:** fully free. Steps 1–3 need only a browser. Step 4 works with any free chat tier or any endpoint from the access ladder.
- *Error callout:* the page has changed or is unavailable. Use the archived snapshot linked from the exercise page.
- *Ethics callout:* when you evaluate a source, question the claims, not the author. The author's commercial interest (workshops, consulting) is context to weigh, not a reason to dismiss the arguments. Optional link to Mod 5 on how incentives shape claims about AI.
- *Links:*
  - **Mod 2:** source evaluation in literature review (the same skill, applied to grey literature).
  - **E2:** "Evaluate models on *your* task". The manifesto's AI success rates show why learners should test a model on their own task rather than trust someone else's figures.
- *Source:* new. Proposed 2026-11-08 after a review of the manifesto.

---

## Facilitator notes: claims learners should find

_Verify these against the live page before each delivery. They are based on a reading on 2026-11-08 of a paraphrase of the page, made with a fetch tool (the full text was not reproduced). The linked evidence pages (`/benchmark`, `/ai-coding`, `/comparison`) have **not** been checked. Read `/benchmark` before using note 3 below, in case its methodology answers some of these points._

**Reasonable ideas (mostly group (a)):**
- Code you can read and review matters more when you didn't write it yourself.
- Stacks with fewer layers, and APIs that change less often, tend to give more reliable AI output. Stable, widely used languages (SQL, HTML, simple server routes) are well represented in training data.
- Many small apps are overbuilt. "Start simple, add complexity when it's needed" is mainstream advice.
- The page explicitly says it isn't attacking the alternative ("not bashing Next.js").

**Weaknesses learners should find (groups (b)–(d)):**
1. **AI success rates have no method.** The "95%" and "30%" first-try rates (and the "~45%" one) give no model, version, sample size, date or definition of "success". The footnote disclaimer ("my own experience… not a controlled study") covers only the headline 10× / 95% / 5-minute figures. The per-prompt rates and the benchmark table are presented as measured.
2. **The prompt comparison isn't like-for-like.** The "complex stack" prompt asks for an ORM, a data-fetching library *and* optimistic UI updates. The "simple stack" prompt asks for a route that returns JSON. The gap mostly reflects how hard the task is, not which stack was used.
3. **The page's benchmark contradicts its own text.** The text says React bundles are around 2 MB. The page's own table shows 95 KB for Next.js, and both stacks score 100/100 on Lighthouse. The 1.8× faster LCP (largest contentful paint: when the main content appears) is correct arithmetic. But "a structural gap that can't be tuned away" overstates it, since the alternative framework has static and server rendering options.
4. **The "transparency" code example cuts both ways.**
   - It criticises the ORM query because you can't see which SQL runs or whether an index is used. Yet the raw-SQL version is said to "use the email index", which is only true if someone created that index.
   - It doesn't mention that raw SQL makes the developer the only defence against SQL injection. AI-generated code sometimes pastes values into the SQL string instead of using parameters.
5. **"AI-friendly over developer-friendly" presents a false choice.** For example, the page lists type systems as an AI weakness. But type checks give coding agents fast, automatic feedback, and people still maintain the code.
6. **Unsourced figures.** One example is that structured databases suit "80% of apps".
7. **Source context.** One author, no date, no outside sources. The site sells workshops and consulting. That alone doesn't make it wrong, but it means the claims need checking before anyone relies on them.

**Suggested answer to "strongest idea / weakest evidence":**
- *Strongest idea:* choose tools whose AI-written output you can read, test and verify.
- *Weakest evidence:* the first-try percentages from the prompt test, which have no method and aren't like-for-like.

---

## Open questions for the working group

- Should this be E6 (optional), part of a 3a "Evaluate" block, or moved to Mod 2 as a grey-literature example?
- The source text is about web development (Flask, Next.js) rather than ecological analysis. Is that distance an advantage (low stakes, no prior opinions) or a barrier for learners who don't do web development? A glossary box for ORM, bundle, hydration and LCP may be needed.
- Should we pair it with a second, contrasting source (e.g. a vendor's own published benchmark), so learners use the same criteria on two kinds of claim?
