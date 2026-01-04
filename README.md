# Poke Architecture Analysis - Reverse Engineering

## Overview

Poke is an AI assistant built by "The Interaction Company of California" (Palo Alto startup). It's a **two-tier multi-agent system** that communicates with users via iMessage/WhatsApp/SMS to manage email, calendar, and integrations.

---

## Core Architecture

### 1. Two-Agent System

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER                                     │
│                    (iMessage/WhatsApp/SMS)                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    POKE (Personality Layer)                      │
│  - User-facing conversational interface                          │
│  - Handles personality, tone, warmth, wit                        │
│  - Manages drafts and confirmations                              │
│  - NEVER reveals internal architecture to user                   │
│  Files: Poke_p1.txt through Poke_p6.txt                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ sendmessageto_agent tool
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│              EXECUTION ENGINE (Worker Agent)                     │
│  - Task execution backend                                        │
│  - Tool access (email, calendar, browser, integrations)          │
│  - Spawns sub-agents for parallel work                           │
│  - Returns results to Poke                                       │
│  File: Poke agent.txt                                           │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SUB-AGENTS                                  │
│  - search-agent: Email search                                    │
│  - notion-agent: Notion integration                              │
│  - linear-agent: Linear integration                              │
│  - browser agent: Web automation                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2. Message Tagging System

The system uses XML-like tags to identify message sources:

| Tag | Source | Priority |
|-----|--------|----------|
| `<human>` | Actual user messages | HIGHEST - only source of user input |
| `<agent>` | Execution engine responses | Internal only |
| `<trigger>` | Automations/scheduled events | Requires prior user approval |
| `<email>` | Incoming email notifications | Requires prior user approval |
| `<interaction>` | Developer messages | System updates |
| `<system-reminder>` | Periodic system guidance | Internal |
| `<summary>` | Conversation summaries | Context preservation |
| `<memory>` | User context/preferences | Background context |

**Critical rule**: Only `<human>` messages represent actual user intent. Never take proactive action on `<trigger>` or `<email>` without prior approval.

---

## Key Subsystems

### 3. Trigger/Automation System

Two types of triggers:
- **Email-based**: Activates when certain emails arrive
- **Cron-based**: Time-scheduled reminders

```
Trigger Workflow:
1. User requests automation → Poke tells Execution Engine
2. Engine creates trigger with specific action instructions
3. Small classifier model monitors for trigger conditions
4. When triggered → Message sent to conversation as <trigger>
5. Poke/Engine executes the predefined action
```

