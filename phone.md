---
title: "AI phone calls"
description: "An AI assistant answers your business number, and can call leads who agreed to it. No WhatsApp needed."
---

{% raw %}
# AI phone calls

*An AI assistant answers your business number, and can call leads who agreed to it. No WhatsApp needed.*

<video controls preload="none" playsinline poster="assets/video/setup-phone.jpg" src="assets/video/setup-phone.mp4" width="100%" aria-label="AI phone calls setup video"></video>

The AI answers an ordinary phone number, says it is an AI, answers from your Knowledge, and writes down what the caller wants. Every caller becomes a lead with the conversation under **Calls**, and anything your team should do appears in **Action required**.

## Set it up

1. Rent a number in Plivo, the phone company that carries the calls.
2. In Settings, **Phone**, **Connection**, connect Plivo and Google Gemini. Only owners and admins can.
3. In **Numbers**, add the number with the business name, the languages, the Knowledge it may tell callers and, if you like, a phone to pass calls to.
4. Save. Copy the two addresses shown into a Voice application in Plivo (method POST), and choose that application for the number.
5. Switch on **AI answers this number**, save, and call it from your own phone first.

Your administrator also runs the phone audio service, `services/phone-agent`, and sets its address as `PHONE_AGENT_URL`. **Numbers** says what is still missing.

## What happens on a call

- The AI knows only the Knowledge you ticked. Anyone can call, so tick only what a stranger may hear.
- When someone wants a visit, a call back or a person, a task is added to their record. The AI does not book the visit itself.
- When someone asks for a person and you gave a number to pass calls to, the call goes there. If nobody picks up, the caller is told your team will call back, and a task is added.
- If the AI cannot take a call, the same happens: your phone rings, or the call is written down as missed.
- When someone asks not to be contacted, they are marked Do Not Contact on every channel.

Calls are not recorded. The conversation is saved as text: read every call under **Phone calls** in the menu, or on the lead, in the same **Conversation** as their WhatsApp messages and emails.

## Call a lead

On a lead, open the menu beside **Call** and choose **AI call by phone**. Say why the AI is calling and confirm the person asked for the call or agreed to it. A call that goes unanswered is not repeated by itself.

Do not use this for cold lists. In India, promotional calls need consent and a number from the 140 series.

## Limits

Settings, **Phone**, **Call rules**: the longest call, calls at the same time, calls answered and placed in a day, and the hours when the AI may call people. Callers are answered at any hour. Past a limit, calls go to your phone or are told you will call back.
{% endraw %}
