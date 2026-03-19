# Conversation Flow Builder — Claude Code Skill

A Claude Code skill for building and deploying **Retell AI conversation flow agents** — node-based voice agent graphs with branching logic, decision gates, and disqualification paths.

> From the video: [I Built a $12,500 Voice AI Agent From a Single Meeting Recording](https://youtube.com/@targetdial)

## What This Does

When you install this skill, Claude Code learns how to:

- Design node-based conversation flows with branching logic
- Build qualification gates (practice area, geography, timeline, asset value, etc.)
- Create disqualification exit paths with referral resources
- Deploy flows to Retell AI via the API
- Configure post-call analysis for lead classification
- Set up call transfers to staff extensions

## Installation

```bash
cp -r conversation-flow ~/.claude/skills/conversation-flow
```

Or clone directly:

```bash
git clone https://github.com/TargetDial/conversation-flow-skill.git
cp -r conversation-flow-skill/conversation-flow ~/.claude/skills/conversation-flow
```

## Setup

1. Get your API key from [Retell AI Dashboard](https://www.retellai.com/)
2. Set it as a variable or in your config:

```bash
API_KEY="key_your_retell_api_key"
```

## Usage

Once installed, invoke with `/conversation-flow` in Claude Code:

```
/conversation-flow build an intake agent for a dental practice
/conversation-flow create a 5-gate qualification flow for a law firm
/conversation-flow add an elder abuse screening node after the fiduciary check
```

## What's Inside

```
conversation-flow/
  SKILL.md                           # Main skill — patterns, best practices, deployment
  api-reference/
    conversation-flows.md            # Full API reference — CRUD, schemas, publishing
```

## Key Features

- **Node graph patterns** — Linear chains, 2-way and 3-way decision gates, shared end nodes, tool call nodes
- **Production-tested templates** — Greeting → qualification → full intake → closing patterns
- **DQ path design** — Empathetic disqualification with referral resources
- **Post-call analysis** — Classify calls into tiers with structured field extraction
- **Global prompt patterns** — Trauma-informed language, caller state adaptation, word substitutions
- **Pitfalls documented** — Circular edges, overlapping conditions, missing end nodes, and more

## Example: Law Firm Intake Flow

```
Greeting → Practice Area? → County? → Timeline? → Estate Value? → Representation? → Full Intake → Closing → End
                ↓               ↓          ↓            ↓               ↓
           DQ: Wrong Area  DQ: Out of  DQ: Statute  DQ: Low Assets  DQ: Already
                           Area        of Limits                    Represented
```

Each decision gate has 2-3 edges with specific conditions. Disqualified callers get warm referrals. Qualified callers proceed to detailed intake.

## Pair With

- [Retell AI Skill](https://github.com/TargetDial/retell-ai-skill) — Agent configuration, voice settings, LLM management
- [GHL Skill](https://github.com/TargetDial/ghl-skill) — Route qualified leads into GoHighLevel CRM

## Community

Join us on YouTube for voice AI tutorials and live builds.

[TargetDial on YouTube](https://youtube.com/@targetdial)

## License

MIT
