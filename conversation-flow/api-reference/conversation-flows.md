# Conversation Flows — API Reference

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/create-conversation-flow` | Create a new conversation flow |
| GET | `/get-conversation-flow/{flow_id}` | Get a conversation flow |
| PATCH | `/update-conversation-flow/{flow_id}` | Update a conversation flow |
| DELETE | `/delete-conversation-flow/{flow_id}` | Delete a conversation flow |
| GET | `/list-conversation-flows` | List all conversation flows |

All endpoints use base URL `https://api.retellai.com` with header `Authorization: Bearer $API_KEY`.

---

## Create Conversation Flow

```bash
curl -s -X POST "https://api.retellai.com/create-conversation-flow" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "global_prompt": "System prompt for all nodes...",
    "nodes": [...],
    "start_node_id": "start-greeting",
    "start_speaker": "agent",
    "model_choice": {
      "type": "cascading",
      "model": "gpt-4.1"
    }
  }'
```

**Response:**
```json
{
  "conversation_flow_id": "conversation_flow_abc123",
  "version": 1,
  "is_published": false,
  "global_prompt": "...",
  "nodes": [...],
  "start_node_id": "start-greeting",
  "start_speaker": "agent",
  "model_choice": {...}
}
```

---

## Get Conversation Flow

```bash
curl -s "https://api.retellai.com/get-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY"
```

Optional query param: `?version=N` to get a specific version.

---

## Update Conversation Flow

```bash
curl -s -X PATCH "https://api.retellai.com/update-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "global_prompt": "Updated prompt...",
    "nodes": [...]
  }'
```

**Important:** The `nodes` array is a full replacement. Send ALL nodes, not just changed ones.

---

## Delete Conversation Flow

```bash
curl -s -X DELETE "https://api.retellai.com/delete-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY"
```

---

## List Conversation Flows

```bash
curl -s "https://api.retellai.com/list-conversation-flows" \
  -H "Authorization: Bearer $API_KEY"
```

---

## Full Node Schema

### Conversation Node

```json
{
  "id": "node-unique-id",
  "type": "conversation",
  "name": "Human-Readable Name",
  "start_speaker": "agent",
  "instruction": {
    "type": "prompt",
    "text": "Instructions for the agent at this node..."
  },
  "edges": [
    {
      "id": "edge-unique-id",
      "destination_node_id": "next-node-id",
      "transition_condition": {
        "type": "prompt",
        "prompt": "When should this edge be taken..."
      }
    }
  ],
  "display_position": {
    "x": 0,
    "y": 0
  }
}
```

### Tool Call Node

```json
{
  "id": "node-transfer",
  "type": "tool_call",
  "name": "Transfer Call",
  "tool": {
    "type": "transfer_call",
    "transfer_destination": {
      "type": "phone",
      "number": "+15551234567"
    }
  },
  "edges": [
    {
      "id": "edge-transfer-failed",
      "destination_node_id": "node-fallback",
      "transition_condition": {
        "type": "prompt",
        "prompt": "Proceed if the transfer fails or line is busy."
      }
    }
  ],
  "display_position": {"x": 0, "y": 0}
}
```

### End Node

```json
{
  "id": "end-call",
  "type": "end",
  "name": "End Call",
  "instruction": {
    "type": "prompt",
    "text": "Warmly say goodbye and end the call."
  },
  "display_position": {"x": 0, "y": 0}
}
```

### Instruction Types

**Static Text** — Agent speaks this exactly:
```json
{
  "type": "static_text",
  "text": "Hi, thanks for calling. May I have your name?"
}
```

**Prompt** — Agent follows instructions with flexibility:
```json
{
  "type": "prompt",
  "text": "Ask the caller about their legal matter. Determine if it relates to trusts, wills, or estates."
}
```

### Edge Transition Conditions

**Prompt-based** (LLM evaluates):
```json
{
  "type": "prompt",
  "prompt": "Proceed if the caller's estate value is $250,000 or more."
}
```

## Flow-Level Configuration

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `global_prompt` | string | No | System prompt applied to all nodes |
| `nodes` | array | Yes | Array of node objects |
| `start_node_id` | string | Yes | ID of the first node in the flow |
| `start_speaker` | string | Yes | `"agent"` or `"user"` — who speaks first |
| `model_choice` | object | No | LLM model config |
| `tool_call_strict_mode` | boolean | No | Enforce strict tool params |
| `kb_config` | object | No | Knowledge base config |
| `is_published` | boolean | Read-only | Whether the flow is live |
| `version` | integer | Read-only | Current version number |

### Model Choice

```json
{
  "type": "cascading",
  "model": "gpt-4.1"
}
```

### Knowledge Base Config

```json
{
  "top_k": 3,
  "filter_score": 0.6
}
```

## Attaching a Flow to an Agent

A conversation flow is a response engine type. Attach it to an agent:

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

## Publishing

Flows have draft/published versioning like agents:

```bash
# Publish the current draft
curl -s -X POST "https://api.retellai.com/publish-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY"
```

Updates always modify the draft. Publishing creates a new version and a fresh draft.
