---
title: "How to build a voice-controlled AI agent for Zoom meetings"
slug: "agentic-meeting-assistant"
description: >-
  Build an AI agent that listens to voice commands during live Zoom meetings,
  takes action with user approval, and shows its presence through the Dynamic
  Indicator—all without joining as a bot participant.
products: ["rtms", "zoom-apps"]
verticals: ["agents"]
solution_types: ["real-time-analysis", "transcription-summarization"]
author: "Jen Brissman"
status: "draft"
hero_image: "images/hero.png"
updated: 2026-12-14
github_repo: "https://github.com/zoom/arlo"
tags: ["agent", "voice-commands", "real-time", "dynamic-indicator", "mcp"]
seo_title: "Build a voice-controlled AI agent for Zoom meetings"
seo_keywords: ["zoom ai agent", "voice controlled meeting assistant", "rtms meeting agent", "zoom apps sdk agent", "build zoom ai assistant"]
partners: ["openai"]
license_required: true
license_note: "Requires Zoom Developer Pack credits for RTMS."
stack: "Node · Express · React"
deploy:
  - { label: "Render", url: "https://render.com/deploy?repo=https://github.com/zoom/arlo" }
  - { label: "Railway", url: "https://railway.app/new?repo=https://github.com/zoom/arlo" }
---

An agentic meeting assistant responds to spoken commands during live meetings. Say "Arlo, summarize what we discussed" and the AI extracts key points from the transcript. Say "Arlo, post the notes to chat" and they appear for everyone. The agent runs inside your Zoom app, streams transcripts via RTMS, picks tools to fulfill requests, asks for approval when needed, and executes actions—all without joining as a bot participant.

This is different from a passive notetaker. A notetaker captures and displays information. An agent acts. It detects when you're speaking to it, decides what tool to use, and executes actions in the meeting. The key insight: your app doesn't need to be a visible side panel. It can run in the background, show everyone it's ready through Zoom's Dynamic Indicator, and pop open only when it wants to give advice or take action.

As AI assistants become standard in workplace tools, users will expect them in meetings too. This blueprint shows how to build that experience natively on Zoom.

### Why build inside Zoom?

External meeting tools—apps that run alongside Zoom on your desktop—can capture audio and display notes in a separate window. But they can't do what a native Zoom App can:

| Capability | External App | Native Zoom App |
|------------|--------------|-----------------|
| Show status to all participants | No | Yes (Dynamic Indicator) |
| Post to meeting chat | No | Yes |
| Start timers and polls | No | Yes |
| Screen share from within the meeting | No | Yes (Collaborate mode) |
| Work for participants who didn't install anything | No | Yes (Guest mode) |
| Access participant context | No | Yes |
| Run without a visible window | No | Yes |

These aren't special privileges granted to select partners. They're platform capabilities available to any developer through the Zoom Apps SDK. The Dynamic Indicator, the ability to post to chat, meeting controls, Collaborate mode—all documented, all accessible. This blueprint connects the dots.

**What you'll need:**

