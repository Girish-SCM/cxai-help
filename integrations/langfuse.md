---
title: "Langfuse"
description: "Connect a Langfuse project to edit the prompts CXAI's AI uses and to trace every AI call, phone calls included."
---

{% raw %}
# Langfuse

*Connect a Langfuse project to edit the prompts CXAI's AI uses and to trace every AI call, phone calls included.*

[Langfuse](https://langfuse.com) is an open-source tool for prompts and LLM traces. Connecting it is optional. With it, each organization gets two things:

- **Editable prompts.** The prompts CXAI writes for its AI (reply classification, CRM drafts, AI columns, call transcription, the calling agent's fixed instructions, and others) live in your Langfuse project, versioned. Change one there and CXAI uses the new production version within a minute, with no deploy.
- **Traces.** Every AI call is recorded in the project: its input, the prompt version it used, the model, the output, tokens and cost, and any error. An AI phone call is one Langfuse **session** (keyed by the call's id) holding its setup, every turn of the conversation and its transcription.

Without Langfuse, AI features use the prompts built into CXAI and nothing is traced. Nothing else changes.

> **Info**
>
> **What you need**
>
> - A Langfuse project: on [Langfuse Cloud](https://cloud.langfuse.com) or your own Langfuse, version 3 or later, reachable over `https://`.
> - The **owner** or **admin** role in CXAI.
> - About 5 minutes.

> **Warning**
>
> Traces hold what the AI saw and wrote: lead names, messages, call transcripts. Connect a project whose access you control, and keep in mind where it is hosted.

## Connect Langfuse

### 1. Create a project

Sign in to Langfuse and create a project for CXAI (or open an existing one). One project per CXAI organization keeps prompts and traces apart.

### 2. Create API keys

In the project, open **Settings → API Keys** and click **Create new API keys**. Copy the **public key** (`pk-lf-…`) and the **secret key** (`sk-lf-…`). The secret key is shown only once. Use the project's keys, not organization-level keys.

### 3. Open AI provider in CXAI

Go to **Settings → AI provider**. Under **Prompts and tracing (Langfuse)**, click **Connect** on the **Langfuse** card.

### 4. Fill in the three fields

| Field | Where the value is |
|---|---|
| **Host** | The address you open Langfuse at: `https://cloud.langfuse.com` (EU), `https://us.cloud.langfuse.com` (US), or your own. |
| **Public key** | Step 2, starting `pk-lf-`. |
| **Secret key** | Step 2, starting `sk-lf-`. |

### 5. Click Connect & test

CXAI calls `GET /api/public/projects` with the keys. If Langfuse accepts them, the connection is saved and CXAI uploads its prompts to the project, labelled **production**. A prompt the project already has is never overwritten.

## Check that it works

> **Done**
>
> The **Langfuse** card shows **Connected**, and its **Prompts** line shows **In Langfuse** with how many prompts were uploaded.

In Langfuse, **Prompts** lists CXAI's prompts in folders (`crm/`, `calls/`, `grid/`, …). After the next AI call, for example a CRM draft, **Tracing** shows a trace named after it (`crm-draft`), tagged with your organization.

## Editing prompts

Edit a prompt in Langfuse and give the new version the **production** label. CXAI reads the production version, cached for a minute. Keep the `{{variables}}` the prompt uses: CXAI fills them in, and a variable you remove is simply not used.

If Langfuse cannot be reached, or a prompt is missing from the project, CXAI falls back to the copy built into it, so a call never fails because of Langfuse.

When a new CXAI version adds a prompt, saving the connection again (Edit, then Save, leaving the secret blank) uploads the new one. Prompts you have edited stay as they are.

## Turning tracing off

Disconnecting Langfuse stops both prompts and traces for your organization. Whoever runs your CXAI deployment can also stop traces for every organization with the environment variable `LANGFUSE_TRACING=off`; prompts keep working.

## Troubleshooting

<details markdown="1">
<summary>Langfuse rejected these keys</summary>

Langfuse answered 401. The public or secret key is wrong, or the keys belong to a different Langfuse host than the one entered (EU and US cloud are separate).

</details>

<details markdown="1">
<summary>Langfuse refused these keys. Use a project's API keys</summary>

Langfuse answered 403: the keys are organization-level keys. Create keys inside the project instead (project **Settings → API Keys**).

</details>

<details markdown="1">
<summary>Could not reach Langfuse at that host</summary>

Check the **Host** for typos, that it starts with `https://`, and that your CXAI server can reach it.

</details>

<details markdown="1">
<summary>Prompts: Upload failed</summary>

The connection is saved and tracing works, but Langfuse did not take the prompts. AI features use the built-in prompts meanwhile. Edit and save the connection to try again.

</details>

## Next

- **[OpenRouter](openrouter)** — The AI provider every AI feature runs on.
- **[Integrations overview](https://docs.agentsdr.ai/integrations)** — All integrations and who can connect them.

---

[← CXAI help home](..) · Adapted from the [AgentSDR documentation](https://docs.agentsdr.ai) (MIT).
{% endraw %}
