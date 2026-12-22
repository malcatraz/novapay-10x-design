# NovaPay — AI-Agent-Driven 10× Architecture Options & Cost Model on AWS

**Role:** Cloud Architect

Hands-on engagement based on a real fintech scenario: three architecture options for ten times the growth of a payments
platform deployed in my own AWS account, designed and priced by directing a team of AI agents (Claude Code).

| (a) Keep the legacy server, bigger | (b) Retire it: serverless payouts | (c) (b) + a second region |
|---|---|---|
| ![a](design-a.png) | ![b](design-b.png) | ![c](design-c.png) |

## The problem
The CTO (the stakeholder in this scenario) expected ten times more merchants and asked for options with prices, in a
one-page brief. Every merchant payout depended on one legacy server: the serverless core scales by itself, that server
does not.

## What I did
- Turned the CTO's brief into a spec in the repository, had the agent ask the open questions back, and wrote
  "done when" checks I could verify.
- Made "read the brief first" a team rule in `CLAUDE.md`.
- Directed the `cloud-architect` agent to design and draw three options as code, side by side, read only.
- Directed the `cost-analyst` agent to price each option at today's size and at 10× from the AWS Price List, every
  unit price with its source and every assumption written down; challenged a number and checked it myself.
- Wrote a decision record (ADR, status "proposed") and a one-page recommendation for the CTO.
- Turned the procedure into a reusable skill, `/design-option`, and proved it repeats on a fourth option.

## Results
| Option | $/month at 1× | $/month at 10× | What it gives up |
|---|---|---|---|
| (a) Keep the legacy server, bigger | [$...] | [$...] | [still a single point of failure] |
| (b) Retire it: serverless payouts | [$...] | [$...] | [...] |
| (c) (b) + a second region | [$...] | [$...] | [...] |

(copy your numbers from `PRICES-1x-10x.md`; they depend on your region and your assumptions)

- **Recommendation:** [your option, in one sentence], recorded in an ADR with what we give up; the decision stays with
  the CTO.
- **A reusable skill:** `/design-option` designs, draws, prices at 1× and 10× and adds a new option to the decision
  record, the same way every time.

## Evidence
| What it shows | Screenshot |
|---|---|
| The brief and its "done when" | ![brief](01-brief-done-when.png) |
| The price table at 1× and 10× | ![prices](03-prices.png) |
| The decision record | ![adr](04-adr.png) |
| The one page for the CTO | ![page](05-one-page.png) |
| The skill | ![skill](06-skill.png) |

## How it works
1. The CTO's brief lives in the repository as a spec, with "done when" checks.
2. The agents read it first (a rule in `CLAUDE.md`), design, draw and price, read only.
3. I review each plan, challenge the numbers and approve.
4. The decision record and the one page go to the CTO; the procedure is saved as a skill.

## What I learned
- Ask before designing. Dana's answers set the 22:00 deadline, the $3,000 budget and the Checkout-only second region.
- Approve the assumptions before the prices, then challenge the numbers. Ask for the unit price, quantity, math and source.
- You recommend, the leader decides. That's why your ADRs say "proposed" and list what you give up.

## Stack
AWS (Lambda, API Gateway, DynamoDB, EventBridge Scheduler, CloudFront, EC2, Price List) · Python `diagrams` ·
Claude Code skills · AI agents · Git/GitHub

---
Malcolm Walker · https://www.linkedin.com/in/malcatraz/

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
