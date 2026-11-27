# JustCloud.pl | Website

**Microsoft Azure Expert | Cloud Computing Specialist**

[![Website](https://img.shields.io/badge/Website-web.justcloud.pl-0078D4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://web.justcloud.pl)
[![Blog](https://img.shields.io/badge/Blog-blog.justcloud.pl-47b5ed?style=for-the-badge&logo=blogger&logoColor=white)](https://blog.justcloud.pl)
[![RSS](https://img.shields.io/badge/RSS-blog.justcloud.pl-FFA500?style=for-the-badge&logo=rss&logoColor=white)](https://blog.justcloud.pl/rss.xml)
[![Buy Coffee](https://img.shields.io/badge/Buy%20Coffee-Support-4E3620?style=for-the-badge&logo=buymeacoffee&logoColor=white)](https://buycoffee.to/justcloud)

---

| 🇵🇱 **Polski** | 🇬🇧 **English** |
|----------------|-----------------|
| **📖 O projekcie** | **📖 About Project** |
| To repozytorium zawiera kod źródłowy strony **JustCloud.pl**. | This repository contains the source code for the **JustCloud.pl** website. |
| Jest to lekka, **statyczna strona internetowa** zaprojektowana z myślą o prostocie i wydajności. | It is a lightweight, **static website** designed for simplicity and performance. |

## 🛠️ Technology Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Hosting:** GitHub Pages

## Autor | Author
Piotr Rogala

## Sessionize profile status

Updated: 2026-11-27. The Sessionize section of `brand.html` displays the last
successful synchronization beside the profile heading. The date is shown in
Warsaw time (CET/CEST), with UTC stored in the `<time>` element's `datetime`
attribute. It is refreshed even when the profile content has not changed.
Failed synchronization leaves the previous profile and timestamp intact.

The weekly automation lives on `main`; this `gh-pages` branch holds the website.
See the [automation runbook](https://github.com/RogalaPiotr/JustCloudWeb/blob/main/README.md#sessionize-profile-synchronization)
for requirements, deployment order, verification, and rollback.