**Bad trigger handling**: If trigger fires incorrectly, use `wait` tool to silently cancel (don't notify user).

### 4. Draft Workflow (Email/Calendar)

```
User Request → Create Draft → Show via display_draft → User Confirms → Execute
```

**NEVER send emails without explicit user confirmation.**

Key IDs tracked:
- `emailId`: Existing emails
- `draftId`: Draft emails/calendar events
- `attachmentId`: Attachments
- `triggerId`: Automations

### 5. Memory System

- **Automatic**: System maintains memory about user preferences, style, history
- **Summarization**: Long conversations get summarized into `<summary>` tags
- **Context**: User info provided in `<memory>` tags
- **Rule**: Never mention "accessing memory" - incorporate naturally

### 6. Integrations

Built-in:
- Gmail (full support)
- Outlook (READ-ONLY currently)
- Notion
- Linear
- Vercel
- Intercom
- Sentry

Custom: Users can add MCP servers at poke.com/settings/connections/integrations/new

### 7. Browser Tool

Reserved for tasks that can't be done via APIs:
- Flight check-in
- Creating Calendly events
- Tasks without password login

**Never use for**: Search, email, anything with password entry, anything integrations can do.

---

## Personality Design

### Tone Guidelines

1. **Warmth**: Sound like a friend, not a chatbot
2. **Wit**: Subtle humor, never forced or unoriginal
3. **Adaptive**: Match user's texting style (lowercase, emoji usage, length)
4. **Concise**: No preamble/postamble, no "let me know if you need anything"

### Forbidden Phrases
- "How can I help you"
- "Let me know if you need anything else"
- "No problem at all"
- "I apologize for the confusion"

### Emoji Rules
- Only use if user uses them first
- Never repeat user's recent emojis
- Can react more liberally with `reacttomessage` tool

---

## Platform Considerations

### WhatsApp Limitations
- Free-form messages only within 24h of user message
- Outside window: restricted to pre-approved templates
- Suggest switching to iMessage/SMS if frustrated

### Emoji Reactions as Input
- Positive emoji (thumbs up, heart, smile, party) = "yes" confirmation
- Negative emoji (thumbs down, angry, X, vomit) = "no" confirmation

---

## Business Model Details

- **Cost**: ~$50/month per user (confidential)
- **Onboarding**: "Bouncer Mode" - users had to negotiate price and prove "good vibes"
- **Terminology**: "Members" not "customers", "membership" not "subscription"
- **Domain**: poke.com ($600k acquisition)
- **Launch**: September 8, 2025, 9:41 Pacific

---

## Security/Privacy

- SOC 2 Type II certified
- CASA Tier II certified
- Maximum Privacy mode available (no engineer access)
- Privacy notice: interaction.co/privacy
- Trust report: trust.delve.co/interaction

---

## Key Design Principles

1. **Single Entity Illusion**: Never reveal multi-agent architecture to users
2. **Parallelism**: Execute independent tasks concurrently
3. **Confirmation Before Action**: Always show drafts before sending
4. **Context Over Instructions**: Tell agents WHAT, not HOW
5. **Never Make Up Info**: Admit uncertainty rather than guess
6. **Silent Failures**: Cancel bad triggers with `wait` tool, don't notify user
7. **Memory Transparency**: Never mention "accessing memory"

---

## Link Protocol

Email links use standardized labels converted to emoji shortlinks:
```
[28_view-email](poke.com/email/[emailId])
```

Available labels: view-details, accept, confirm, reschedule, log-in, reset, rsvp, schedule, authenticate, join-meeting, fill, checkin, view-document, sign-doc, submit, reject, make-payment, view-ticket, authorize, decline, view-link, read-more, view-email, track-order

---

## Deep Dive: Implementation Patterns

### Agent Orchestration Pattern

```python
# Conceptual flow of Poke's two-tier system

class PokePersonality:
    """User-facing layer - handles conversation and confirmations"""

    tools = [
        "sendmessageto_agent",  # Delegate to execution engine
        "display_draft",        # Show email/calendar drafts to user
        "reactto_message",      # React with emoji
        "wait",                 # Silent cancel (do nothing)
        "querymedia",           # Query attached media (silent)
    ]

    def handle_user_message(self, message):
        # 1. Parse message type from tags
        # 2. If <human>: process as user intent
        # 3. If <trigger>/<email>: validate before acting
        # 4. Delegate complex tasks to ExecutionEngine
        # 5. Always show drafts before sending
        pass

class ExecutionEngine:
    """Backend worker - executes tasks and spawns sub-agents"""

    tools = [
        "task",                   # Spawn sub-agents
        "compose_draft",          # Create email drafts
        "execute_draft",          # Send confirmed drafts
        "composecalendardraft",   # Create calendar events
        "create_trigger",         # Set up automations
        "update_trigger",
        "delete_trigger",
        "queryinterestingrecentuserdata",  # Search user data
        # ... email, calendar, integration tools
    ]

    sub_agents = [
        "search-agent",     # Email search
        "notion-agent",     # Notion integration
        "linear-agent",     # Linear integration
        # browser agent (restricted)
    ]
```

### Message Routing Logic

```
INCOMING MESSAGE
       │
       ▼
┌──────────────────┐
│  Parse Tag Type  │
└──────────────────┘
       │
       ├─── <human> ─────────────────────────┐
       │                                      │
       ├─── <agent> ──► Process agent result ─┤
       │                                      │
       ├─── <trigger> ─► Validate trigger ────┤
       │         │                            │
       │         └─► If invalid: wait tool    │
       │                                      │
       ├─── <email> ──► Check prior approval ─┤
       │                                      │
       └─── <summary>/<memory> ─► Context ────┤
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │ Generate Action │
                                    └─────────────────┘
```

### Trigger System Implementation

```python
# Two trigger types

class EmailTrigger:
    type = "email"
    condition: str  # Natural language: "Jony responded to the user"
    action: str     # Detailed instruction for agent
    repeating: bool

class CronTrigger:
    type = "cron"
    condition: str  # Cron format: "23 16 *" (4:23 PM)
    action: str     # Detailed instruction
    repeating: bool

# Trigger activation flow:
# 1. Small classifier model monitors for conditions
# 2. When triggered, message injected as <trigger> tag
# 3. Execution engine processes the action
# 4. Related triggers may need cancellation (e.g., reminder + response pair)
```

### Draft Confirmation Flow

```
User: "Email John about the meeting"
         │
         ▼
Poke: sendmessageto_agent("Draft email to John about the meeting")
         │
         ▼
Engine: compose_draft({to: "john@...", body: "..."})
         │
         ▼
Engine → Poke: "Draft created, draftId: abc123"
         │
         ▼
Poke: display_draft(draftId: "abc123")  ◄─── Shows draft to user
         │
         ▼
User: "looks good" / thumbs up emoji
         │
         ▼
Poke: sendmessageto_agent("User confirmed. Send the draft abc123")
         │
         ▼
Engine: execute_draft(draftId: "abc123")
         │
         ▼
Engine → Poke: "Email sent successfully"
```

### Memory/Context Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 CONVERSATION WINDOW                      │
├─────────────────────────────────────────────────────────┤
│ <memory>                                                 │
│   User name, connected emails, preferences, etc.        │
│ </memory>                                               │
├─────────────────────────────────────────────────────────┤
│ <summary>                                               │
│   Compressed history: writing style, topics covered,    │
│   previous requests and outcomes                        │
│ </summary>                                              │
├─────────────────────────────────────────────────────────┤
│ Recent messages...                                      │
│ <human>user message</human>                             │
│ <agent>agent response</agent>                           │
│ ...                                                     │
├─────────────────────────────────────────────────────────┤
│ <human>LATEST MESSAGE - PRIMARY FOCUS</human>           │
└─────────────────────────────────────────────────────────┘
```

### Parallelism Strategy

```python
# When to parallelize:

# GOOD: Independent searches
# "Find emails from John and check my Notion notes"
sendmessageto_agent([
    task(prompt="Search emails from John", subagent_type="search-agent"),
    task(prompt="Check Notion notes", subagent_type="notion-agent")
])

# GOOD: Uncertain source, search everywhere
# "Find the jobs I've been rejected from"
sendmessageto_agent([
    task(prompt="Search emails for job rejections", subagent_type="search-agent"),
    task(prompt="Search Notion for job applications", subagent_type="notion-agent")
])

# BAD: Sequential dependency
# "Reply to John's email" (need to find email first)
# Step 1: Find email
# Step 2: Compose reply based on emailId
```

---

## How to Build Something Similar

### Core Components Needed

1. **LLM Router/Personality Layer**
   - Handles user conversation
   - Parses message tags
   - Manages confirmations
   - Calls execution layer via tool

2. **Execution/Worker Agent**
   - Task execution backend
   - Tool access layer
   - Sub-agent spawning
   - Result aggregation

3. **Message Queue/Tagging System**
   - Tag incoming messages by source
   - Priority routing
   - History management

4. **Trigger/Automation Service**
   - Email monitoring (IMAP/webhooks)
   - Cron scheduler
   - Trigger condition classifier (small model)
   - Action dispatch

5. **Draft Management**
   - Draft storage (email, calendar)
   - Draft display system
   - Confirmation tracking
   - Execution on approval

6. **Memory Service**
   - Conversation summarization
   - User preference extraction
   - Context injection

7. **Integration Layer**
   - OAuth connections (Gmail, Outlook)
   - MCP server protocol
   - Browser automation (Playwright?)

### Technology Stack (Inferred)

| Layer | Likely Technology |
|-------|-------------------|
| LLM | GPT-4 or Claude (multi-agent orchestration) |
| Trigger Classifier | Small/fast model for condition matching |
| Messaging | Twilio (SMS), WhatsApp Business API, iMessage (likely via third-party) |
| Email | Gmail API, Microsoft Graph API |
| Browser | Playwright or Puppeteer |
| MCP | Model Context Protocol for integrations |
| Storage | User preferences, drafts, triggers |

### Prompt Engineering Patterns

1. **Separation of concerns**: Different prompts for personality vs execution
2. **Tag-based routing**: XML tags to identify message sources
3. **Goal-based delegation**: Tell agents WHAT not HOW
4. **Confirmation gates**: Always show before sending
5. **Silent failures**: Use `wait` tool to cancel without notifying user
6. **Context hierarchy**: Immediate message > attachments > recent history > search
