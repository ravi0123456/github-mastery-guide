# GitHub Mastery Guide

## Complete Book-Style Learning Guide (PDF — Recommended)

A complete, 39-page book-style PDF written in warm, plain English (full paragraphs, not slide headings) that follows one real SQL fix in `AIP/AIP-EU-COG-WORKVIEW` (`SQLDW/LA_1_5/prePostValidation.sql`, `dynafloDbSeq.txt`, `flo_sit.yml`, `flo_master.yml`) from your laptop all the way to PROD — with 6 clear diagrams, a clickable Table of Contents, boxed "In One Line" summaries, confirmed warnings & unconfirmed items clearly labeled, and a Plain-English Glossary.

- **[Open / Download the Complete PDF Learning Guide](docs/git-github-informatica-complete-guide.pdf)**
- **How to download on GitHub:** Open the file link on GitHub and click the **Download raw file** button (down-arrow icon) at the top right of the file view.

## Slide deck (PowerPoint + PDF) with speaker notes

A 24-slide deck that follows one SQL fix in `AIP/AIP-EU-COG-WORKVIEW` from laptop to PROD, with full speaker notes on every slide.

- [Download the PowerPoint (.pptx)](slides/git-github-informatica-journey-v1.pptx) — open in PowerPoint, View > Normal, click **Notes** to read the explanation under each slide.
- [Download the PDF](slides/git-github-informatica-journey-v1.pdf) — slides only, handy for quick viewing.

To download on GitHub: open the file link, then click the **Download raw file** button (down-arrow icon) at the top right of the file view.


Welcome, **Ravi** (`ravi0123456`)!

## Start Here (#1 Recommended Starting Point)

If you want the **complete, start-from-scratch picture** connecting Git, GitHub, your real office repositories (`Digital-DevOps/jenkins-global-library`, `AIP/dynaflo-division-store`, `AIP/AIP-EU-COG-WORKVIEW`, `Digital-DevOps/CICD-Orchestrator`), and real-time Informatica automations:

1. **Read the Complete Master Guide:** [`00-complete-git-github-informatica-masterguide.md`](00-complete-git-github-informatica-masterguide.md) — plain English, zero jargon, mobile-friendly diagrams, SIT-to-PROD flow, automation playbook, security rules, and a 7-day action plan.
2. **Watch the Complete Narrated Animated Video (~14 min, 18 scenes — Indian English voice):** [`videos/git_github_informatica_complete_guide.mp4`](videos/git_github_informatica_complete_guide.mp4) — brisk, clear walkthrough (`en-IN-PrabhatNeural` at `+8%`) with moving animations, live terminal typing, and data flows.
   - *How to watch:* Click the video link on GitHub and click **View raw** / **Download** to play smoothly on your laptop or phone with full audio.
   - *18 Scenes Covered:*
     1. Complete Git, GitHub & Informatica CI/CD Roadmap
     2. What Is Git? (Version History Engine & Commit Timeline)
     3. What Is GitHub? Organizations (`AIP`, `Digital-DevOps`, `AIP-DataBricks`), Repos & Visibility
     4. Branches (`sit`, `uat`, `master` & Feature Lanes)
     5. Commit, Pull Request, Review & Merge (`AIPDSD-28885`)
     6. Essential Git Commands Hands-On (`clone`, `status`, `checkout -b`, `add`, `commit`, `push`, `pull`)
     7. Why Three Repos? Toolbox, Rulebook, Work Order
     8. Inside `AIP/dynaflo-division-store` & The Division-Wins Merge Lock
     9. Inside `AIP/AIP-EU-COG-WORKVIEW` (`IICS/`, `SHELL/`, `SQLDW/`, `flo_sit.yml` vs. `flo_master.yml`)
     10. How Deployments Trigger (`.github/workflows/trigger-cicd.yml` → `CICD-Orchestrator` → Jenkins)
     11. Stage 1: SIT Build Flow (`release: build` — Conjur, SQL `DROP` Gate, `iics` CLI, Nexus `#971`)
     12. Stage 2: PROD Promote Flow (`release: deploy` — Jira `AIPDSD`, Nexus `#971`, Backup, `iics`, AWX, R360/Key Vault)
     13. Who Owns What Across 100+ Parallel Teams?
     14. Automation Idea A: ServiceNow GitOps Deployments
     15. Automation Idea B: Day-to-Day Admin Automations (AWX / Jenkins / IDMC API)
     16. Automation Idea C: Proactive GitHub Actions (PR Validators, Cron Audits, Config-as-Code)
     17. Security Golden Rules (6 Habits for Safe Automation)
     18. Recap & Your 7-Day Action Plan

