---
layout: default
title: Privacy Policy — Gita Daily
permalink: /privacy/
---

# Privacy Policy

*Effective May 10, 2026.*

Gita Daily is built around a simple idea: a daily verse from the Bhagavad
Gītā, a quiet reflection, and nothing else. That same simplicity guides
how we treat your data.

## The short version

- We do not have user accounts.
- We do not collect analytics.
- We do not track you.
- We do not sell, share, or rent any information.
- Your journal entries, bookmarks, reading-plan progress, and streak data
  stay on your device.
- The only information that ever leaves your device is the text you type
  into "Ask the Gītā," which is sent to our AI provider so it can return
  an answer.

That's the whole story. The rest of this page is the long form for anyone
who wants the detail.

## What stays on your device

Everything you create inside the app is stored locally in your iPhone's
secure storage and is never copied to a server we control:

- Journal entries you write
- Verses you bookmark
- Reading-plan enrollments and which days you've completed
- Your streak count and the date you last opened the app
- Your "Ask the Gītā" history, including the questions you asked and the
  answers you received
- Your daily-reminder time

If you delete the app from your device, all of this is deleted with it. If
you want to back it up, an iCloud-encrypted device backup is the only path
right now — we do not have our own cloud.

## What leaves your device, and why

There is exactly one feature that sends data over the network: **Ask the
Gītā**.

When you type a question into the Ask tab and tap submit:

1. The text of your question is sent securely (HTTPS) to a small server
   we run, hosted on Cloudflare Workers at `gita-proxy.srambala1.workers.dev`.
2. That server forwards the question to Anthropic's Claude API along with
   a list of valid verse references, so the model can cite specific verses
   instead of inventing them.
3. The model's reply is returned to your device and shown in the app.
4. Both the question and the answer are saved locally on your device only,
   so you can revisit them later.

We do not log the text of your questions on our server. The Cloudflare
Worker exists only to keep our API key out of the iOS binary and to apply
basic rate limits by IP address so the service can't be abused. IP
addresses are visible to Cloudflare in the normal course of routing
HTTPS requests; they are not stored by us.

Anthropic's handling of API traffic is governed by their own privacy
policy. As of this writing, API traffic submitted to Anthropic via our
proxy is not used to train their models.

You can use every other part of the app — daily verse, reading plans,
journal, bookmarks, library, widget, reminders — without ever sending
any data over the network.

## Children's privacy

Gita Daily is rated 4+ and contains nothing inappropriate for children,
but we do not knowingly collect any data from anyone of any age. Because
we don't collect anything in the first place, there is no path by which
a child's data could reach us. If you are a parent or guardian and have
questions, please write to the email below.

## Notifications

If you opt in, the app will send you one local notification per day at
the time you choose. Notifications are scheduled by your device, not by
a server, so we have no way to know whether you received or opened them.

## Third-party services

The only third party we send any data to is Anthropic, and only for the
"Ask the Gītā" feature. We do not include any analytics SDKs, advertising
SDKs, attribution SDKs, or crash-reporting SDKs.

## Changes to this policy

If we ever change how the app handles data — for example, if we add
optional iCloud sync — we will update this policy and update the
"Effective" date at the top of this page. We will also call out
material changes inside the app.

## Contact

Questions, concerns, or requests? Write to:

**gitadailysupport@gmail.com**
