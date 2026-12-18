# Prototype · Juno

> Module 2 · Prototype the Idea Worth Building. The working build that tests your idea, made with your build tool of choice.

## Prototype link

https://claude.ai/artifact/6E2SSXWkn3XeVqEu5YqZuv (private until shared from its page)

Source: [`daily-report.html`](daily-report.html). Open it in any browser. It needs no build step and runs on sample data.

## What it demonstrates

**One flow: a PM opens Juno's daily brief for their product area and sees the 3–5 issues professional services (PS) raised and the 3–5 customer insights found in Slack that most need attention today. Every item is cited and ranked transparently, and the brief comes as a Slack-ready draft.**

- **Product area filter.** Integrations and Analytics dashboards. Each area has its own Slack signals.
- **Look-back window.** 24 hours, 3 days or 7 days. Choosing "24 hours" shows what's new since yesterday's brief.
- **Two ranked lists, top 3 or top 5:**
  - *PS issues* from #ps-escalations and #ps-delivery, ranked by severity × recency, plus the number of distinct accounts.
  - *Customer insights* from #customer-feedback, #cs-voice-of-customer and shared customer channels, ranked by type (churn risk > pain point > feature request > praise) × recency, plus account reach.
- **Each item shows:** a severity or type tag, a trend (New, Rising or Ongoing), how many mentions and accounts, a suggested next step, an owner (or "unknown"), and citations to a Jira key and Slack messages. It expands to show the raw evidence messages.
- **Skill-file guardrails, made visible:**
  - Ambiguous threads go to **Needs clarification** instead of being guessed at.
  - Contract, legal and regulator threads go to **Handed to the human PM** and are never ranked.
  - The Slack text is labelled **DRAFT, NOT SENT**. Juno copies it but never posts it.
- **Transparency.** The "How Juno ranks items" section explains the scoring. The raw signal table shows every message Juno read and where it filed each one.

## The prompt behind it (daily variant of the M1 skill)

The prototype hard-codes the clustering a model would do, so the ranking and layout can be tested before any connector work. This prompt is what the production version would run each morning:

```
Role: You are Juno PM, an AI Associate PM. Risk watchdog, not an executor.

Task: Build today's daily brief for the product area <AREA>, covering
Slack messages from the last <N> hours in:
  PS channels:       #ps-escalations, #ps-delivery, implementation threads
  Customer channels: #customer-feedback, #cs-voice-of-customer, shared customer channels
1. Classify each message: PS issue, customer insight, needs clarification,
   or handoff (contracts, legal, regulator).
2. Group messages about the same problem into one theme. Count mentions and
   distinct accounts.
3. Score each theme:
   recency weight (<=24h 1.0, <=72h 0.6, older 0.3)
     × (PS severity High 3 / Med 2 / Low 1, or insight type: churn risk 3 /
        pain point 2 / feature request 1.5 / praise 1)
   + 1.5 per distinct account.
4. Return the top 3–5 PS issues and top 3–5 customer insights. Tag each as
   New (first seen within 24h), Rising (more mentions in the last 24h than the
   48h before) or Ongoing.

Constraints: Cite a Slack thread link or Jira key for every item. Write
"unknown" rather than guessing an owner, number or date. Never invent customer
names, ARR or contract terms. Mark the output DRAFT, NOT SENT; never post.

Format:
*Juno daily brief · <AREA> · <YYYY-MM-DD>*  _DRAFT, NOT SENT_
Sources: <n> Slack threads across <n> channels · Coverage gaps: <list or none>
*Top PS issues*        1–5: <issue> (<severity>, <trend>, <n> accts). Next: <action> [citations]
*Top customer insights* 1–5: <insight> (<type>, <trend>, <n> accts). Next: <action> [citations]
*Needs clarification*  • <question> — ask <channel> [citation]
*Handed to human PM*   • <topic> — reason [citation]
```

## Debrief

- **What worked:** Scoring PS issues and customer insights separately keeps a noisy feature request from drowning out a high-severity escalation. Counting distinct accounts stops one customer who posts a lot from dominating the list. The New and Rising tags make a daily cadence useful instead of repetitive.
- **What broke / felt like a toy:** The themes and their wording are hard-coded. The real risk is whether a model groups messages consistently from one day to the next. The ranking weights are guesses, not yet checked against what PMs actually act on. The data is sample data, not real Slack or Jira.
- **What I'd change next pass:** Connect Slack read-only for one real channel and one product area. Let the model do the grouping, with a "same issue as yesterday" memory. Have one PM label a week of briefs to tune the weights, which feeds the M5 rubric. Add a feedback control on each item ("useful" / "not mine") to learn the product-area boundary.

## Audit fixes (Module 3)

These changes close the gaps listed in [`03-harness-prd/prd.md`](../03-harness-prd/prd.md):

- **Sources panel.** Shows each source's status. Sources that aren't connected appear in the draft's "Coverage gaps" line. A prototype-only switch simulates an unreachable Slack source or a model timeout at 30 seconds, so you can see the error states.
- **Error states.** A failed source or model call shows an error banner and error rows, which look different from an empty result. If the model fails, no draft is produced and nothing is saved.
- **Checks before this brief ships.** Every ranked item must have a citation, or it is left out. Items whose owner or Jira key is "unknown" are flagged for the PM to review.
- **Write and send.** "Save private draft" is an automatic, private write. "Review and approve for posting" shows the exact text before Juno copies it. Juno never posts, and posting to shared customer channels is blocked.
- **Memory and feedback.** Each brief's ranked theme IDs are saved per product area. "Useful" and "Not mine" on each item let the PM override the ranking, and hidden items can be restored. Everything expires after one year. In the prototype, this is stored in the browser.
