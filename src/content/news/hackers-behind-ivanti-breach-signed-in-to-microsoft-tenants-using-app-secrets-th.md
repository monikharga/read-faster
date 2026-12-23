---
title: "Hackers Behind Ivanti Breach Signed In to Microsoft Tenants Using App Secrets They Created"
description: "Attackers who gained access to customers' Microsoft environments using credentials stolen from Ivanti's cloud service desk created their own secrets…"
pubDate: 2026-12-23T08:06:55.000Z
source: "https://thehackernews.com/2026/12/hackers-behind-ivanti-breach-signed-in.html"
sourceName: "The Hacker News"
summary: "Attackers who gained access to customers' Microsoft environments using credentials stolen from Ivanti's cloud service desk created their own secrets for other applications there and signed in with them, Microsoft said. The company matched key IDs recorded in later successful sign-ins to client secrets that the attackers had added, some of which were set to expire in December 2028. In some affected environments, where the compromised applications also had Azure access, the group tracked as Storm-3429 retrieved storage account keys and administrator credentials for Azure Kubernetes Service clusters. Hundreds of customers have reported attempted use of the stolen credentials, and the vendor says the credentials were used on a limited number of customers' environments, without giving a number. Microsoft said in the investigation report published yesterday that the attackers used the stolen credentials to obtain application tokens."
---

Attackers who gained access to customers' Microsoft environments using credentials stolen from Ivanti's cloud service desk created their own secrets for other applications there and signed in with them, Microsoft said. The company matched key IDs recorded in later successful sign-ins to client secrets that the attackers had added, some of which were set to expire in December 2028. In some affected environments, where the compromised applications also had Azure access, the group tracked as Storm-3429 retrieved storage account keys and administrator credentials for Azure Kubernetes Service clusters.

Hundreds of customers have reported attempted use of the stolen credentials, and the vendor says the credentials were used on a limited number of customers' environments, without giving a number. Microsoft said in the investigation report published yesterday that the attackers used the stolen credentials to obtain application tokens.
