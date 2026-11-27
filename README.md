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

## Sessionize profile synchronization

Owner: Piotr Rogala. Updated: 2026-11-27.
The `main` branch contains the automation; `gh-pages` contains the published
website and `brand.html`. The source of truth is the
[Sessionize profile](https://sessionize.com/piotr-rogala/).

The `Update Sessionize Profile` workflow runs every Monday at 08:00 UTC and
supports manual dispatch. It requires Python 3.9+, `requests`, `beautifulsoup4`,
the system IANA timezone database, and GitHub Actions `contents: write` and
`pages: write`.

After a successful fetch with a nonempty speaker name and English biography,
the script updates the embedded profile and the `sessionize-last-updated`
`<time>` element. Its `datetime` attribute is UTC; the visible date uses
`Europe/Warsaw` (CET/CEST). This is the last successful synchronization time,
not the time the speaker edited their profile. Unchanged profile data still
produces a timestamp change and a commit to `gh-pages`.

### Update and verify

1. Publish the timestamp markup in `brand.html` on `gh-pages` before enabling
   the updated script on `main`.
2. Run the workflow manually or wait for the scheduled run.
3. Check the workflow result, the new `gh-pages` commit, and the timestamp
   displayed beside the Sessionize profile heading on `/brand.html`.
4. Verify the requested GitHub Pages build and the live page: a push made with
   `GITHUB_TOKEN` does not itself trigger a branch-based Pages build, so the
   workflow explicitly requests one after committing. Build acceptance is not
   confirmation that deployment has completed.

For a local run, install the same Python dependencies, then execute
`.github/scripts/update_sessionize.py` from a directory containing `brand.html`,
with `GITHUB_TOKEN` unset. This writes the file locally without pushing.

HTTP failures, empty/invalid profile responses, or a missing/duplicate timestamp
element MUST fail the update without changing the saved profile or date.
Check the Actions log and Sessionize selectors if synchronization fails.
To roll back, disable the schedule, revert the related commits on both branches,
and verify the previous page before re-enabling automation.

### Changes

- 2026-11-27: Record and display every successful synchronization, including runs
  without profile changes; reject missing profile data or timestamp markup and
  explicitly request a Pages build after synchronization.

References: [Pages publishing triggers](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#troubleshooting-publishing-from-a-branch)
and [requesting a Pages build](https://docs.github.com/en/rest/pages/pages#request-a-github-pages-build).
