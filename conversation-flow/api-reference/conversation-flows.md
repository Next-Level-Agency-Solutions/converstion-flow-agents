# Conversation Flows — API Reference

Complete reference from the [official Retell AI docs](https://docs.retellai.com/api-references/create-conversation-flow).

## Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/create-conversation-flow` | Create a new conversation flow |
| GET | `/get-conversation-flow/{flow_id}` | Get a conversation flow |
| PATCH | `/update-conversation-flow/{flow_id}` | Update a conversation flow |
| DELETE | `/delete-conversation-flow/{flow_id}` | Delete a conversation flow |
| GET | `/list-conversation-flows` | List all conversation flows |
| POST | `/publish-conversation-flow/{flow_id}` | Publish current draft |

Base URL: `https://api.retellai.com`
Auth header: `Authorization: Bearer $API_KEY`

---

## Create Conversation Flow

```bash
curl -s -X POST "https://api.retellai.com/create-conversation-flow" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "$FLOW_PAYLOAD"
```

**Response (201):**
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

## Update Conversation Flow

```bash
curl -s -X PATCH "https://api.retellai.com/update-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d "$FLOW_PAYLOAD"
```

Optional query param: `?version=N` to update a specific version. Defaults to latest.

**Important:** The `nodes` array is a full replacement. Send ALL nodes, not just changed ones.

## Get Conversation Flow

```bash
curl -s "https://api.retellai.com/get-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY"
```

Optional: `?version=N` to get a specific version.

## Delete Conversation Flow

```bash
curl -s -X DELETE "https://api.retellai.com/delete-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY"
```

## List Conversation Flows

```bash
curl -s "https://api.retellai.com/list-conversation-flows" \
  -H "Authorization: Bearer $API_KEY"
```

## Publish

```bash
curl -s -X POST "https://api.retellai.com/publish-conversation-flow/$FLOW_ID" \
  -H "Authorization: Bearer $API_KEY"
```

Updates always modify the draft. Publishing creates a new version and a fresh draft.

---

## Flow-Level Schema

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `start_speaker` | `"user"` \| `"agent"` | Who speaks first |
| `model_choice` | ModelChoice | LLM model selection |
| `nodes` | ConversationFlowNode[] | Array of flow nodes |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `global_prompt` | string | Prompt applied to every node |
| `tools` | NodeTool[] | Global tools available in the flow |
| `components` | Component[] | Embedded local components (reusable sub-flows) |
| `start_node_id` | string | ID of the starting node |
| `default_dynamic_variables` | object | Default variable key-value pairs |
| `begin_tag_display_position` | {x, y} | Frontend display position |
| `mcps` | MCP[] | MCP server configurations |
| `is_transfer_llm` | boolean | Whether this flow is used for transfer LLM |
| `model_temperature` | number (0-1) | Controls randomness |
| `tool_call_strict_mode` | boolean | Strict mode for tool calls |
| `knowledge_base_ids` | string[] | RAG knowledge base IDs |
| `kb_config` | {top_k, filter_score} | KB retrieval config |
| `begin_after_user_silence_ms` | integer | Ms before agent speaks if waiting |

### Model Choice

```json
{
  "type": "cascading",
  "model": "gpt-4.1",
  "high_priority": false
}
```

**Available models:**
- OpenAI: `gpt-4.1`, `gpt-4.1-mini`, `gpt-4.1-nano`, `gpt-5`, `gpt-5.1`, `gpt-5.2`, `gpt-5.4`, `gpt-5-mini`, `gpt-5-nano`
- Anthropic: `claude-4.5-sonnet`, `claude-4.6-sonnet`, `claude-4.5-haiku`
- Google: `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-3.0-flash`

### KB Config

```json
{
  "top_k": 3,
  "filter_score": 0.6
}
```

`top_k`: 1-10, max chunks to retrieve. `filter_score`: 0-1, similarity threshold.

### MCP Server

```json
{
  "name": "my-mcp-server",
  "url": "https://my-server.com/mcp",
  "headers": {"Authorization": "Bearer token"},
  "query_params": {},
  "timeout_ms": 120000
}
```

---

## Node Types

A conversation flow node is one of **14 types**:

| Type | Purpose |
|------|---------|
| `conversation` | Ask questions, gather info, have dialogue |
| `end` | Terminate the call |
| `function` | Execute a tool (API call) |
| `code` | Run JavaScript code |
| `transfer_call` | Transfer to another phone number |
| `press_digit` | Press DTMF digits |
| `branch` | Conditional branching without conversation |
| `sms` | Send an SMS message |
| `extract_dynamic_variables` | Extract variables from conversation |
| `agent_swap` | Swap to a different agent mid-call |
| `mcp` | Call an MCP server tool |
| `component` | Execute a reusable sub-flow |
| `bridge_transfer` | Bridge transfer in warm transfer |
| `cancel_transfer` | Cancel a warm transfer |

---

## Conversation Node

The most common node type. Agent has a conversation with the caller at this step.

```json
{
  "id": "node-practice-area",
  "type": "conversation",
  "name": "Practice Area Check",
  "instruction": {
    "type": "prompt",
    "text": "Ask the caller about their legal matter..."
  },
  "edges": [
    {
      "id": "edge-qualified",
      "destination_node_id": "node-county-check",
      "transition_condition": {
        "type": "prompt",
        "prompt": "Proceed if the matter relates to trusts, wills, or estates."
      }
    },
    {
      "id": "edge-disqualified",
      "destination_node_id": "dq-wrong-area",
      "transition_condition": {
        "type": "prompt",
        "prompt": "Proceed if the matter is NOT related to estate litigation."
      }
    }
  ],
  "display_position": {"x": 600, "y": 0}
}
```

### Full Conversation Node Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique node ID |
| `type` | `"conversation"` | Yes | Node type |
| `name` | string | No | Display name |
| `instruction` | NodeInstruction | Yes | What the agent does |
| `edges` | NodeEdge[] | No | Conditional transitions |
| `skip_response_edge` | SkipResponseEdge | No | Skip response transition |
| `always_edge` | AlwaysEdge | No | Always-take transition |
| `model_choice` | ModelChoice | No | Node-level model override |
| `interruption_sensitivity` | number (0-1) | No | Override agent setting |
| `responsiveness` | number (0-1) | No | Override agent setting |
| `voice_speed` | number (0.5-2) | No | Override agent setting |
| `knowledge_base_ids` | string[] | No | Node-level RAG KB IDs |
| `tool_ids` | string[] | No | Shared tool references |
| `tools` | Tool[] | No | Local tools for this node |
| `global_node_setting` | GlobalNodeSetting | No | Global activation config |
| `finetune_conversation_examples` | Example[] | No | Training examples for conversation |
| `finetune_transition_examples` | Example[] | No | Training examples for transitions |
| `display_position` | {x, y} | No | Frontend position |

---

## End Node

Terminates the call.

```json
{
  "id": "end-call",
  "type": "end",
  "name": "End Call",
  "instruction": {
    "type": "prompt",
    "text": "Warmly say goodbye and end the call."
  },
  "display_position": {"x": 1200, "y": 0}
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique node ID |
| `type` | `"end"` | Yes | Node type |
| `speak_during_execution` | boolean | No | Speak on end |
| `instruction` | NodeInstruction | No | What to say |
| `display_position` | {x, y} | No | Frontend position |

---

## Function Node

Executes a tool (API call, etc.) during the flow.

```json
{
  "id": "node-check-availability",
  "type": "function",
  "name": "Check Calendar",
  "tool_id": "tool_abc123",
  "tool_type": "local",
  "wait_for_result": true,
  "speak_during_execution": true,
  "instruction": {
    "type": "prompt",
    "text": "Let me check our availability for you..."
  },
  "edges": [...],
  "else_edge": {...}
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique node ID |
| `type` | `"function"` | Yes | Node type |
| `tool_id` | string | Yes | Tool to execute |
| `tool_type` | `"local"` \| `"shared"` | Yes | Tool scope |
| `wait_for_result` | boolean | Yes | Wait for completion |
| `speak_during_execution` | boolean | No | Speak during execution |
| `instruction` | NodeInstruction | No | Execution message |
| `edges` | NodeEdge[] | No | Conditional transitions |
| `else_edge` | ElseEdge | No | Default fallback edge |
| `model_choice` | ModelChoice | No | Node-level model override |
| `display_position` | {x, y} | No | Frontend position |

---

## Code Node

Runs JavaScript code during the flow.

```json
{
  "id": "node-calculate",
  "type": "code",
  "name": "Calculate Score",
  "code": "const score = parseInt(variables.estate_value) > 250000 ? 'qualified' : 'under_threshold'; return { score };",
  "wait_for_result": true,
  "timeout_ms": 30000,
  "response_variables": {"score": "$.score"},
  "edges": [...]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique node ID |
| `type` | `"code"` | Yes | Node type |
| `code` | string | Yes | JavaScript to execute |
| `wait_for_result` | boolean | Yes | Wait for completion |
| `timeout_ms` | integer (5000-60000) | No | Timeout; default 30,000 |
| `response_variables` | object | No | JSON path mappings |
| `speak_during_execution` | boolean | No | Speak during execution |
| `instruction` | NodeInstruction | No | Execution message |
| `edges` | NodeEdge[] | No | Conditional transitions |
| `else_edge` | ElseEdge | No | Default fallback |
| `display_position` | {x, y} | No | Frontend position |

---

## Transfer Call Node

Transfers the call to another phone number.

```json
{
  "id": "node-transfer-bonnie",
  "type": "transfer_call",
  "name": "Transfer to Bonnie",
  "transfer_destination": {
    "type": "predefined",
    "number": "+19163133033"
  },
  "transfer_option": {
    "type": "cold_transfer",
    "show_transferee_as_caller": true
  },
  "edge": {
    "id": "edge-transfer-failed",
    "destination_node_id": "node-transfer-fallback",
    "transition_condition": {
      "type": "prompt",
      "prompt": "Transfer failed"
    }
  },
  "speak_during_execution": true,
  "instruction": {
    "type": "prompt",
    "text": "Let me connect you with our team now."
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique node ID |
| `type` | `"transfer_call"` | Yes | Node type |
| `transfer_destination` | TransferDestination | Yes | Where to transfer |
| `transfer_option` | TransferOption | Yes | How to transfer |
| `edge` | TransferFailedEdge | Yes | Failure handling |
| `ignore_e164_validation` | boolean | No | Skip phone validation |
| `custom_sip_headers` | object | No | SIP headers |
| `speak_during_execution` | boolean | No | Speak during transfer |
| `instruction` | NodeInstruction | No | What to say |
| `display_position` | {x, y} | No | Frontend position |

### Transfer Destination

**Predefined** (hardcoded number):
```json
{"type": "predefined", "number": "+15551234567", "extension": "123"}
```

**Inferred** (LLM picks the number):
```json
{"type": "inferred", "prompt": "Transfer to the appropriate department based on the caller's issue."}
```

### Transfer Options

**Cold Transfer** (blind transfer, agent disconnects):
```json
{
  "type": "cold_transfer",
  "show_transferee_as_caller": true,
  "cold_transfer_mode": "sip_invite",
  "transfer_ring_duration_ms": 30000
}
```

**Warm Transfer** (agent stays on, introduces caller):
```json
{
  "type": "warm_transfer",
  "show_transferee_as_caller": true,
  "on_hold_music": "relaxing_sound",
  "public_handoff_option": {
    "type": "prompt",
    "prompt": "Introduce the caller and summarize their issue."
  },
  "private_handoff_option": {
    "type": "static_message",
    "message": "Transferring a qualified lead about estate litigation."
  }
}
```

Hold music options: `"none"`, `"relaxing_sound"`, `"uplifting_beats"`, `"ringtone"`

**Agentic Warm Transfer** (another AI agent mediates):
```json
{
  "type": "agentic_warm_transfer",
  "agentic_transfer_config": {
    "transfer_agent": {"agent_id": "agent_xyz", "agent_version": 1},
    "transfer_timeout_ms": 30000,
    "action_on_timeout": "cancel_transfer"
  }
}
```

---

## Branch Node

Conditional branching without conversation. Routes based on variables or conditions.

```json
{
  "id": "node-route",
  "type": "branch",
  "name": "Route by County",
  "edges": [
    {
      "id": "edge-sacramento",
      "destination_node_id": "node-sacramento-intake",
      "transition_condition": {
        "type": "equation",
        "equations": [{"left": "county", "operator": "==", "right": "Sacramento"}],
        "operator": "&&"
      }
    }
  ],
  "else_edge": {
    "id": "edge-default",
    "destination_node_id": "node-general-intake",
    "transition_condition": {"type": "prompt", "prompt": "Else"}
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique node ID |
| `type` | `"branch"` | Yes | Node type |
| `edges` | NodeEdge[] | No | Conditional branches |
| `else_edge` | ElseEdge | Yes | Default branch |
| `display_position` | {x, y} | No | Frontend position |

### Equation Conditions

For programmatic (non-LLM) branching:

```json
{
  "type": "equation",
  "equations": [
    {"left": "estate_value", "operator": ">=", "right": "250000"},
    {"left": "county", "operator": "!=", "right": ""}
  ],
  "operator": "&&"
}
```

Operators: `==`, `!=`, `>`, `>=`, `<`, `<=`, `contains`, `not_contains`, `exists`, `not_exist`

Logical operator between equations: `||` (OR) or `&&` (AND). Max 50 equations.

---

## SMS Node

Sends a text message during the flow.

```json
{
  "id": "node-send-confirmation",
  "type": "sms",
  "name": "Send Confirmation SMS",
  "instruction": {
    "type": "prompt",
    "text": "Let the caller know you're sending them a confirmation text."
  },
  "success_edge": {
    "id": "edge-sms-success",
    "destination_node_id": "node-next",
    "transition_condition": {"type": "prompt", "prompt": "Sent successfully"}
  },
  "failed_edge": {
    "id": "edge-sms-failed",
    "destination_node_id": "node-sms-fallback",
    "transition_condition": {"type": "prompt", "prompt": "Failed to send"}
  }
}
```

SMS content can be predefined or inferred:
```json
{"type": "predefined", "content": "Your consultation is confirmed for {{appointment_time}}."}
{"type": "inferred", "prompt": "Compose a brief confirmation message based on the conversation."}
```

---

## Extract Dynamic Variables Node

Extracts structured data from the conversation into variables.

```json
{
  "id": "node-extract",
  "type": "extract_dynamic_variables",
  "name": "Extract Caller Info",
  "variables": [
    {"type": "string", "name": "caller_name", "description": "Full name of the caller"},
    {"type": "enum", "name": "matter_type", "description": "Type of legal matter", "choices": ["trust", "will", "estate", "probate", "other"]},
    {"type": "boolean", "name": "is_urgent", "description": "Whether the matter is urgent"},
    {"type": "number", "name": "estate_value", "description": "Approximate estate value in dollars"}
  ],
  "edges": [...],
  "else_edge": {...}
}
```

Variable types: `string`, `enum`, `boolean`, `number`

---

## Agent Swap Node

Swaps to a completely different agent mid-call.

```json
{
  "id": "node-swap-to-spanish",
  "type": "agent_swap",
  "name": "Swap to Spanish Agent",
  "agent_id": "agent_spanish_intake",
  "post_call_analysis_setting": "both_agents",
  "webhook_setting": "only_source_agent",
  "keep_current_voice": false,
  "edge": {"id": "edge-swap-failed", "destination_node_id": "node-fallback", "transition_condition": {"type": "prompt", "prompt": "Transfer failed"}}
}
```

---

## Press Digit Node

Presses DTMF digits (for navigating IVR menus during transfers).

```json
{
  "id": "node-press-ext",
  "type": "press_digit",
  "name": "Press Extension",
  "instruction": {"type": "prompt", "text": "Press extension 3033 for Bonnie."},
  "delay_ms": 1000,
  "edges": [...]
}
```

---

## MCP Node

Calls a tool on an MCP (Model Context Protocol) server.

```json
{
  "id": "node-mcp-lookup",
  "type": "mcp",
  "name": "CRM Lookup",
  "mcp_id": "mcp_abc123",
  "mcp_tool_name": "lookup_contact",
  "wait_for_result": true,
  "response_variables": {"contact_id": "$.id"},
  "edges": [...]
}
```

---

## Component Node

Executes a reusable sub-flow (component).

```json
{
  "id": "node-qualification-component",
  "type": "component",
  "name": "Run Qualification Flow",
  "component_id": "comp_abc123",
  "component_type": "local",
  "edges": [...],
  "else_edge": {...}
}
```

---

## Bridge Transfer & Cancel Transfer Nodes

Used within agentic warm transfers:

```json
{"id": "node-bridge", "type": "bridge_transfer", "instruction": {"type": "prompt", "text": "Connecting you now."}}
{"id": "node-cancel", "type": "cancel_transfer", "instruction": {"type": "prompt", "text": "I'll keep helping you instead."}}
```

---

## Instruction Types

### Static Text
Agent speaks this exactly, every time:
```json
{"type": "static_text", "text": "Hi, thanks for calling Hackard Law."}
```

### Prompt
Agent follows instructions with flexibility:
```json
{"type": "prompt", "text": "Ask about the caller's legal matter. Determine if it relates to trusts, wills, or estates."}
```

---

## Edge Types

### Standard Edge (prompt-based)
LLM evaluates the condition:
```json
{
  "id": "edge-qualified",
  "destination_node_id": "node-next",
  "transition_condition": {
    "type": "prompt",
    "prompt": "Proceed if the estate value is $250,000 or more."
  }
}
```

### Equation Edge (programmatic)
Variable-based condition, no LLM:
```json
{
  "id": "edge-high-value",
  "destination_node_id": "node-priority",
  "transition_condition": {
    "type": "equation",
    "equations": [{"left": "estate_value", "operator": ">=", "right": "2000000"}],
    "operator": "&&"
  }
}
```

### Special Edge Keywords

| Edge Type | Condition Prompt | Use |
|-----------|-----------------|-----|
| Skip Response | `"Skip response"` | Transition without agent speaking |
| Always | `"Always"` | Always take this edge |
| Else | `"Else"` | Default fallback when no other edge matches |
| Transfer Failed | `"Transfer failed"` | When a call transfer fails |
| Sent Successfully | `"Sent successfully"` | SMS sent successfully |
| Failed to Send | `"Failed to send"` | SMS failed |

---

## Global Node Setting

Makes a conversation node globally activatable (can be triggered from any other node when a condition is met):

```json
{
  "global_node_setting": {
    "condition": "The caller asks to speak with a manager or supervisor.",
    "go_back_conditions": [
      {
        "id": "edge-return",
        "destination_node_id": "previous-node-id",
        "transition_condition": {"type": "prompt", "prompt": "When the manager request is resolved."}
      }
    ],
    "cool_down": 3
  }
}
```

---

## Finetune Examples

Training examples to improve conversation quality and transition accuracy:

### Conversation Examples
```json
{
  "finetune_conversation_examples": [{
    "id": "example-1",
    "transcript": [
      {"role": "agent", "content": "What county is the estate being administered in?"},
      {"role": "user", "content": "Sacramento County."},
      {"role": "agent", "content": "Thank you. Sacramento County is within our service area."}
    ]
  }]
}
```

### Transition Examples
```json
{
  "finetune_transition_examples": [{
    "id": "example-1",
    "transcript": [
      {"role": "agent", "content": "Is this related to a trust or estate?"},
      {"role": "user", "content": "No, it's a car accident case."}
    ],
    "destination_node_id": "dq-wrong-practice"
  }]
}
```

---

## Attaching a Flow to an Agent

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

---

## Error Responses

| Status | Meaning |
|--------|---------|
| 400 | Bad request — invalid format |
| 401 | Unauthorized — missing/invalid API key |
| 422 | Unprocessable — asset not found under API key |
| 429 | Rate limited — throttle requests |
| 500 | Server error |
