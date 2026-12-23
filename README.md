# AI Product Teardown: Perplexity AI (Citation & Trust UX)

## 1. Product Overview & Core Job-to-be-Done
Perplexity replaces multi-tab search with direct, cited answers. Its core promise is **verifiable speed**—giving users an answer fast while letting them check the source in one click.

## 2. What Works Well (Product Strengths)
- **Inline Citations:** Numbered source badges reduce "trust anxiety" compared to standard chatbots.
- **Progressive Disclosure:** Shows the retrieval steps ("Searching → Reading sources → Answering"), which makes 3–5 second latency feel productive instead of slow.
- **Low-Friction Follow-ups:** Suggested follow-up questions keep users in the discovery loop without forcing them to engineer prompts.

## 3. Where It Breaks (Failure Modes Observed)
1. **Citation-Claim Mismatch:** The model occasionally attaches a valid-looking source link to a sentence that the source does not actually support (subtle hallucination).
2. **Low-Quality Source Pollution:** SEO blogs and Reddit threads sometimes get weighted equally with primary documentation or research papers.
3. **Overconfident Tone on Ambiguity:** When sources disagree, the summary often picks one side instead of flagging the conflict.

## 4. Mini-PRD: "Source Confidence & Conflict Flag" (V1)
- **Target User:** Researchers, PMs, and analysts using Perplexity for high-stakes decisions.
- **Solution:**
  1. Add a lightweight verification pass (NLI / entailment check) that flags unsupported claims before rendering.
  2. Display a compact **"Sources Disagree"** banner when top-3 retrieved sources contain conflicting numbers or dates.
- **Success Metrics:**
  - *Primary:* Citation entailment accuracy ≥ 95% on a 100-query golden eval set.
  - *Guardrail:* Added p95 latency < 400ms; no drop in follow-up query rate.
- **Non-Goals (V1):** No full fact-checking of paywalled PDFs; no manual source-ranking controls for users.
