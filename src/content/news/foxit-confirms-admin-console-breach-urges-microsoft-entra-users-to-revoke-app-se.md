---
title: "Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets"
description: "Foxit has disclosed that it has been the target of a coordinated cyber attack targeting its systems, including Foxit Admin…"
pubDate: 2027-01-01T07:02:29.000Z
source: "https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html"
sourceName: "The Hacker News"
summary: "Foxit has disclosed that it has been the target of a coordinated cyber attack targeting its systems, including Foxit Admin Console, following reports of mass malicious sign-ins to FoxIT PDF SSO applications. Foxit has released an emergency hotfix for the Foxit Admin Console vulnerability.\" Foxit also noted that the hotfix does not revoke existing credentials, requiring Admin Console customers to perform the following actions - Foxit said that deleting the secret stops directory sync, but pointed SSO sign-in keeps working unless users also disable the enterprise app. If it holds only directory read permissions (User.Read.All, Group.Read.All, GroupMember.Read.All), the likely exposure is directory data such as your user and group list. Review the Entra audit log and Microsoft Graph activity logs for that app on December 31, plus the Azure Activity Log if the app holds an Azure role."
---

Foxit has disclosed that it has been the target of a coordinated cyber attack targeting its systems, including Foxit Admin Console, following reports of mass malicious sign-ins to FoxIT PDF SSO applications. Foxit has released an emergency hotfix for the Foxit Admin Console vulnerability." Foxit also noted that the hotfix does not revoke existing credentials, requiring Admin Console customers to perform the following actions - Foxit said that deleting the secret stops directory sync, but pointed SSO sign-in keeps working unless users also disable the enterprise app. If it holds only directory read permissions (User.Read.All, Group.Read.All, GroupMember.Read.All), the likely exposure is directory data such as your user and group list.

Review the Entra audit log and Microsoft Graph activity logs for that app on December 31, plus the Azure Activity Log if the app holds an Azure role.
