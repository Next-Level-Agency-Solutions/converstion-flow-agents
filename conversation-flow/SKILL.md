---
name: conversation-flow
description: Build and deploy Retell AI conversation flow agents — node-based voice agent graphs with branching logic, decision gates, and disqualification paths. Use when creating structured intake agents, qualifying flows, or multi-path voice experiences.
user-invocable: true
---

# Conversation Flow Builder — Claude Code Skill

Build node-based conversation flow agents on Retell AI. Conversation flows give you deterministic control over agent behavior — each node is a step in the conversation, with edges defining transitions based on caller responses.

## When to Use Conversation Flows vs Single-Prompt

| Use Case | Approach |
|----------|----------|
| Strict qualification gates (must ask A before B) | **Conversation Flow** |
| Dynamic re-evaluation when caller corrects themselves | Single-Prompt LLM |
| Regulatory/compliance requirements on question order | **Conversation Flow** |
| Short, simple call flows (<10 steps) | Single-Prompt LLM |
| Complex branching with multiple exit paths | **Conversation Flow** |
| Flexible, natural conversation | Single-Prompt LLM |

## How to Use This Skill

**Invocation:** `/conversation-flow <command>`

Examples:
```
/conversation-flow build an intake agent for a law firm with 8 qualifying gates
/conversation-flow add a disqualification path for out-of-area callers
/conversation-flow deploy flow to agent agent_abc123
```

## Step 0: Authenticate

Every Retell API call requires an API key.

```bash
# Read from your config
API_KEY=$(python3 -c "import json; c=json.load(open('$HOME/.config/targetdial/clients.json')); print(c['CLIENT_NAME']['retell_api_key'])")
```

Or set directly:
```bash
API_KEY="key_your_retell_api_key"
```

## Core Concepts

### Flow Structure

A conversation flow is a directed graph of **nodes** connected by **edges**.

```
Start Node
    ↓
Conversation Node (ask questions)
    ↓ (edge: condition met)
Decision Node (branch based on response)
    ├─ Edge A → Next qualification step
    ├─ Edge B → Disqualification exit
    └─ Edge C → Special handling path
    ↓
... more nodes ...
    ↓
End Node (hang up)
```

### Node Types

| Type | Purpose | Has Edges? |
|------|---------|------------|
| `conversation` | Ask questions, gather info, have dialogue | Yes |
| `end` | Terminate the call | No |
| `function` | Execute a tool (API call) | Yes |
| `code` | Run JavaScript code | Yes |
| `transfer_call` | Transfer to another phone number | Yes (failure) |
| `press_digit` | Press DTMF digits (IVR navigation) | Yes |
| `branch` | Conditional routing without conversation | Yes |
| `sms` | Send a text message | Yes (success/fail) |
| `extract_dynamic_variables` | Extract structured data from conversation | Yes |
| `agent_swap` | Swap to a different agent mid-call | Yes (failure) |
| `mcp` | Call an MCP server tool | Yes |
| `component` | Execute a reusable sub-flow | Yes |
| `bridge_transfer` | Bridge in warm transfer | No |
| `cancel_transfer` | Cancel a warm transfer | No |

See `api-reference/conversation-flows.md` for full schemas of every node type.

### Instruction Types

Each node has an `instruction` that tells the agent what to do:

| Type | Use Case |
|------|----------|
| `static_text` | Agent speaks exact text (greeting, scripted messages) |
| `prompt` | Agent follows a prompt with flexibility (most nodes) |

### Edge Conditions

Edges define when to move to the next node. Each edge has a `transition_condition`:

```json
{
  "type": "prompt",
  "prompt": "Proceed if the caller confirms they are in one of the 24 served counties"
}
```

The condition is evaluated by the LLM after each caller turn. When multiple edges exist on a node, the LLM picks the best match.

## Building a Flow

### Step 1: Design the Node Graph

Before writing any code, plan your nodes:

1. **Map the happy path** — What's the ideal conversation from start to finish?
2. **Identify decision points** — Where does the conversation branch?
3. **Define exit paths** — Where can a caller be disqualified or redirected?
4. **Plan the node IDs** — Use descriptive IDs like `node-practice-area`, `dq-wrong-area`

### Step 2: Create the Flow Payload

