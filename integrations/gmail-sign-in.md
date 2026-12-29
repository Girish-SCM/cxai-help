---
title: "Gmail sign-in"
description: "Connect one Gmail mailbox by its owner signing in to Google, without a Workspace admin approving the whole domain."
---

{% raw %}
# Gmail sign-in

*Connect one Gmail mailbox by its owner signing in to Google, without a Workspace admin approving the whole domain.*

<video controls preload="none" playsinline poster="../assets/video/setup-email.jpg" src="../assets/video/setup-email.mp4" width="100%" aria-label="Connect email setup video"></video>

Use this when you do not run the mailbox's domain, for example a client's mailbox. You send its owner a link, they sign in to Google and allow access to that one mailbox. They need no CXAI account and never share a password.

For your own team's mailboxes, [Google Workspace](google-workspace) is usually simpler: one approval covers every mailbox.

> **Info**
>
> **What you need**
>
> - A Google Cloud project, to create an OAuth client in.
> - A CXAI owner or admin, to save the client's details.
> - The mailbox's owner, for a minute.

## Choose whose project to use

Reading Gmail is a restricted permission, so who owns the project matters.

- **The mailbox's own Workspace (recommended).** Create the project while signed in to that Workspace and set the app's audience to **Internal**. Google does not review internal apps. Only accounts of that Workspace can use it.
- **Your own project.** Needed for personal @gmail.com addresses, which an Internal app never accepts. Set the audience to **External** and publish the app. Until Google has verified it, people see a "Google hasn't verified this app" page and at most 100 accounts can use it, counted over the project's whole life. Use a project of its own, so nothing else shares that limit.

Verification removes the warning and the limit. It needs a public home page, a privacy policy, a video of the app and, for reading Gmail, a security assessment repeated every year. Google's [Gmail rules](https://developers.google.com/workspace/workspace-api-user-data-developer-policy) also apply to unverified apps: they do not allow sending unsolicited commercial mail.

> **Warning**
>
> Do not leave an External app in **Testing**. Google ends its connections after 7 days, and the mailbox stops sending.

## Connect it

### 1. Enable the Gmail API

In the [Google Cloud console](https://console.cloud.google.com), open **APIs & Services → Library**, search for **Gmail API** and click **Enable**.

### 2. Set up the app

Open **Google Auth Platform** and fill in the app's name and support email. Choose the audience as above. The mailbox's owner sees this name when they sign in.

For an External app, open **Audience** and choose **Publish app**. The publishing status must say **In production**.

Under **Data access**, add these scopes:

```text
https://www.googleapis.com/auth/gmail.send,https://www.googleapis.com/auth/gmail.readonly
```

### 3. Create the client

Under **Clients**, create a client of type **Web application**. In CXAI, open **Settings → Email → Connection**, copy the **Redirect URL** from the **Gmail sign-in** card, and add it under **Authorised redirect URIs**. Then download the client's JSON file.

> **Warning**
>
> The file holds the client's secret. Share it through a password manager, not by email or chat.

### 4. Save it in CXAI

On the **Gmail sign-in** card click **Connect**, upload the JSON file and save. CXAI checks with Google that the client is genuine.

### 5. Send the link

Open **Settings → Email → Mailboxes**, click **Add mailbox**, enter the address and choose **Get a sign-in link**. Send the link to the mailbox's owner. It works for 7 days, and only for that address.

### 6. The owner signs in

They open the link, choose **Continue with Google**, and tick both permissions. If Google says it hasn't verified the app, they choose **Advanced**, then the link to continue. The mailbox then shows as **Connected**. Use **Send test email** to check it. **Test connection** works only after the owner has signed in.

Until then it shows as **Connecting**. To get the link again, use the mailbox's **...** menu, **Get a sign-in link**.

New replies are read every 2 minutes. There is no Pub/Sub topic to set up.

## Troubleshooting

<details markdown="1">
<summary>Google says Access blocked: the app has not completed the Google verification process</summary>

The app is in **Testing** and this address is not a test user. In Google Cloud, open **Google Auth Platform → Audience** and choose **Publish app**, then open the link again. If the status already says **In production**, you are probably looking at another project: see the next answer.

</details>

<details markdown="1">
<summary>Which Google Cloud project is my client in?</summary>

The number at the start of the client ID, before the first hyphen, is the project's number. The client ID is on the **Gmail sign-in** card in CXAI. Compare it with **Project number** on the project's dashboard in Google Cloud, or open `https://console.cloud.google.com/auth/audience?project=` followed by the number.

</details>

<details markdown="1">
<summary>Google says org_internal</summary>

The app's audience is **Internal**, and this address is not in that Workspace. Use an External app for it.

</details>

<details markdown="1">
<summary>Google says the app is not allowed (admin_policy_enforced)</summary>

The Workspace blocks apps its admin has not approved. An admin can allow the client ID in the Admin console, under **Security → Access and data control → API controls → Manage app access**.

</details>

<details markdown="1">
<summary>redirect_uri_mismatch</summary>

The redirect URL on the client is not exactly the one on the Gmail sign-in card.

</details>

<details markdown="1">
<summary>Google no longer accepts this mailbox's sign-in</summary>

The owner ended access, or the app was in Testing for 7 days. Changing a password can also end it. Choose **Add mailbox**, enter the same address, and send its owner the new link. The mailbox keeps its campaigns, limits and hours.

</details>

## Ending access

Removing the mailbox in CXAI also tells Google to end the access. Its owner can end it at any time in their Google Account, under third-party connections.

---

[← CXAI help home](..)
{% endraw %}
