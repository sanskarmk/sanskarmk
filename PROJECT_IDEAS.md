# Projects worth putting on your GitHub

Your real work is in private company repos, so the goal is a small set of **public, original, polished** repos that show the same skills. Build 4–6, pin them, and give each a README with an architecture diagram, a demo GIF and a "how it works" section. A pinned repo with a good README beats ten empty ones.

Rule for all of these: **synthetic data only, and no client or employer code, names or configs.**

## Tier 1: pin these (highest signal for your target roles)

1. **mcp-starter-kit**
   A template for production MCP servers in Python: OAuth 2.0 / delegated auth, token refresh, retries and rate-limit handling, structured logging, tests, Dockerfile, CI. Include 2–3 example servers (e.g. a calendar one and a file-store one).
   *Shows:* the 44-server experience, distilled into something anyone can fork.

2. **agent-sandbox**
   A small library that runs LLM-generated Python safely: RestrictedPython, import allow-list, dunder-access blocking, CPU and memory limits, and a test suite of escape attempts that must all fail.
   *Shows:* security thinking applied to agents. This is rare and valued.

3. **prompt-injection-lab**
   A deliberately vulnerable agent plus a set of attacks (indirect injection via documents or emails, tool abuse) plus the defences you'd add (input and output guardrails, tool scoping, human approval). Write up findings as a threat model.
   *Shows:* the threat-modelling work you did on SOP-driven LLM features.

4. **agent-evals**
   A harness for evaluating agent workflows: deterministic assertions, LLM-as-judge rubrics, regression runs across prompt or model versions, and a report. You already explored this locally with LangSmith.
   *Shows:* you ship agents with measurable quality, not vibes.

## Tier 2: strong supporting repos

5. **doc-to-graph**: PDFs → extraction → Neo4j knowledge graph, plus a Cypher-backed Q&A agent. Use public documents (SEC filings, research papers).
6. **check-ocr-x9**: OCR pipeline for synthetic check images, a review UI, and X9 file export. Very niche, so it will stand out.
7. **human-in-the-loop-approvals**: reusable pattern for agent actions needing email or Slack approval, with escalation and an audit trail.
8. **claude-skills**: a collection of Agent Skills and Claude Code configs you actually use. It fits your Anthropic certifications and is cheap to start.

## Tier 3: breadth and personality

9. **Study notes as a site**: turn your BITS NLP, DRL and CV notebooks into a tidy "ml-notes" repo with runnable examples. You already have Study-DRL and NLP_Midsem; consolidate them and give them proper READMEs.
10. **memorialize-orders-bot**: the Cloudflare Workers plus Telegram order flow, scrubbed of secrets.
11. **aura-pos**: the offline-first Flask POS, once built (GST invoice numbering is a nice real-world detail).

## Cleanup on your existing profile

- **CV** (fork) and **sanskarmk** (profile repo) are pinned, but a fork of someone else's CV template isn't a signal. Unpin it.
- Rename `NLP_Midsem` / `NLP_Midsem2` to something descriptive, or archive them. Add a README to each.
- 43 repos is plenty. Archive the empty or stale ones so the pins carry the weight.

## Settings that matter

- Profile → Settings → **Include private contributions** on your contribution graph. Your 460 contributions are mostly company work, and this shows the activity without exposing anything.
- Add a profile photo-consistent bio, and set your **Cognida AI** employer and **Hyderabad** location (you already have both).
- Turn on **GitHub Sponsors / hireable** only if you want them; otherwise leave off.

## Suggested order

Start with 1 (mcp-starter-kit) and 2 (agent-sandbox). They're small, you already know the material, and together they tell a clear story. Then 3, 4, and pin all four.