```python
import json, urllib.request

API_KEY = "key_your_api_key"
FLOW_ID = "conversation_flow_abc123"  # From existing flow, or create new

# Global prompt applies to ALL nodes
GLOBAL_PROMPT = """You are a warm, professional intake specialist for [Company].
Your role is to gather information while being sensitive to the caller's situation.

## Communication Style
- Speak naturally, like a compassionate receptionist
- Ask one question at a time
- If a caller volunteers info that answers upcoming questions, acknowledge it
- Use short, clear responses (1-3 sentences max)
"""

nodes = []

# Start node (always first)
nodes.append({
    "id": "start-greeting",
    "type": "conversation",
    "name": "Greeting",
    "start_speaker": "agent",
    "instruction": {
        "type": "static_text",
        "text": "Hi, thanks for calling [Company]. I'm here to help with your inquiry. May I have your full name?"
    },
    "edges": [{
        "id": "edge-greeting-to-next",
        "destination_node_id": "node-next-step",
        "transition_condition": {
            "type": "prompt",
            "prompt": "Proceed once the caller has provided their full name."
        }
    }],
    "display_position": {"x": 0, "y": 0}
})

# Decision node (multiple edges = branching)
nodes.append({
    "id": "node-qualification",
    "type": "conversation",
    "name": "Qualification Check",
    "instruction": {
        "type": "prompt",
        "text": "Ask the caller about their situation to determine if it fits our services."
    },
    "edges": [
        {
            "id": "edge-qualified",
            "destination_node_id": "node-full-intake",
            "transition_condition": {
                "type": "prompt",
                "prompt": "Proceed if the caller's matter fits our services."
            }
        },
        {
            "id": "edge-disqualified",
            "destination_node_id": "dq-wrong-fit",
            "transition_condition": {
                "type": "prompt",
                "prompt": "Proceed if the caller's matter clearly does NOT fit our services."
            }
        }
    ],
    "display_position": {"x": 600, "y": 0}
})

# Disqualification exit
nodes.append({
    "id": "dq-wrong-fit",
    "type": "conversation",
    "name": "DQ: Wrong Fit",
    "instruction": {
        "type": "prompt",
        "text": "Politely let the caller know this isn't the right fit. Provide a referral resource. Be warm and empathetic."
    },
    "edges": [{
        "id": "edge-dq-to-end",
        "destination_node_id": "end-call",
        "transition_condition": {
            "type": "prompt",
            "prompt": "Proceed after delivering the referral and the caller acknowledges."
        }
    }],
    "display_position": {"x": 600, "y": 400}
})

# End node (shared — multiple paths can lead here)
nodes.append({
    "id": "end-call",
    "type": "end",
    "name": "End Call",
    "instruction": {
        "type": "prompt",
        "text": "Warmly say goodbye and end the call."
    },
    "display_position": {"x": 1200, "y": 0}
})

# Build the payload
flow_payload = {
    "global_prompt": GLOBAL_PROMPT,
    "nodes": nodes,
    "start_node_id": "start-greeting",
    "start_speaker": "agent",
    "model_choice": {
        "type": "cascading",
        "model": "gpt-4.1"
    },
    "tool_call_strict_mode": True
}
```

### Step 3: Deploy to Retell

#### Create a New Conversation Flow

```bash
curl -s -X POST "https://api.retellai.com/create-conversation-flow" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "$FLOW_PAYLOAD"
```

Returns `conversation_flow_id` — save this.

#### Update an Existing Flow

```bash
curl -s -X PATCH "https://api.retellai.com/update-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "$FLOW_PAYLOAD"
```

#### Attach Flow to an Agent

```bash
curl -s -X PATCH "https://api.retellai.com/update-agent/$AGENT_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "response_engine": {
      "type": "conversation-flow",
      "conversation_flow_id": "'$FLOW_ID'"
    }
  }'
```

## Node Patterns

### Linear Chain
```
A → B → C → D → End
```
Each node has one edge to the next. Simple intake forms.

### Decision Gate (2-way branch)
```
Question → Qualified → Continue
         → Disqualified → Exit + Referral → End
```
Node has 2 edges with opposite conditions.

### Decision Gate (3-way branch)
```
Practice Area? → Estate/Trust → Continue
              → PI/WD → Special Capture → End
              → Other → Wrong Area Exit → End
```
Node has 3 edges. LLM picks the best match.

### Shared End Node
Multiple DQ paths can all point to the same `end` node:
```
DQ: Wrong Area ──→ End Call
DQ: Out of Area ──→ End Call
DQ: Low Assets ───→ End Call
Closing ──────────→ End Call
```

### Tool Call Node (Transfer)
```json
{
    "id": "node-transfer",
    "type": "tool_call",
    "name": "Transfer to Staff",
    "tool": {
        "type": "transfer_call",
        "transfer_destination": {
            "type": "phone",
            "number": "+19163133033"
        }
    },
    "edges": [{
        "id": "edge-transfer-failed",
        "destination_node_id": "node-transfer-fallback",
        "transition_condition": {
            "type": "prompt",
            "prompt": "Proceed if the transfer fails or the line is busy."
        }
    }]
}
```

