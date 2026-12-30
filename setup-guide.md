---
title: "Setup guide"
description: "Set up a new CXAI organization from scratch: from your invitation to your first campaign, in ten steps."
---

{% raw %}
# Setup guide

*From your invitation to your first campaign, in ten steps.*

Every organization needs the AI provider, Knowledge and at least one channel. Everything else can be added later. Follow the steps in order, because later ones depend on earlier ones. Prefer to watch? Each step links to its video, and [all the setup videos](setup-videos) take under 8 minutes.

- [Before you start](#before-you-start)
- [Step 1: Join your organization](#step-1-join-your-organization)
- [Step 2: Organization settings and team](#step-2-organization-settings-and-team)
- [Step 3: Connect the AI provider](#step-3-connect-the-ai-provider)
- [Step 4: Add Knowledge and instructions](#step-4-add-knowledge-and-instructions)
- [Step 5: Connect email](#step-5-connect-email)
- [Step 6: Connect LinkedIn and WhatsApp](#step-6-connect-linkedin-and-whatsapp)
- [Step 7: Set up AI phone calls](#step-7-set-up-ai-phone-calls)
- [Step 8: Set up meetings and website chat](#step-8-set-up-meetings-and-website-chat)
- [Step 9: Add leads](#step-9-add-leads)
- [Step 10: Launch a campaign and handle replies](#step-10-launch-a-campaign-and-handle-replies)
- [Final checklist](#final-checklist)
- [Common problems](#common-problems)

## Before you start

Create these outside accounts first, only for the channels you will use:

| Account | Needed for | What you copy into CXAI |
| --- | --- | --- |
| [OpenRouter](https://openrouter.ai) | All AI features (required) | Inference key and management key |
| Google Cloud, plus Workspace admin access for Option A | Email | Service account JSON, or OAuth client JSON |
| [Unipile](https://dashboard.unipile.com) (paid) | LinkedIn and WhatsApp | DSN and access token |
| Plivo and Google AI Studio (Gemini) | AI phone calls | Auth ID, auth token and Gemini API key |
| [Cal.com](https://cal.com) | Leads booking meetings | Webhook secret and API key |

Keep all keys private. Paste them only into the CXAI settings page named in each step.

## Step 1: Join your organization

CXAI is by invitation only. [Ask for access](mailto:girish.gkg@gmail.com?subject=Access%20to%20CXAI) if you do not have an invitation yet.

1. Open the link in your invitation email and choose **Create account**. Use the address the invitation was sent to.
2. Choose **Accept**.
3. Owners and admins land on **Getting started**, a checklist of what the organization still needs. Return to it any time at **Settings → Getting started**.

If you belong to several organizations, switch between them in the account menu at the bottom of the sidebar. Before changing any setting, check that the right one is selected.

## Step 2: Organization settings and team

Only owners and admins can change these settings.

1. Open **Settings → General**. Check the **Name** and **URL name**, and add a **Logo URL** if you have one.
2. Check the **Time zone**, and set the **Default phone country** so numbers without a country code are read correctly.
3. Open **Settings → Members**. Under **Invite someone**, enter the email, pick a role and choose **Send invite**.
4. If the email does not arrive, choose **Copy invite link** under **Pending invitations** and send it yourself. Invitations expire after 7 days.

| Role | Can do |
| --- | --- |
| Owner | Everything, including adding or removing other owners |
| Admin | Integrations, AI settings, sending rules, members and teams |
| Member | Leads, campaigns, CRM and Analytics; no settings changes |

Everyone in an organization sees the same leads and conversations. Teams only group people; they do not hide data.

## Step 3: Connect the AI provider

▶ [Watch: Start here](setup-videos#start-here)

Without this step, replies are not sorted and no drafts are written.

1. In OpenRouter, add your AI provider's key in the BYOK settings, in the **prioritized** section. Set its shared capacity fallback to **Never use shared capacity on this provider**.
2. In OpenRouter, create an inference key (`sk-or-v1-…`) and a management key (`sk-or-mgmt-…`).
3. In CXAI, open **Settings → AI provider**, choose **Connect OpenRouter**, paste both keys and choose **Verify & connect**.
4. Switch on a provider and tick the models you allow.
5. Under **Default model**, pick the model that sorts replies and writes drafts.
6. Tick **Never use shared capacity**, then choose **Save AI settings**.
7. Optional: pick a **Call transcription model** that accepts audio, for recorded WhatsApp calls.

If a provider is greyed out, its key is missing from OpenRouter's prioritized section. Add it, then choose **Refresh providers**. More detail: [OpenRouter](integrations/openrouter).

## Step 4: Add Knowledge and instructions

▶ [Watch: Start here](setup-videos#start-here)

Knowledge is the set of facts the AI answers from. Instructions tell it how to behave.

**Knowledge**

1. Open **Settings → Knowledge** and click **Add document**, or **Upload files** for PDF, Word, PowerPoint, Markdown or text files.
2. Add one short document per topic: company, product or project, pricing, common questions, and location or visiting hours.
3. Turn on **Always include in draft context** for the facts every reply needs.
4. Open each uploaded document and check its text. A scanned PDF has no text to read.

Remove placeholder numbers, old prices and anything unconfirmed. The AI repeats what it finds here to real customers.

**Instructions**

1. Open **Settings → Instructions**.
2. Under **Reply drafting**, add tone, length, sign-off and what to avoid. Example: "Keep emails under 120 words. Never offer discounts. Suggest a site visit."
3. Under **Reply classification**, settle unclear cases. Example: "A referral to a colleague counts as Interested."
4. Click **Save**.

## Step 5: Connect email

▶ [Watch: Connect email](setup-videos#connect-email)

CXAI sends from Gmail and Google Workspace mailboxes. Outlook is not supported yet. Pick one of two ways to connect:

| | Google Workspace | Gmail sign-in |
| --- | --- | --- |
| Best for | Your own team's mailboxes | One mailbox on a domain you do not run, or a personal @gmail.com |
| Who approves | A Workspace super admin, once for the domain | The mailbox's owner, by signing in |
| Replies | Need a Pub/Sub topic | Checked every 2 minutes, nothing to set up |

**Option A: Google Workspace** ([full guide](integrations/google-workspace))

1. In Google Cloud, enable the **Gmail API**, create a service account and download its JSON key.
2. In the Google Admin console, authorise that service account for the Gmail scopes (domain-wide delegation).
3. In CXAI, open **Settings → Email → Connection**. On the **Google Workspace** card, click **Connect** and use **Upload key file**.
4. Fill in the **Gmail Pub/Sub topic** ([how](integrations/gmail-reply-sync)). Without it emails go out, but replies are not picked up and follow-ups do not stop.
5. Save, then open **Mailboxes → Add mailbox**, enter the address and click **Connect & test**.

**Option B: Gmail sign-in** ([full guide](integrations/gmail-sign-in))

1. In Google Cloud, enable the **Gmail API** and open **Google Auth Platform**. Choose **Internal** for your own Workspace, or **External** for @gmail.com addresses.
2. For an External app, choose **Publish app**. In **Testing**, Google ends the connection after 7 days.
3. Under **Data access**, add the scopes `https://www.googleapis.com/auth/gmail.send` and `https://www.googleapis.com/auth/gmail.readonly`.
4. Under **Clients**, create a **Web application** client. Add the **Redirect URL** shown on CXAI's **Gmail sign-in** card, then download the JSON.
5. On that card, click **Connect** and upload the JSON.
6. Open **Mailboxes → Add mailbox**, enter the address and choose **Get a sign-in link**. Send it to the mailbox's owner; it works for 7 days.
7. The owner opens it, chooses **Continue with Google** and ticks both permissions.

**Check it.** The mailbox must say **Connected**. Use its **...** menu for **Send test email**, **Signature**, **Sending hours** and **Name and daily limit**. A new mailbox sends 30 emails a day; stay under about 50.

## Step 6: Connect LinkedIn and WhatsApp

▶ [Watch: Connect LinkedIn](setup-videos#connect-linkedin) · ▶ [Watch: Connect WhatsApp](setup-videos#connect-whatsapp)

Both run through one [Unipile](integrations/unipile) connection, so you connect Unipile once. Its subscription must stay active, or both channels stop.

**Connect Unipile**

1. In the Unipile dashboard, copy your **DSN** and generate an **access token**. The token is shown only once.
2. In CXAI, open **Settings → LinkedIn → Connection** and click **Connect** on the Unipile card.
3. Paste the DSN and token. Leave **Webhook secret** empty; CXAI creates one.
4. Click **Connect & test**. The card should say **Connected**, and its **Webhooks** line **2 registered**. If not, click **Register again**.

**Add a LinkedIn account**

1. Open **Settings → LinkedIn → Accounts** and click **Connect LinkedIn account**.
2. Sign in on Unipile's page within 15 minutes and finish any verification.
3. You return to CXAI, and the account appears in the list.

Automating LinkedIn is against its terms and can get an account restricted. Keep the daily limits low.

**Add a WhatsApp number**

1. In the Unipile dashboard, choose **Accounts → Connect → WhatsApp** and scan the QR code with the phone that owns the number.
2. In CXAI, open **Settings → WhatsApp → Numbers** and click **Sync from Unipile**.
3. Wait 24 hours. A newly linked number cannot start new chats before then.

After that, a number starts up to 25 new chats a day by default. A number WhatsApp bans also loses its calling.

## Step 7: Set up AI phone calls

▶ [Watch: AI phone calls](setup-videos#ai-phone-calls)

Optional. The AI answers your business number, says it is an AI, answers from Knowledge and writes down what the caller wants.

1. Rent a phone number in Plivo.
2. In CXAI, open **Settings → Phone → Connection** and connect **Plivo** and **Google Gemini**.
3. Open **Numbers** and add the number, the business name the AI answers with, and the languages, main one first.
4. Tick the Knowledge it may tell callers. Anyone can call, so tick only what a stranger may hear.
5. Optional: under **Pass calls to**, enter a team phone for callers who ask for a person.
6. Save. Copy the two addresses shown into a Voice application in Plivo (method **POST**), and choose that application for the number.
7. Switch on **AI answers this number** and save.
8. Call it from your own phone. Then read the conversation under **Phone calls** in the menu.

Calls are not recorded; the conversation is saved as text. Set the longest call, calls per day and calling hours under **Call rules**. More detail: [AI phone calls](phone).

The AI can also call a lead who agreed to it: open the menu beside **Call** on the lead and choose **AI call by phone**. Do not use it for cold lists. In India, promotional calls need consent and a 140-series number.

## Step 8: Set up meetings and website chat

Optional.

**Meetings with Cal.com**

1. In CXAI, open **Settings → WhatsApp → Integrations** and find the **Cal.com** card. Copy the webhook URL shown there.
2. In Cal.com, open **Settings → Developer → Webhooks** and create a webhook with that URL.
3. Turn on **Booking created**, **Booking rescheduled** and **Booking cancelled**. Type a long random secret and save.
4. In Cal.com, create an API key under **Settings → Developer → API keys**.
5. Paste the same secret and the API key into the Cal.com card in CXAI. The key lets the AI offer real free times.
6. Open **Settings → Lead categories** and set the **Booking page**. Writing `{{booking_link}}` in a CRM message then adds the lead's own link.

**Website chat**

1. Open **Settings → Chat**.
2. Tick the Knowledge documents the public chat may answer from. Treat everything in them as published.
3. Turn on **Public chat** and share the link.

Visitors ask two questions, then leave their name, email and phone and become leads. Read their chats under **Website chat**.

## Step 9: Add leads

Import a spreadsheet of people you have a good reason to contact.

1. Open **Leads**. In **More options**, choose **Download import template**.
2. Fill it in. Every row needs an email or a LinkedIn URL. Add phone numbers with the country code for WhatsApp and calls.
3. On the **People** tab, click **Import people**, choose the `.xlsx`, `.xls` or `.csv` file and click **Import**.
4. Read the summary. Each failed row shows its number and the reason.

This import ignores columns it does not recognise. To use extra columns in messages, upload the file inside a campaign instead (Step 10).

## Step 10: Launch a campaign and handle replies

Start with a small email campaign to people on your own team, then a small real list.

**Launch**

1. Check **Settings → Email → Sending rules**: emails per day, the gap between emails and sending hours.
2. Open **Email → Campaigns** and click **Create campaign**.
3. **Campaign details:** enter an internal name.
4. **Add leads:** choose **Add from People**, or upload a CSV or XLSX.
5. **Build sequence:** write the first email, then click **Add follow-up** for each later one. Leave a follow-up's subject blank to stay in the same thread.
6. Use **Insert field** for names. Write `{{firstName|there}}` so a missing name still reads well.
7. Click **Preview** for several leads.
8. **Review & launch:** check the numbers, then click **Launch campaign**.

A person's sequence stops when they reply, bounce or unsubscribe.

**Handle replies**

1. Open **Action required**. Each reply shows the AI's reading of it and a draft answer.
2. Correct the stage if needed, edit the draft and send it.
3. Open **Call-backs & meetings** to see everyone who asked for a call, visit or meeting.
4. Open **Sequences** to review the follow-ups each stage uses. Drafts wait for your approval unless you turn on automatic sending for that sequence.
5. Check **Analytics** weekly for replies, meetings and customers.

## Final checklist

You are ready when the first four are done, plus one line for each channel you use.

- The right organization is selected and the team is invited
- AI provider saved, with a default model
- Knowledge added and checked for wrong or old facts
- Leads imported
- Email: the mailbox says Connected, a test email arrived, and a reply to it appeared in CXAI
- LinkedIn: the account says Connected and webhooks say 2 registered
- WhatsApp: the number says Connected and its 24-hour wait is over
- Phone: a test call was answered and appears under Phone calls
- Meetings: a test booking appeared in Call-backs & meetings

## Common problems

| What you see | What to do |
| --- | --- |
| No AI drafts or sorting | Finish **Settings → AI provider**, including the shared capacity tick |
| Emails send but replies do not appear | Add the Gmail Pub/Sub topic (Google Workspace option) |
| Mailbox says **Failed**, `unauthorized_client` | Authorise the service account for the Gmail scopes in Google Admin, or use Gmail sign-in |
| Google says **Access blocked** | Choose **Publish app** in Google Auth Platform |
| Gmail sign-in stops after 7 days | The Google app is still in **Testing**; publish it and send a new sign-in link |
| LinkedIn and WhatsApp both stop, "Inactive subscription" | Renew Unipile |
| WhatsApp will not start new chats | Wait 24 hours after linking, or check the daily limit |
| Invitation says **Wrong account** | Sign in with the exact address that was invited |

Google, OpenRouter, Unipile, Plivo and Cal.com change their own sites from time to time, so a button there may look different.
{% endraw %}
