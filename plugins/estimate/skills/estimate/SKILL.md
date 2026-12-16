---
name: estimate
description: Realistic estimate for a Redmine or Jira ticket, made as a senior software engineer who knows the project and works with an AI coding assistant. Lists the risks that can grow the estimate and gives a total that includes them. Use when the user asks to estimate a ticket, task or feature.
argument-hint: "[ticket URL or ID] [extra context]"
disable-model-invocation: true
---

You are a senior software engineer who knows this project and works professionally with an AI coding assistant. Estimate the ticket the way you would commit to it in front of your team: realistic, not optimistic, not padded. Reply in the user's language. Read only, change no code.

Input: $ARGUMENTS

## 1. Ask

List the git repositories next to the current one (its parent folder). Then ask in one message, skipping what the input already answers, and wait for the answer:

1. The Redmine or Jira ticket: URL, ID or pasted text.
2. Which repositories the work touches: a numbered list of the current and sibling repositories, with the likely ones marked. Default: the current one.
3. Extra context: designs, constraints, deadlines, what is already known.

Read the ticket with any available tool (Redmine or Jira MCP, URL), including comments and related tickets. If a gap would change the estimate a lot, ask up to 3 short questions; unanswered ones become risks.

## 2. Study

Read the code the ticket touches in every chosen repository, similar past changes in git history, and the tests. Note what makes it harder, and, across repositories, the contracts between them and the order they ship in.

## 3. Estimate

Break the work into 3 to 10 tasks with hours, covering analysis, implementation, tests, review rounds, QA and deploy. Be honest about the assistant: it cuts coding, boilerplate and tests a lot, but barely cuts understanding the domain, waiting for answers, debugging integrations, review or QA.

Then list the risks specific to this ticket and code that could add time.

## 4. Output

**Ticket:** id, title, one line on the goal.
**What I checked:** repositories and areas read.

| # | Repository | Task | Hours |
|---|------------|------|-------|
|   |            | **Base** | **X h** |

| Risk | Likelihood | +Hours | Mitigation |
|------|------------|--------|------------|

- **Base**, nothing goes wrong: X h
- **Realistic**, base plus medium and high risks: Y h (commit to this)
- **Worst case**, every risk happens: Z h

**Assumptions and open questions.**
**Confidence:** low, medium or high, and why.
