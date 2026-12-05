---
title: "Google Chrome to Distrust P-256 CA Keys in March 2027 Amid Growing Cryptography Concerns"
description: "Google Chrome plans to stop trusting websites whose certificate chains rely on a certificate authority (CA) key that uses ECDSA…"
pubDate: 2026-12-05T11:17:01.000Z
source: "https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html"
sourceName: "The Hacker News"
summary: "Google Chrome plans to stop trusting websites whose certificate chains rely on a certificate authority (CA) key that uses ECDSA P-256, one of the most common key types on the web, starting March 15, 2027. The trigger is the CA's key in the chain, not a website's own P-256 certificate key. Affected sites need a replacement certificate whose chain contains no P-256 CA key before the deadline, ideally issued under a CA that follows the CNSA 1.0 algorithm suite, Chrome's announcement says. Two further recommendations are separate tasks: moving a site's own server keys off P-256 and enabling hybrid key agreement with X25519MLKEM768 to protect the traffic itself. They also check only the CA that directly signed each certificate, so chains with a P-256 key higher up are missed, and the site calls its count a lower bound. P-256 is far more common as a site key, on 50.8% of the month's certificates, and a site key alone does not put a chain under the new rule."
---

Google Chrome plans to stop trusting websites whose certificate chains rely on a certificate authority (CA) key that uses ECDSA P-256, one of the most common key types on the web, starting March 15, 2027. The trigger is the CA's key in the chain, not a website's own P-256 certificate key. Affected sites need a replacement certificate whose chain contains no P-256 CA key before the deadline, ideally issued under a CA that follows the CNSA 1.0 algorithm suite, Chrome's announcement says.

Two further recommendations are separate tasks: moving a site's own server keys off P-256 and enabling hybrid key agreement with X25519MLKEM768 to protect the traffic itself. They also check only the CA that directly signed each certificate, so chains with a P-256 key higher up are missed, and the site calls its count a lower bound. P-256 is far more common as a site key, on 50.8% of the month's certificates, and a site key alone does not put a chain under the new rule.
