---
title: "Google Workspace"
description: "Connect a Google Cloud service account to your Workspace domain so CXAI can send email from, and read, your team's Gmail mailboxes."
---

{% raw %}
# Google Workspace

*Connect a Google Cloud service account to your Workspace domain so CXAI can send email from, and read, your team's Gmail mailboxes.*

Email in CXAI works through one Google Cloud service account that your Workspace admin authorises to act as your mailboxes. You set it up once per organization. Until it is connected, email accounts, email campaigns and reply sync are off.

> **Info**
>
> **What you need**
>
> - A Google Workspace domain (a free personal `@gmail.com` account does not work).
> - Someone with a **Workspace super admin** account, who does the Admin console part (step 6). Only super admins can set up domain-wide delegation.
> - Someone who can create a project and a service account in **Google Cloud** (project owner or similar). To create the key you need the Service Account Key Admin role.
> - An CXAI owner or admin, to save the credentials.
> - About 15 minutes. Google says delegation changes can take up to 24 hours to apply, though they are usually much quicker.

## Overview

CXAI never asks your reps to sign in to Google. Instead:

1. You create a **service account** (a robot identity) in Google Cloud and download its **JSON key**.
2. A Workspace super admin gives that service account permission, through **domain-wide delegation**, to act as users on your domain, limited to two Gmail scopes.
3. You give the key to CXAI. For each mailbox you add, CXAI asks Google for a token that says "this service account, acting as `rep@yourcompany.com`", then sends and reads Gmail with it.

Why delegation exists: a service account is not a person and has no mailbox of its own. Google only lets it touch a user's Gmail if an admin has explicitly allowed it for that domain. That one admin approval replaces a password or consent screen for every mailbox. It is also why this page needs two consoles: Google Cloud creates the identity, the Admin console grants it access.