- Transcript access via [RTMS](https://developers.zoom.us/docs/rtms/) (requires [Zoom Developer Pack](https://zoom.us/pricing/developer) credits; free trial credits are available)
- A backend to receive webhooks, detect commands, orchestrate tool calls, and manage approvals (Node/Express in this guide)
- A [Zoom Surface App](https://developers.zoom.us/docs/zoom-apps/) to render the agent panel and approval sheets
- An LLM for command interpretation and tool selection (OpenRouter, OpenAI, Anthropic, or self-hosted)

## Features

- **Voice command detection**: "Arlo, ..." in the transcript triggers the agent
- **Tool selection**: Agent picks from available tools based on natural language requests
- **Approval sheets**: Actions that affect the meeting require owner confirmation before executing
- **Dynamic Indicator**: Shows all participants the agent's status ("Listening", "Thinking", "Sharing notes")
- **Post to chat**: Share notes, answers, or AI-generated content with everyone
- **Meeting timers**: Start countdown timers with voice commands
- **Notes sharing**: Share live notes with all participants or keep them private to owners
- **Background presence**: App hides until needed, then pops open for approvals or advice
- **Collaborate mode**: Screen share the agent's view to everyone in the meeting
- **Guest mode**: Participants who haven't authorized can still see shared content

If you're looking for a simpler starting point, see the [AI Meeting Notetaker](../ai-meeting-notetaker/) blueprint, which covers transcript streaming and note extraction without the agentic layer.

<div align="center">
  <img src="images/voice-command.png" alt="Voice command detection" width="640" />
  <img src="images/approval-sheet.png" alt="Approval sheet for posting notes" width="640" />
</div>

---

## Architecture

The agentic architecture builds on the transcript pipeline from the notetaker blueprint. The key addition is a command detection and execution layer that sits between the transcript stream and the AI extraction.

### How it works

1. **Transcript arrives** — RTMS delivers each phrase as it's spoken
2. **Command detection** — Backend scans for trigger phrases ("Arlo, ...")
3. **Tool selection** — LLM picks the right tool based on the request
4. **Policy check** — Server decides if this action needs approval
5. **Approval (if needed)** — Owner sees a sheet in their panel and confirms
6. **Execution** — Action runs (post to chat, start timer, share notes)
7. **Indicator update** — Dynamic Indicator shows status to all participants

```mermaid
flowchart TB
    Z[Zoom Meeting] -->|RTMS transcript| B[Backend]
    B -->|detect trigger| CD[Command Detector]
    CD -->|request text| A[Agent]
    A -->|pick tool| LLM[LLM]
    LLM -->|tool + params| A
    A -->|check policy| P{Needs Approval?}
    P -->|yes| AP[Approval Sheet]
    AP -->|owner confirms| E[Execute]
    P -->|no| E
    E -->|update| DI[Dynamic Indicator]
    E -->|action| Z
```

### Components

| Component | Responsibility | Implementation |
|-----------|----------------|----------------|
| **Command Detector** | Scan transcript for trigger phrases, extract request text | `commandDetector.js` |
| **Agent** | Orchestrate request → tool selection → approval → execution | `agent.js` |
| **Policy** | Decide what runs immediately vs. needs approval | `policy.js` |
| **Approvals** | Queue pending approvals per meeting, track owner responses | `approvals.js` |
| **Tools** | Available actions (post, timer, share, lookup) | `tools.js` |
| **Dynamic Indicator** | Show agent status to all participants | Zoom Apps SDK |

### What makes this different

There are three ways to build AI for Zoom meetings. Each has trade-offs:

**Meeting bots** join as participants. They appear in the roster, take up a video tile, and are limited to what a participant can do. Everyone sees them, but they can't take meeting actions beyond what any attendee could do.

**External apps** (like desktop note-takers) run alongside Zoom. They capture audio through system permissions and display notes in a separate window. They work, but they're invisible to other participants and can't interact with the meeting itself.

**Native Zoom Apps** run inside the meeting. They don't appear in the roster, they can show presence through the Dynamic Indicator, and they have full access to meeting actions—posting to chat, starting timers, screen sharing, and more.

| Capability | Meeting Bot | External App | Native Zoom App |
|------------|-------------|--------------|-----------------|
| Appears in participant list | Yes | No | No |
| Dynamic Indicator | No | No | Yes |
| Post to meeting chat | No | No | Yes |
| Take meeting actions | Limited | None | Full SDK access |
| Background operation | No | Yes | Yes |
| Collaborate screen share | No | No | Yes |
| Works for all participants | Yes | Host only | Yes (Guest mode) |

The Dynamic Indicator is particularly powerful—it shows all participants that your agent is present and what it's doing, without taking up a video tile or appearing in the roster. This is how you build an agent that keeps the meeting for humans while still showing everyone it's ready to help.

---

## Implementation Guide

This guide has four parts: command detection (how to trigger the agent), the agent loop (how to pick and execute tools), the approval flow (how to get owner confirmation), and the Dynamic Indicator (how to show status to everyone).

### Part 1: Voice Command Detection

The command detector scans incoming transcript segments for trigger phrases. When someone says "Arlo, summarize the meeting," the detector extracts "summarize the meeting" as the request and hands it to the agent.

#### Detecting the trigger

**Input:** Transcript segment with `text`, `userId`, `userName`

**Output:** If triggered, `{ request: "...", speakerId: "...", speakerName: "..." }`

```javascript
const TRIGGER_PATTERNS = [
  /^arlo[,:]?\s+/i,
  /^hey arlo[,:]?\s+/i,
  /^ok arlo[,:]?\s+/i,
];

function detectCommand(segment) {
  const { text, userId, userName } = segment;

  for (const pattern of TRIGGER_PATTERNS) {
    const match = text.match(pattern);
    if (match) {
      const request = text.slice(match[0].length).trim();
      if (request.length > 0) {
        return {
          request,
          speakerId: userId,
          speakerName: userName,
        };
      }
    }
  }
  return null;
}
```

**Invariants:**
- Match is case-insensitive
- Extract only the text after the trigger phrase
- Require non-empty request text
- Preserve speaker identity for policy decisions

#### Who can trigger the agent

Not every participant should be able to command the agent. The policy layer controls this:

```javascript
function canTriggerAgent(speakerId, meeting) {
  // Owners (people who brought the app in) can always trigger
  if (meeting.owners.includes(speakerId)) return true;

  // Check "who can ask" setting
  if (meeting.settings.whoCanAsk === 'everyone') return true;
  if (meeting.settings.whoCanAsk === 'owners') return false;

  return false;
}
```

### Part 2: Building the Agent Loop

The agent receives a request, asks an LLM to pick a tool, checks if approval is needed, and executes.

#### Tool selection

**Input:** Request text, available tools, meeting state

**Output:** `{ tool: "post_to_chat", params: { content: "..." } }`

The key insight: the LLM that picks tools should NOT see transcript content. Give it the meeting state as fixed sentences (who's speaking, how long it's been running, whether notes exist) but never the transcript itself.

```javascript
const TOOL_SELECTION_PROMPT = `You are a meeting assistant. Based on the user's request, pick the most appropriate tool.

Available tools:
- summarize: Generate a summary of the meeting so far
- post_to_chat: Post content to the meeting chat for everyone
- share_notes: Share live notes with all participants
- start_timer: Start a countdown timer
- answer_question: Answer a question about the meeting

Meeting state:
{meetingState}

User request: "{request}"

Respond with JSON: { "tool": "tool_name", "params": { ... } }`;

async function selectTool(request, meetingState, tools) {
  const prompt = TOOL_SELECTION_PROMPT
    .replace('{meetingState}', meetingState)
    .replace('{request}', request);

  const response = await llm.complete(prompt, { json: true });
  return JSON.parse(response);
}
```

#### Meeting state without content

The `meetingState` function produces fixed sentences the model can reason about without exposing sensitive content:

```javascript
function getMeetingState(meeting) {
  const lines = [];

  lines.push(`Meeting has been running for ${meeting.durationMinutes} minutes.`);
  lines.push(`${meeting.participantCount} participants are present.`);

  if (meeting.notes) {
    lines.push('Notes have been generated.');
  } else {
    lines.push('No notes have been generated yet.');
  }

  if (meeting.notesShared) {
    lines.push('Notes are currently shared with everyone.');
  }

  return lines.join(' ');
}
```

### Part 3: The Approval Flow

Actions that affect the meeting require owner approval. The agent creates an approval request, the owner sees a sheet in their panel, and the action executes only after confirmation.

#### What needs approval

| Action | Approval Required | Why |
|--------|-------------------|-----|
| Answer a private question | No | Only the asker sees it |
| Generate notes | No | Stored internally |
| Share notes with everyone | Yes | Affects all participants |
| Post to chat | Yes | Visible to everyone |
| Start a timer | Yes | Affects meeting flow |
| Screen share content | Yes | Takes over the display |

#### Creating an approval request

```javascript
async function requestApproval(meeting, action, params) {
  const approval = {
    id: generateId(),
    meetingId: meeting.id,
    action,
    params,
    status: 'pending',
    createdAt: Date.now(),
    expiresAt: Date.now() + 60000, // 60 second timeout
  };

  // Store in pending approvals for this meeting
  meeting.pendingApprovals.push(approval);

  // Notify owners via WebSocket
  broadcast(meeting.owners, {
    type: 'approval_request',
    approval: {
      id: approval.id,
      action,
      description: describeAction(action, params),
    },
  });

  return approval;
}
```

#### Rendering the approval sheet

The frontend renders approval sheets as overlay cards. Each shows what action will be taken and buttons to approve or dismiss:

```jsx
function ApprovalSheet({ approval, onApprove, onDismiss }) {
  return (
    <div className="approval-sheet">
      <h3>Arlo wants to:</h3>
      <p>{approval.description}</p>
      <div className="actions">
        <button onClick={() => onApprove(approval.id)}>
          Approve
        </button>
        <button onClick={() => onDismiss(approval.id)}>
          Not now
        </button>
      </div>
    </div>
  );
}
```

#### Executing after approval

```javascript
async function handleApprovalResponse(approvalId, approved) {
  const approval = findApproval(approvalId);
  if (!approval || approval.status !== 'pending') return;

  approval.status = approved ? 'approved' : 'dismissed';

  if (approved) {
    await executeAction(approval.action, approval.params);
  }

  // Clean up
  removeApproval(approvalId);
}
```

### Part 4: The Dynamic Indicator

The Dynamic Indicator shows all meeting participants what your agent is doing. It appears in Zoom's meeting window—not in your app's panel—so everyone sees it even if they haven't opened your app.

#### Setting the indicator

```javascript
import zoomSdk from '@zoom/appssdk';

async function setIndicator(status) {
  const indicators = {
    listening: {
      label: 'Arlo listening',
      icon: 'ear'
    },
    thinking: {
      label: 'Arlo thinking...',
      icon: 'brain'
    },
    sharing: {
      label: 'Sharing notes',
      icon: 'document'
    },
  };

  const config = indicators[status];
  if (!config) return;

  await zoomSdk.callZoomApi('setDynamicIndicator', {
    label: config.label,
    icon: config.icon,
  });
}
```

**Invariants:**
- Only set the indicator for confirmed states (not speculative)
- Use fixed strings from a known set (never dynamic content)
- Clear the indicator when the action completes

#### Why the Dynamic Indicator matters

The Dynamic Indicator is what makes an agent feel present without being intrusive. Meeting bots take up a video tile and appear in the roster. The Dynamic Indicator shows everyone that an agent is active—and what it's doing—without any of that overhead.

This is how you build an agent that:
- Shows presence to all participants
- Doesn't interrupt the meeting visually
- Communicates status without requiring everyone to open your app

### Part 5: Running the Reference Implementation

The reference implementation is [Arlo](https://github.com/zoom/arlo). It includes all the patterns above plus MCP connectors for GitHub and Zoom Docs.

#### Local setup

| Requirement | Purpose |
|-------------|---------|
| [Node.js 22+](https://nodejs.org/) | Runtime for all services |
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | Runs the backend, frontend, and RTMS services |
| [ngrok](https://ngrok.com/) | Public HTTPS URL for Zoom webhooks |
| [Zoom account](https://marketplace.zoom.us/) | To create and configure your Zoom App |
| RTMS access | [Zoom Developer Pack](https://zoom.us/pricing/developer) credits on your account; free trial credits are available |

<details>
<summary><strong>Step-by-step local setup</strong></summary>

1. **Clone and configure**

   ```bash
   git clone https://github.com/zoom/arlo.git
   cd arlo
   cp .env.example .env
   ```

2. **Start ngrok** with a [free static domain](https://dashboard.ngrok.com/domains):

   ```bash
   ngrok http 3000 --domain=your-subdomain.ngrok-free.app
   ```

3. **Create your Zoom App** at [marketplace.zoom.us](https://marketplace.zoom.us/):
   - **Develop** > **Build App** > **General App**
   - Copy your **Client ID** and **Client Secret**

4. **Configure the Zoom App:**
   - OAuth Redirect URL: `https://YOUR-NGROK-URL/api/auth/callback`
   - Scopes: `zoomapp:inmeeting`, `meeting:read:meeting`, `meeting:read:meeting_transcript`
   - Surface: Home URL `https://YOUR-NGROK-URL`
   - Event Subscriptions: endpoint `https://YOUR-NGROK-URL/api/rtms/webhook`, events `meeting.rtms_started` and `meeting.rtms_stopped`

5. **Fill in `.env`:**

   ```bash
   ZOOM_CLIENT_ID=your_client_id
   ZOOM_CLIENT_SECRET=your_client_secret
   ZOOM_WEBHOOK_TOKEN=your_webhook_secret_token
   PUBLIC_URL=https://your-subdomain.ngrok-free.app

   # Generate these:
   SESSION_SECRET=$(openssl rand -hex 32)
   TOKEN_ENCRYPTION_KEY=$(openssl rand -hex 32)
   ```

6. **Start everything:**

   ```bash
   docker-compose up --build
   ```

7. **Test voice commands:** Start a Zoom meeting, open **Apps** > your app, and say "Arlo, summarize the meeting" to trigger the agent.

</details>

---

## App Manifest

The [`manifest.json`](./manifest.json) in this directory pre-configures a Zoom App with Surface App capabilities, RTMS transcript access, and the permissions needed for agentic actions. Upload it when creating your app to skip manual configuration.

### Scopes

| Scope | Required | Purpose |
|-------|----------|---------|
| `zoomapp:inmeeting` | Yes | Render the panel inside meetings |
| `meeting:read:meeting` | Yes | Meeting metadata |
| `meeting:read:meeting_transcript` | Yes | Receive the live transcript through RTMS |
| `user:read` | Optional | User profile info |

### SDK Capabilities

For agentic actions, enable these in your app's Zoom Apps SDK configuration:

| Capability | Purpose |
|------------|---------|
| `shareApp` | Screen share the app view |
| `postMessage` | Post to meeting chat |
| `setDynamicIndicator` | Show agent status |
| `startTimer` | Start meeting timers |
| `collaborate` | Launch Collaborate mode |

### Event Subscriptions

| Event | When it fires |
|-------|---------------|
| `meeting.rtms_started` | Transcription begins; payload has stream credentials |
| `meeting.rtms_stopped` | Transcription ends |

---

## Extending with MCP Connectors

The agent architecture supports adding new capabilities through MCP (Model Context Protocol) connectors. Arlo includes connectors for:

| Connector | What it does |
|-----------|--------------|
| **GitHub** | Search issues, create issues, look up PRs |
| **Zoom Docs** | Save notes as a Zoom Doc in the owner's account |
| **Past Meetings** | Query Zoom's summaries of previous meetings |

Each connector follows the same pattern: define the tool, add it to the available tools list, and implement the execution logic. The agent's tool selection prompt automatically picks up new tools.

See `backend/src/services/connectors/` in the reference implementation for examples.

---

<details>
<summary><strong>Production Considerations</strong></summary>

The patterns above work for development. For production deployments, consider:

| Area | Development | Production |
|------|-------------|------------|
| **Credentials** | `.env` file | Secrets manager |
| **Approvals** | In-memory | Redis for multi-instance |
| **WebSockets** | Single instance | Redis pub/sub |
| **Tool execution** | Synchronous | Queue with retries |

**Security:** Never let the LLM see raw transcript content when selecting tools. The model receives meeting state as fixed sentences, not content. All LLM outputs are treated as untrusted—rebuild any URLs or identifiers from known fields.

**Rate limiting:** Voice commands can trigger rapid requests. Debounce command detection and rate-limit tool execution per meeting.

</details>

---

## Acceptance Criteria

Use this checklist to verify the implementation:

- Command detection triggers only on explicit trigger phrases
- Trigger phrases are case-insensitive and handle common variations
- Only authorized users (per policy) can trigger the agent
- Tool selection LLM receives meeting state, not transcript content
- Actions affecting other participants require owner approval
- Approval sheets timeout after a reasonable period (60 seconds)
- Dismissed approvals don't execute
- Dynamic Indicator shows only fixed strings from a known set
- Dynamic Indicator updates on state changes and clears when idle
- Failed tool executions surface errors to the owner, not to everyone
- No transcript content in logs or error messages

---

## Related Resources

- [Arlo Repository](https://github.com/zoom/arlo) — Reference implementation
- [AI Meeting Notetaker Blueprint](../ai-meeting-notetaker/) — Transcript streaming and extraction without the agentic layer
- [RTMS Documentation](https://developers.zoom.us/docs/rtms/) — Realtime Media Streams API reference
- [Zoom Apps SDK](https://developers.zoom.us/docs/zoom-apps/) — Building in-meeting experiences
- [Dynamic Indicator Guide](https://developers.zoom.us/docs/zoom-apps/dynamic-indicator/) — Showing agent status
