---
title: "Lantern VPN Breach Exposed Android and Linux Signing Keys, Direct APK Downloads Still Use One"
description: "Lantern, a nonprofit VPN built to get around internet censorship, kept signing the Android app on its own download channel…"
pubDate: 2026-12-29T04:07:44.000Z
source: "https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html"
sourceName: "The Hacker News"
summary: "Lantern, a nonprofit VPN built to get around internet censorship, kept signing the Android app on its own download channel with a key exposed in its December breach. The developers have moved their Google Play uploads to a new key. Google Play rejected a test bundle signed with the old key. The developers wrote that the signing change was merged last week, and since last Wednesday, Play has accepted their uploads only under the replacement key. Apps delivered through Google Play are signed by a separate key that Google itself holds, as its signing documentation explains, and the developers' records do not place that key in the breach. \"The release key was exposed too,\" a maintainer wrote, and the merged change leaves it in place while new build checks make sure each file carries the key its channel requires."
---

Lantern, a nonprofit VPN built to get around internet censorship, kept signing the Android app on its own download channel with a key exposed in its December breach. The developers have moved their Google Play uploads to a new key. Google Play rejected a test bundle signed with the old key.

The developers wrote that the signing change was merged last week, and since last Wednesday, Play has accepted their uploads only under the replacement key. Apps delivered through Google Play are signed by a separate key that Google itself holds, as its signing documentation explains, and the developers' records do not place that key in the breach. "The release key was exposed too," a maintainer wrote, and the merged change leaves it in place while new build checks make sure each file carries the key its channel requires.