It powers three things in CXAI: sending (campaign emails go out through Gmail's send API), the mailbox list (**Settings → Email → Mailboxes**), and reading replies. Reading replies in real time needs one more piece, covered in [Gmail reply sync](gmail-reply-sync).

The two scopes CXAI requests, as read from the code, are `gmail.send` (send mail) and `gmail.readonly` (read mail, test a mailbox, register reply notifications). It cannot delete mail or change settings.

### 1. Create or choose a Google Cloud project

Open the [Google Cloud console](https://console.cloud.google.com), click the project picker at the top, and choose **New project** (or pick an existing project you control). Give it a name such as `agentsdr`. Note the **project ID**; you will use it again for [reply sync](gmail-reply-sync).

### 2. Enable the Gmail API

With that project selected, open **APIs & Services → Library**, search for **Gmail API**, open it and click **Enable**. If you skip this, Gmail calls fail later with a "Gmail API has not been used" error.

![Gmail API page in the Google Cloud API Library](../assets/screenshots/google/gmail-api.jpg)
*Gmail API in the API Library. If it is already on, you see Manage and API Enabled instead of Enable.*

### 3. Create a service account

Open **IAM & Admin → Service accounts** and click **Create service account**. Enter a name (for example `agentsdr`) and click **Create and continue**.

**Do not grant it any roles.** Skip the optional steps and click **Done**. Roles in Google Cloud control access to Cloud resources. CXAI only needs the service account to prove its identity; what it can do in Gmail is decided by the Admin console delegation in step 6. (CXAI's own check on save only asks Google for a token for the service account, which needs no role.)

![Create service account form with a name, ID and description filled in](../assets/screenshots/google/create-service-account.jpg)
*Only the name is required. The ID and email are generated from it.*

### 4. Create a JSON key

Click the new service account's email, open the **Keys** tab, click **Add key → Create new key**, choose **JSON** and click **Create**. A `.json` file downloads. Google cannot show it to you again.

![Create private key dialog with JSON selected](../assets/screenshots/google/create-json-key.jpg)
*Keep JSON selected. Store the downloaded file somewhere safe until you upload it.*

> **Warning**
>
> This file is a password for your whole domain's delegated access. Keep it out of email, chat and git. After you upload it to CXAI, store it in a password manager or delete it.

<details markdown="1">
<summary>Key creation is blocked by an organization policy</summary>

Organizations created after 3 May 2024 enforce the policy `iam.disableServiceAccountKeyCreation` by default, so **Create new key** fails or is greyed out. A Google Cloud Organization Policy Administrator has to allow it:

1. In the console, open **IAM & Admin → Organization Policies** for your organization and find **Disable service account key creation**.
2. Either turn enforcement off for the project that holds your service account, or (Google's recommended way) create a tag, tag only that project, and set the policy to not enforce for resources with that tag.
3. Retry step 4.

Google's walkthrough: [Create and delete service account keys](https://docs.cloud.google.com/iam/docs/keys-create-delete). If you are not an organization admin, send that link to one. Re-enable the policy afterwards if you want it on for everything else.

</details>

### 5. Copy the service account's Client ID

Open the service account's **Details** tab and copy its **Unique ID**, a long number such as `112233445566778899001`. This is the **Client ID** the Admin console asks for. The Client ID is also the `client_id` field in the JSON key file.

![Service account Details tab showing the email and the Unique ID](../assets/screenshots/google/service-account-unique-id.jpg)
*The Unique ID is the Client ID you paste into the Admin console.*

### 6. Authorise it in the Google Admin console (super admin)

Sign in to [admin.google.com](https://admin.google.com) as a super admin and go to **Security → Access and data control → API controls**, then click **Manage domain-wide delegation** and **Add new**.

- **Client ID**: the Unique ID from step 5.
- **OAuth scopes**: paste exactly this, as one line:

```text
https://www.googleapis.com/auth/gmail.send,https://www.googleapis.com/auth/gmail.readonly
```

Click **Authorise**. CXAI's connect form has a Copy button on the same scope line.

![Google Admin console Add a new client ID dialog with a Client ID and the Gmail scopes filled in](../assets/screenshots/google/admin-delegation-add-client.jpg)
*Add a new client ID: the service account's Unique ID, and both scopes on one line separated by a comma.*

> **Note**
>
> Google says changes can take up to 24 hours but typically happen more quickly. If a mailbox test fails right after this step with `unauthorized_client`, wait a few minutes and try again.

### 7. Connect it in CXAI

In CXAI open **Settings → Email → Connection**. On the **Google Workspace** card click **Connect** (owners and admins only).

- Click **Upload key file** and choose the JSON from step 4. It fills **Service account email** and **Private key** and stays in your browser. You can also paste both by hand.
- Leave **Gmail Pub/Sub topic** empty for now. You add it in [Gmail reply sync](gmail-reply-sync).
- Click **Connect & test**.

![The Connect Google Workspace dialog with an Upload key file button and fields for the service account email, private key and optional Gmail Pub/Sub topic](../assets/screenshots/app/google-workspace-connect.png)
*The dialog before a key file is uploaded.*

On save CXAI makes one live call: it asks Google for a token for the service account using your key. That proves the key is genuine and not revoked. It cannot prove delegation, because delegation is checked per mailbox in the next step. If a Pub/Sub topic is filled in it must look like `projects/<project>/topics/<topic>`. The saved key is encrypted at rest and belongs to your organization only.

### 8. Add a mailbox

Open **Settings → Email → Mailboxes**, click **Add mailbox**, enter a real Workspace address (for example `rep@yourcompany.com`), and click **Connect & test**. CXAI acts as that user and reads their Gmail profile, which proves delegation works for that address. You see **Mailbox connected**, or **The connection test failed** with Google's message. More on mailboxes in [Connect email](../email/connect).

## Check that it works

- The **Google Workspace** card on **Settings → Email → Connection** shows **Connected** and a **Last verified** time.
- A mailbox on **Settings → Email → Mailboxes** has the status **Connected**. If not, use its **...** menu, **Test connection**.
- Use the **...** menu, **Send test email** on a connected mailbox, and check that the message arrives.

## Troubleshooting

<details markdown="1">
<summary>Google rejected this service account key</summary>

The key could not get a token. Common causes: the key was deleted in Google Cloud, you pasted the wrong value, or the service account was disabled. Create a fresh JSON key (step 4) and upload it.

</details>

<details markdown="1">
<summary>Service account email must end in .iam.gserviceaccount.com</summary>

You entered something other than the service account's email. Use the address from the **Email** column on the Service accounts page, or upload the key file.

</details>

<details markdown="1">
<summary>Private key must run from -----BEGIN PRIVATE KEY----- to -----END PRIVATE KEY-----</summary>

The pasted key is cut off. Upload the JSON file instead, or copy the whole `private_key` value. CXAI tolerates the surrounding quotes and literal `\n` characters.

</details>

<details markdown="1">
<summary>That file is not a service account key file</summary>

The file is not the JSON key of a service account. Download one from the service account's **Keys** tab. The file must contain `"type": "service_account"`.

</details>

<details markdown="1">
<summary>unauthorized_client (shown as the mailbox error)</summary>

Google does not accept this service account for that user. Check in **Manage domain-wide delegation** that the Client ID is the service account's **Unique ID** (not its email or the project ID), that both scopes are present with no spaces or typos, and that you are not still inside the propagation window (up to 24 hours, usually minutes).

</details>

<details markdown="1">
<summary>access_denied, or a scope error</summary>

One of the scopes is not authorised in the Admin console. Edit the delegation entry and paste the full scope line from step 6.

</details>

<details markdown="1">
<summary>invalid_grant (for example invalid_grant: Invalid email or User ID)</summary>

Google has no such user to impersonate. The address must be an existing, active user on your Workspace domain (an alias, a group, a different domain or a suspended user fails). Fix the address and click **Test again**.

</details>

<details markdown="1">
<summary>Gmail API has not been used in project ... before or it is disabled</summary>

Step 2 was skipped, or done in a different project from the one that owns the service account. Enable the Gmail API in the project where the service account lives and retry after a minute.

</details>

<details markdown="1">
<summary>Service account key creation is disabled / constraints/iam.disableServiceAccountKeyCreation</summary>

The organization policy in step 4 blocks key creation. See the note under that step.

</details>

<details markdown="1">
<summary>... is already connected to another organization</summary>

A Gmail address can belong to only one CXAI organization. Remove it from the other organization first.

</details>

<details markdown="1">
<summary>The email pages show Connect Google Workspace</summary>

Google is not connected for this organization, or someone clicked **Disconnect**. Background sending stops while it is disconnected, and there is no environment-variable fallback.

</details>

## Security notes

- The key is encrypted at rest with your instance's `INTEGRATION_CREDENTIALS_KEY` and is stored per organization. It is never sent back to the browser; when you edit the card, leave **Private key** blank to keep the saved one.
- Delegation is limited to the two scopes above. Review the entry in the Admin console from time to time and remove it if you stop using CXAI.
- To rotate: create a new JSON key (step 4), upload it on the **Connection** card and save, then delete the old key under the service account's **Keys** tab.
- Disconnecting in CXAI does not remove the delegation. Remove it in the Admin console too if you are done with it.

## Next

- **[Gmail reply sync](gmail-reply-sync)** — Get replies in real time through Pub/Sub.
- **[Connect email](../email/connect)** — Add mailboxes, signatures and sending hours.
- **[Email campaigns](https://docs.agentsdr.ai/email/campaigns)** — Send your first sequence.
- **[Integrations overview](https://docs.agentsdr.ai/integrations)** — Every service CXAI connects to.

---

[← CXAI help home](..) · Adapted from the [AgentSDR documentation](https://docs.agentsdr.ai) (MIT).
{% endraw %}
