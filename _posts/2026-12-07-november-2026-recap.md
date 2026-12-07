---
layout: post
title: "What's New in November 2026"
date: 2026-12-07 00:00:00 +0000
author: "Radegast EDR Team"
---

November was about making day-to-day work in the Console smoother. Triaging alerts got faster with a new quick filter, and API key management got more flexible with user-scoped keys and timezone-aware timestamps. Here are the biggest updates from the month.

## Highlights

### Quick Filter for Alerts

The alert list in the Console now supports quick filtering, in both the [web Console](https://github.com/radegast-edr/radegast-console-web) and the [Console backend](https://github.com/radegast-edr/radegast-console-backend). Instead of paging through every alert one by one, you can narrow the list down to just the alerts you want to focus on right now. That makes triage noticeably faster, especially on busy devices that generate a steady stream of alerts.

### User-Scoped API Keys

You can now create API keys scoped to your own user account, directly from the [web Console](https://github.com/radegast-edr/radegast-console-web) and the [Console backend](https://github.com/radegast-edr/radegast-console-backend). A user-scoped key carries only your own permissions, so the scripts and integrations you build with it act as you -- and nothing more. That keeps the impact small if a key ever leaks, and it makes it easy to give each automation its own dedicated credential instead of sharing one.

### Timezone-Aware API Keys

API keys in the Console are now timezone-aware. The timestamps you see for your keys, such as when they were created or when they expire, now follow your own timezone settings instead of a single fixed reference. If you work across time zones or share an instance with teammates in different regions, the times shown for API keys now match what you actually expect to see.

## Where You Go Next

If you want to stay updated on what is happening with Radegast EDR, consider:

* Saving this blog's [RSS feed](https://radegast.app/rss.xml) in your reader
* Following us on [Mastodon](https://infosec.exchange/@radegast_edr) and [BlueSky](https://bsky.app/profile/radegast-edr.bsky.social)
* Trying out the [Console](https://console.radegast.app/) to see it in action