---

This repository is your complete, self-paced path from **GitHub beginner** to **office-ready professional**. Everything you need is written here. Work at your own speed, tick the checklist as you go, and message your assistant with screenshots whenever you get stuck.

**Practice repo:** [hello-world](https://github.com/ravi0123456/hello-world) — use this for almost every hands-on task.

---

## How to use this guide

1. Read one chapter at a time (suggested order below).
2. Do every **Practice** task yourself on GitHub or in VS Code.
3. When a screen does not match the guide, take a screenshot and ask your assistant.
4. Tick the progress checklist on this page as you finish each stage.
5. Keep `glossary.md` open in another tab — it explains every new word in one line.
6. **Reading tip:** on a computer, open each chapter on github.com so tables and diagrams show as formatted pages. On a phone, use the github.com page in your browser and turn the phone sideways for wide tables; plain-text (ASCII) diagrams read well on a small screen.

You do **not** need to finish everything in one day. Steady practice beats rushing.

If you are an IDMC admin who wants to practice the product, start at [idmc-meridian/README.md](idmc-meridian/README.md) and do one session per sitting. If Git is new and you need the work deploy path, do chapter 00, then the meridian path, then 06, then 07.

---

## Table of contents

| # | Chapter | What you learn |
|---|---------|----------------|
| **START** | **[00-complete-git-github-informatica-masterguide.md](00-complete-git-github-informatica-masterguide.md)** | **Complete Master Guide:** Git & GitHub from zero, your real 3-repo setup, SIT→PROD flow, real-time automations, security rules, 7-day plan |
| **VIDEO** | **[videos/git_github_informatica_complete_guide.mp4](videos/git_github_informatica_complete_guide.mp4)** | **Complete Narrated Animated Video (~14 min, 18 scenes):** Brisk Indian English walkthrough covering Git basics, CLI, 3-repo architecture, SIT→PROD pipeline, 3 automation patterns, security & 7-day plan |
| 0 | [00-git-cicd-from-scratch.md](00-git-cicd-from-scratch.md) | Git, GitHub, YAML, Groovy, Jenkins, CI/CD from zero, tied to our IDMC path |
| 1 | [01-foundations.md](01-foundations.md) | Account, repos, README, public/private, commits, editing on github.com, branches |
| 2 | [02-daily-workflow.md](02-daily-workflow.md) | Git on Windows, clone, commit, push, pull, .gitignore, GitHub Flow, common errors |
| 3 | [03-office-team.md](03-office-team.md) | Issues, PRs, code review, merge, collaborators, forks, what done looks like |
| 4 | [04-pro-tools.md](04-pro-tools.md) | Actions (CI), Releases, security (2FA, tokens), Projects, useful Settings |
| 5 | [05-office-playbook.md](05-office-playbook.md) | Daily office checklist: branch, commit, PR, review, hotfix habits |
| 6 | [06-idmc-cicd-picture.md](06-idmc-cicd-picture.md) | Our IDMC source control vs Jenkins CI/CD, org by org |
| 7 | [07-idmc-dev-to-sit-practice.md](07-idmc-dev-to-sit-practice.md) | Safe first steps to deploy a few tagged assets from DEV to SIT |
| 8 | [08-why-so-many-repos-and-who-owns-what.md](08-why-so-many-repos-and-who-owns-what.md) | Toolbox, Rulebook, Work Order: why there are many repos, how a `flo_*.yml` change starts a deployment, the SIT to PROD flow, field split, ServiceNow patterns, who owns what |
| 9 | [idmc-meridian/README.md](idmc-meridian/README.md) | Meridian story as hands-on IDMC and MDM SaaS practice, one session at a time |
| — | [glossary.md](glossary.md) | One-line definitions of every important term |

---

## Suggested order and time

| Stage | Chapters | Rough time | Goal |
|-------|----------|------------|------|
| **From zero** | 00 | 30–45 min | Know what Git, YAML, Groovy, and CI/CD each do |
| **Beginner** | 01 + glossary | 2–3 hours | Comfortable on github.com |
| **Daily use** | 02 | 3–4 hours | Clone, commit, push from VS Code |
| **Team ready** | 03 | 2–3 hours | Issues, PRs, reviews |
| **Pro tools** | 04 | 2 hours | CI basics, security habits |
| **Office day** | 05 | 1–2 hours | Reusable playbook every workday |
| **IDMC practice** | [idmc-meridian](idmc-meridian/README.md) sessions 0–14 | one sitting each | Understand IDMC and MDM by running jobs, not by reading only |
| **IDMC admin** | 06 then 07, after meridian session 14 | 1–2 hours | See how our orgs deploy, then try one small DEV to SIT test |
| **IDMC admin** | 08, after 06 and 07 | 30–45 min | Understand why there are many repos, who owns each one, and where to change things safely |

---

## Progress checklist

### From zero
- [ ] I can say Git is the history tool and GitHub.com is only one website that hosts it
- [ ] I know YAML is a settings form, not a program
- [ ] I know Groovy is the Jenkins recipe I should not edit on day one
- [ ] I know a commit of `flo_dev.yml` is what starts the deploy robot

### Foundations
- [ ] I can open my GitHub profile and find my repos
- [ ] I understand Public vs Private
- [ ] I edited a file on github.com and created a commit
- [ ] I know what `main` means
- [ ] I completed Practice tasks on [hello-world](https://github.com/ravi0123456/hello-world)

### Daily workflow
- [ ] Git is installed on my Windows 11 PC
- [ ] I cloned a repo into VS Code
- [ ] I can run status, add, commit, push
- [ ] I created a branch and opened a Pull Request
- [ ] I know why we do not commit secrets

### Office and team
- [ ] I created an Issue with a clear title
- [ ] I opened a PR and asked for review
- [ ] I know merge vs conflict at a basic level
- [ ] I understand collaborators vs organizations

### Pro tools and habits
- [ ] I know what GitHub Actions / CI means
- [ ] 2FA is on (or I have a plan to enable it)
- [ ] I can follow the office playbook for a new feature

### Meridian practice (one session at a time)
- [ ] Session 0: non-production org chosen, fake CSV files saved
- [ ] Session 1: flat file connection test successful
- [ ] Session 2: first mapping task succeeded in Monitor
- [ ] Session 5: taskflow succeeded and the schedule is disabled
- [ ] Session 10: one Ava master, two source rows, North phone wins for Noah

### IDMC at work
- [ ] I can point to the on-prem repo URL and the YAML file that starts a deploy
- [ ] I know source control in IDMC is not the same as the Jenkins deploy path
- [ ] I know why PROD can have no source-control settings
- [ ] I have a named test tag ready before I commit `flo_dev.yml`
- [ ] I did not tag `MERIDIAN_PRACTICE` or edit a flow YAML for it

---

## Your links (bookmark these)

- This guide: https://github.com/ravi0123456/github-mastery-guide
- From scratch: https://github.com/ravi0123456/github-mastery-guide/blob/main/00-git-cicd-from-scratch.md
- Practice repo: https://github.com/ravi0123456/hello-world
- IDMC picture: https://github.com/ravi0123456/github-mastery-guide/blob/main/06-idmc-cicd-picture.md
- DEV to SIT practice: https://github.com/ravi0123456/github-mastery-guide/blob/main/07-idmc-dev-to-sit-practice.md
- Why so many repos: https://github.com/ravi0123456/github-mastery-guide/blob/main/08-why-so-many-repos-and-who-owns-what.md
- Meridian practice (start here for IDMC/MDM hands-on): https://github.com/ravi0123456/github-mastery-guide/blob/main/idmc-meridian/README.md

---

**Start here first →** [Complete Git, GitHub & Informatica Master Guide](00-complete-git-github-informatica-masterguide.md) & [Animated Video](videos/git_github_informatica_complete_guide.mp4)
