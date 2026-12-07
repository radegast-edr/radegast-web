---
layout: post
title: "What's New in November 2026"
date: 2026-12-07 00:00:00 +0000
author: "Radegast EDR Team"
---

November was about making small changes to make day-to-day work in the Console smoother. Triaging alerts got faster with a new quick filter, and API key management got the power for reading encrypted logs and create new keypairs with user-scoped keys.

## Highlights

### Quick Filter for Alerts

The alert list in the Console now supports quick filtering, in both the [web Console](https://github.com/radegast-edr/radegast-console-web) and the [Console backend](https://github.com/radegast-edr/radegast-console-backend). Instead of paging through every alert one by one, you can narrow the list down to just the alerts you want to focus on right now. That makes triage noticeably faster, especially on busy devices that generate a steady stream of alerts.

### User-Scoped API Keys

The API keys can now get the `user` scope, which means that they can perform operations with the user account -- like creating a new encryption key pair, which can then be used to decrypt the logs. We have published a guide on how to do it in our [docs](https://docs.radegast.app/user-guides/api-keys#create-encryption-keys-with-the-api).

## Where You Go Next

If you want to stay updated on what is happening with Radegast EDR, consider:

* Saving this blog's [RSS feed](https://radegast.app/rss.xml) in your reader
* Following us on [Mastodon](https://infosec.exchange/@radegast_edr) and [BlueSky](https://bsky.app/profile/radegast-edr.bsky.social)
* Trying out the [Console](https://console.radegast.app/) to see it in action