## Model Choice Options

```json
{
    "type": "cascading",
    "model": "gpt-4.1"
}
```

Available models: `gpt-4.1`, `gpt-4.1-mini`, `gpt-5`, `gpt-5-mini`, `claude-4.5-sonnet`, `claude-4.5-haiku`, `gemini-2.5-flash`

The `cascading` type uses the specified model as primary with automatic fallback.

## Flow Configuration Options

| Field | Type | Description |
|-------|------|-------------|
| `global_prompt` | string | Prompt applied to ALL nodes (tone, style, rules) |
| `nodes` | array | The node graph |
| `start_node_id` | string | ID of the first node |
| `start_speaker` | `"agent"` or `"user"` | Who speaks first |
| `model_choice` | object | LLM model configuration |
| `tool_call_strict_mode` | boolean | Enforce strict tool parameter validation |
| `kb_config` | object | Knowledge base settings (`top_k`, `filter_score`) |

## Node Schema

```json
{
    "id": "unique-node-id",
    "type": "conversation | tool_call | end",
    "name": "Human-readable name",
    "instruction": {
        "type": "static_text | prompt",
        "text": "What the agent does at this node"
    },
    "edges": [
        {
            "id": "unique-edge-id",
            "destination_node_id": "target-node-id",
            "transition_condition": {
                "type": "prompt",
                "prompt": "When to follow this edge"
            }
        }
    ],
    "display_position": {"x": 0, "y": 0}
}
```

## Best Practices

### Node Design
- **One topic per node** — Don't ask 5 questions in one node. Break them up.
- **Use `static_text` for greetings** — Ensures consistent opening every time.
- **Use `prompt` for everything else** — Gives the agent flexibility to adapt.
- **Keep instruction text clear** — The LLM follows these literally.

### Edge Design
- **Make conditions mutually exclusive** — If node has 2+ edges, conditions should not overlap.
- **Be specific in conditions** — "Proceed if estate value is $250,000 or more" not "Proceed if qualified."
- **Order edges by likelihood** — Most common path first.
- **Include examples in conditions** — Helps the LLM make better decisions.

### DQ Paths
- **Always provide referral resources** — Don't just hang up on disqualified callers.
- **Be empathetic in DQ nodes** — "I understand this is disappointing" goes a long way.
- **Ask "Is there anything else?"** before ending — Catches edge cases.

### Global Prompt
- **Set tone and style here** — Not in individual nodes.
- **Include word substitutions** — e.g., "Instead of 'prove' use 'support'"
- **Define caller state adaptation** — How to handle grieving, frustrated, anxious callers.
- **List geographic/domain constraints** — Counties served, practice areas, etc.

### Display Positions
- **Main flow:** Increment x by 600 per node, keep y at 0.
- **DQ branches:** Same x as the decision node, y at 400.
- **Parallel paths:** Offset y by 400 between paths.

## Post-Call Analysis

After deploying the conversation flow, configure post-call analysis on the **agent** (not the flow):

```bash
curl -s -X PATCH "https://api.retellai.com/update-agent/$AGENT_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "post_call_analysis_data": [
        {
            "type": "enum",
            "name": "classification",
            "description": "Classify this call based on the conversation...",
            "choices": ["qualified", "disqualified", "needs_review"]
        },
        {
            "type": "string",
            "name": "summary",
            "description": "Detailed summary of the call for review..."
        }
    ]
  }'
```

### Field Types

| Type | Description |
|------|-------------|
| `string` | Free-text extraction |
| `enum` | One of predefined choices |
| `number` | Numeric value |
| `boolean` | True/false |

## Common Pitfalls

1. **Forgetting `start_speaker: "agent"`** — Without this, the agent waits silently for the caller to speak first.
2. **Circular edges** — Node A → B → A creates an infinite loop. Always move forward.
3. **Missing end nodes** — Every path must eventually reach an `end` node or the call hangs.
4. **Overlapping edge conditions** — If two edges could both match, the LLM picks unpredictably. Make conditions exclusive.
5. **Too many questions per node** — Callers get overwhelmed. One topic per node.
6. **Not testing DQ paths** — Test every exit path, not just the happy path.
7. **Hardcoded dates/times** — Use `{{current_time/America_Los_Angeles}}` dynamic variable instead.
8. **Giant nodes** — If a node instruction is >500 words, break it into multiple nodes.
