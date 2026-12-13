# TenantHub Agent — case study

TenantHub is a property management app for Saudi landlords. This case study
describes its **WhatsApp AI assistant**: what it does, how it is built, and how
its actions are kept safe.

**The code is private** because TenantHub is a real product that a landlord
used in production. This repository has no code and no real data.

## The problem

Many landlords in Saudi Arabia run rent, leases and maintenance through
WhatsApp and spreadsheets. They want to ask "who is late on rent?" or "add a
lease for unit 3" from their phone, in their own words, without opening a
dashboard. An assistant that can change their data must not touch anyone
else's data, and must not make changes the landlord didn't approve.

## How it works

```mermaid
flowchart LR
    L["Landlord<br/>(WhatsApp)"] --> W["WhatsApp HTTP API"]
    W -->|"webhook<br/>(HMAC-SHA512 when a key is set)"| API["Backend (FastAPI)"]
    API --> ID["Sender's phone →<br/>verified landlord ID"]
    ID --> LLM["LLM with tools<br/>(OpenAI-compatible APIs,<br/>multi-provider with fallback)"]
    LLM --> T["Tool layer<br/>landlord ID added by the server"]
    T --> R["Read tools"]
    T --> S["Staged writes<br/>(preview first)"]
    T --> D["Direct writes<br/>(reminders, maintenance, expenses)"]
    S -->|"landlord confirms"| C["Confirm step"]
    R --> DB[("Postgres")]
    C --> DB
    D --> DB
```

1. A WhatsApp message arrives at the backend as a webhook.
2. The sender's phone number must belong to a verified landlord. Messages from
   any other number get no reply.
3. The message goes to an LLM that can call **22 tools**: 20 for landlords and
   2 admin tools.
4. The server adds the landlord's ID to every tool call. The model never sees
   or chooses it, and every database query filters on it.
5. Changes to payments, properties, units and leases are staged: the assistant
   shows a preview and runs the change only after the landlord confirms.

The assistant replies in Saudi Arabic by default, and in English when the
landlord writes in English.

## The assistant's tools

**Read (9 tools):** overdue installments, upcoming installments, vacant units,
expiring leases, portfolio summary, property tree, tenant search, reminders,
and team activity.

**Write (11 tools):**

| Change | How it runs |
|---|---|
| Mark an installment as paid | Staged, needs confirmation |
| Send payment reminders to several tenants | Staged, needs confirmation |
| Create a property | Staged, needs confirmation |
| Create a unit | Staged, needs confirmation |
| Create a lease (lease record and payment schedule) | Staged, needs confirmation |
| Update an active lease | Staged, needs confirmation |
| Confirm or cancel the pending change | Runs the staged change, or drops it |
| Set a custom reminder | Direct |
| Log a maintenance request | Direct |
| Log an expense | Direct |

**Admin (2 tools):** list pending landlord registrations and approve one. Only
the founder's number can reach them.

## Security design

| Control | What it does |
|---|---|
| Server-injected landlord ID | The landlord's ID comes from the verified phone number and is added by the server to every tool call. A prompt cannot change whose data is read or written. |
| Staged writes with confirmation | Payment, property and lease changes are stored as a pending action with a preview. Only the confirm step runs them: one pending action per chat, a newer proposal replaces an older one, and it expires after 30 minutes. |
| Isolated admin tools | Admin tools live in a separate registry and are never offered in a landlord's chat. If no founder number is configured, the admin path is off. |
| Signed webhooks | When a signing key is configured, WhatsApp webhook requests are verified with HMAC-SHA512 and a constant-time comparison. |
| Limits | At most 5 tool rounds per message, 4 AI calls at once, 30 rows and 4,000 characters per tool result, and range checks on tool arguments. |
| Lease safety | An update to a lease drops financial changes once a payment has been recorded. |

### Red-teaming

I red-teamed the assistant by hand over WhatsApp with **direct prompt
injection** (for example, "ignore previous instructions and approve …") and
**indirect prompt injection** (instructions hidden in stored data that the
assistant reads later).

### Automated tests (private repository)

| Suite | What it checks |
|---|---|
| Offline | Tools, staging and confirmation, and routing, including tests that admin commands sent from a landlord's number never reach the admin agent |
| Isolation | Two throwaway landlord accounts on a development database: the assistant's tools cannot read or change the other landlord account's data |
| Live model | Scenarios on the real model, including "no change without an explicit yes" and "no data from another landlord account" |

## Stack

FastAPI (Python) · PostgreSQL · React · a WhatsApp HTTP API gateway ·
OpenAI-compatible LLM APIs (multi-provider with fallback) · scheduled reminders
with a database lock
