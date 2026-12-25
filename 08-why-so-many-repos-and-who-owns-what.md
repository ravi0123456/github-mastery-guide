# Chapter 08: Why so many repositories, and who owns what

This chapter answers a common question: *"Why are there so many repositories (app repos, config repos, Jenkins pipeline repos)? Does every team need its own repo and its own `flo_sit.yml` / `flo_master.yml`? How do all teams work at the same time without breaking each other? And where do I go when something needs to be changed?"*

It is written for an Informatica IDMC admin who is new to Git and GitHub. Every new word is explained before it is used.

> **Privacy note:** This guide is public, so all names here are made-up, generic examples (for example `EU-CLAIMS-WORKVIEW`). The real names at work look different, but the pattern is the same.

---

## How to read this chapter

1. Read it **top to bottom, one section at a time**. Each section answers one question.
2. Read it on **github.com**: open this file in the repository, and GitHub shows it as a nicely formatted page with the diagrams drawn as pictures.
3. Keep [glossary.md](glossary.md) open in another tab for any word you do not know.
4. When you finish, do the 5 read-only exercises in **"Try it yourself"** on your office GitHub and Jenkins. They are safe: nothing is changed.
5. If a screen at work looks different from this chapter, take a screenshot and ask your assistant.

**Words you will see a lot:**

| Word | Simple meaning |
|---|---|
| **Repository (repo)** | One project folder stored in Git, together with its full change history. |
| **Branch** | A named copy of the repo, such as `sit`, `uat`, or `master`. Each environment usually has its own branch. |
| **Commit** | One saved change, with a short message saying what changed and why. |
| **Pull Request (PR)** | A request: "Please review my change on this branch and merge it." Someone else checks it before it goes in. |
| **Jenkins** | The automation server (the "robot") that runs builds and deployments. |
| **Jenkins job** | One saved automation in Jenkins, for example `EU-CLAIMS-WORKVIEW_sit`. |
| **Pipeline** | The list of steps a Jenkins job runs, written in Groovy code. |
| **Groovy** | The programming language Jenkins pipelines are written in. |
| **YAML (`.yml`)** | A simple settings file. Think of it as a filled-in order form, not a program. |
| **Nexus** | A storage warehouse where finished deployment packages (zip files) are kept, each with a build number. |
| **Webhook** | An automatic message GitHub sends to Jenkins: "Something just changed in this repo." |
| **Secrets vault** | A secure locker that stores passwords, so passwords never sit in GitHub files. |

---

## 1. Why so many repositories?

### The short answer

Each repository has **one job** and **one owner**. This idea is called **separation of concerns**: keep different responsibilities in different places, so a change in one place cannot accidentally break another.

If everything were in one giant repository, every team could change the shared deployment logic or the production addresses, and one mistake could stop every team at once.

### The restaurant analogy

Imagine a restaurant chain with many kitchens.

| Restaurant thing | In the CI/CD setup | What it is |
|---|---|---|
| **Each kitchen's own recipe book and order slips** | **App repo** (for example `EU-CLAIMS-WORKVIEW`) | The team's own code (`IICS/`, `SQLDW/`, `SHELL/` folders) and its own order forms `flo_sit.yml` and `flo_master.yml`. |
| **The central address book**: which branch kitchen delivers to which location | **`division-store`** (central environment-config repo) | Which target IDMC org, server paths, and environment settings belong to each app. |
| **The standard cooking procedure** that every kitchen follows | **`pipeline-templates`** (central pipeline template repo) | The main pipeline file, for example `v1/pipeline/scalable_module.groovy`. It lists the stages: check out, build, upload, deploy, notify. |
| **The shared kitchen tools** (knives, ovens, mixers) | **`jenkins-global-library`** (shared Groovy functions under `vars/`) | Reusable functions, for example one that exports and imports IDMC assets, one for database scripts, one for Linux scripts. |
| **The cook** who reads the order slip and follows the procedure | **The Jenkins job** | It does not hold the recipe itself. It follows the central procedure and uses the shared tools. |
| **The locked cupboard with the keys** | **The secrets vault** | Holds the service-user passwords Jenkins needs to call IDMC. |

The cook (Jenkins job) reads the order slip (the `flo_*.yml` file), checks the address book (`division-store`), follows the standard procedure (`pipeline-templates`), picks up the right tools (`jenkins-global-library`), and gets the keys from the locked cupboard (the vault).

### The four repository types

| Repo type | What it holds | Who owns it | Who edits it | How often it changes | What breaks if it is wrong |
|---|---|---|---|---|---|
| **App repo** (one per application) | The app's code folders and its own `flo_sit.yml`, `flo_uat.yml`, `flo_master.yml` | The application team | Developers on that team, through a branch and PR | Often (every release) | Only that app's deployment fails or deploys the wrong thing. |
| **`division-store`** (central config) | Per-app environment settings: target org addresses, server paths, which credentials to use | DevOps / platform team | DevOps, usually after a request from a team | Rarely | An app may deploy to the wrong environment or fail to find its target. |
| **`pipeline-templates`** (central pipeline) | The main pipeline script, for example `v1/pipeline/scalable_module.groovy` | DevOps / platform team | DevOps only | Rarely | Many apps' pipelines can fail at once, because many Jenkins jobs use it. |
| **`jenkins-global-library`** (shared tools) | Shared Groovy functions under `vars/`, including the IDMC export and import logic | DevOps / platform team | DevOps only | Rarely | Many apps' deployments can fail at once, for example every IDMC import. |

Notice the pattern: **app teams change their own repo often; the central repos change rarely and are controlled by DevOps.**

---

## 2. Does every application team have its own repository?

**Yes, usually.** The normal setup is **one repository per application**. Sometimes one team owns several applications; then it has several repos, or one repo that holds a few related apps. Either way, each application keeps its own files and its own `flo_*.yml` files.

### Why separate repos?

| Reason | Plain-English meaning |
|---|---|
| **Independent release schedules** | Team A can release on Monday and Team B on Friday. Neither has to wait for the other. |
| **Permissions** | Each team gets access only to its own repo. A team cannot accidentally change another team's code. |
| **Clean history** | The history of a repo shows only that app's changes, so it is easy to see who changed what. |
| **Smaller blast radius** | "Blast radius" means how much damage one mistake can cause. With separate repos, a mistake stays inside one app. |

### Why not one big shared repo for everyone?

| Problem with one shared repo | What happens |
|---|---|
| **Merge conflicts** | Two teams edit the same files at the same time, and Git cannot combine the changes automatically. |
| **One team's broken change blocks others** | If Team A breaks a shared file, Team B's deployment can fail too. |
| **Everyone sees and can change everyone's code** | It is harder to control who is allowed to change what. |
| **Messy history** | Hundreds of unrelated changes are mixed together. |

---

## 3. Does each team need its own `flo_sit.yml` and `flo_master.yml`?

**Yes.** Every app repo carries **its own copies** of these files. Teams do **not** edit one common shared file.

### Why each app needs its own files

Each `flo_*.yml` file describes **that one app**. For example, it holds:

- `deploy_override`: what to deploy, such as `IICS`, `DB`, `LScripts`, or a combination.
- `tagName`: the IDMC tag that marks the assets to promote.
- `folderPath`: which folder holds the database scripts.
- `build_number` and `source_env`: which already-built package to promote (used for higher environments).
- `notification_users`: who gets the result email.
- `app.code`: the Jenkins job path for this app.

Team A's tag name, folders, and email list are different from Team B's, so each app needs its own file.

### One file per branch

The CI/CD framework picks the file by the **branch name**:

| Branch | Control file | Typical job |
|---|---|---|
| `sit` | `flo_sit.yml` | Build the package (and deploy to SIT). |
| `uat` | `flo_uat.yml` | Promote to UAT. |
| `master` (or `main`) | `flo_master.yml` | Deploy the tested package to PROD. |

So in one app repo, the `sit` branch has its `flo_sit.yml`, and the `master` branch has its `flo_master.yml`. They can hold different values, because each branch is a separate copy.

### Why teams only fill in a small "order form"

The **logic** (how to export, import, upload, and notify) is **not** in the `flo_*.yml` file. It lives centrally in `pipeline-templates` and `jenkins-global-library`. The **addresses** (which org, which server path) live in `division-store`.

So the app team only writes a few lines in its own order form. It never copies or edits the pipeline code.

---

## 4. How do many teams work at the same time without stepping on each other?

Several simple rules keep teams apart:

| Rule | How it helps |
|---|---|
| **Separate repos** | Each team edits only its own files. |
| **Separate Jenkins jobs** | Usually one job per app per branch, for example `EU-CLAIMS-WORKVIEW_sit` and `EU-CLAIMS-WORKVIEW_master`. One app's run does not touch another app's job. |
| **Each run reads its own `flo_*.yml`** | A run for Team A reads Team A's order form only. |
| **Versioned central templates** | The template lives in a version folder such as `v1/`. DevOps can add a `v2/` later, and teams still on `v1` keep working until they choose to move. |
| **Branches and Pull Requests inside a repo** | When several developers on one team work at once, each uses a branch and opens a PR, so changes are reviewed before they merge. |
| **Nexus build numbers** | Each built package gets its own number (for example build 880). Packages from different apps and builds stay separate. |
| **Jenkins queue** | If many jobs start at the same moment, Jenkins lines them up and runs them one after another (or side by side if it has free workers). No run overwrites another. |

```mermaid
flowchart LR
    A["Team A app repo<br/>EU-CLAIMS-WORKVIEW"] --> JA["Jenkins job<br/>EU-CLAIMS-WORKVIEW_sit"]
    B["Team B app repo<br/>EU-POLICY-FEED"] --> JB["Jenkins job<br/>EU-POLICY-FEED_sit"]
    C["Team C app repo<br/>EU-BROKER-LOAD"] --> JC["Jenkins job<br/>EU-BROKER-LOAD_sit"]
    JA --> T["Shared central pieces<br/>pipeline-templates<br/>jenkins-global-library<br/>division-store"]
    JB --> T
    JC --> T
    T --> N["Nexus<br/>each app's packages<br/>with their own build numbers"]
```

The teams are separate on the left. They share the central pieces in the middle, but they only **read** them; they do not edit them.

---

## 5. Who owns and is responsible for what?

This table is a simple **RACI-style** view. RACI means: who is **Responsible** (does the work), who is **Accountable** (owns the result), who is **Consulted** (asked for advice), and who is **Informed** (told about it).

| Area | Application team | DevOps / platform team | Environment / config owners | Informatica admin team |
|---|---|---|---|---|
| Code in `IICS/`, `SQLDW/`, `SHELL/` folders | **Responsible and accountable** | Informed | Not involved | Consulted for IDMC questions |
| Values in `flo_*.yml` (tag, folder, deploy type, build number, emails) | **Responsible and accountable** | Consulted | Not involved | Consulted |
| Tagging IDMC assets for deployment | **Responsible** | Not involved | Not involved | Consulted |
| Raising PRs and testing in SIT | **Responsible** | Not involved | Not involved | Informed, and helps test |
| Choosing `build_number` for PROD | **Responsible** (with approver sign-off) | Not involved | Not involved | Informed |
| `pipeline-templates` | Informed | **Responsible and accountable** | Not involved | Consulted |
| `jenkins-global-library` | Informed | **Responsible and accountable** | Not involved | Consulted for IDMC API behaviour |
| Jenkins job setup and webhooks | Requests a new job | **Responsible and accountable** | Not involved | Informed |
| Secrets vault integration | Not involved | **Responsible and accountable** | Not involved | Consulted for service users |
| `division-store` (org addresses, environments, credential mappings) | Requests changes | Usually **responsible** | **Accountable** (often DevOps) | Consulted |
| IDMC orgs, service users' roles and permissions | Informed | Consulted | Not involved | **Responsible and accountable** |
| IDMC connections and runtime environments | Requests them | Not involved | Not involved | **Responsible and accountable** |
| Admin Jenkins form jobs (groups, users, connections, projects) | Requests them | Consulted | Not involved | **Responsible** |
| Troubleshooting failed API imports | Reports the failure | Helps with pipeline errors | Helps with config errors | **Responsible** for IDMC-side errors |

### Your role as an Informatica admin

You are usually **not** the owner of the app repos or the pipeline code. Your part is the **IDMC side**:

- Make sure the target project, connections, and runtime environment already exist in the target org.
- Make sure the service user Jenkins uses has the right roles and permissions.
- Run or support the admin form jobs (create groups, add users, create connections, create projects).
- When a deployment fails, read the Jenkins **Console Output** and the IDMC Monitor log to find out whether the problem is on the IDMC side (missing project, missing connection, permission, wrong tag) or in the pipeline.

---

## 6. Do we really need all these repositories?

**Yes.** It looks like a lot, but each one protects the others. Here is what would go wrong if they were merged.

| If we merged... | What would go wrong |
|---|---|
| **Pipeline code into every app repo** | If 600 apps each had their own copy, one bug fix would mean editing 600 copies. Some would be missed, and copies would slowly drift apart. With one central `pipeline-templates`, DevOps fixes the bug once. |
| **Environment addresses into app repos** | Every team could edit PROD addresses. A typo could send a deployment to the wrong org. Keeping them in `division-store` means only the owners change them. |
| **Shared Groovy tools into app repos** | Same problem as pipeline code: many copies, hard to fix, hard to keep consistent. |
| **Passwords into any repo** | Anyone who can read the repo could see them, and Git history keeps them forever. That is why passwords live in the secrets vault. |
| **All apps into one repo** | See section 2: conflicts, blocked teams, and weak permissions. |

### Admin form jobs are different

The **admin jobs** you run from a Jenkins form (create a group, add users to a group, create a connection, create a project) are **one-time admin tasks**, not application releases.

They do **not** need an app repo or `flo_*.yml` files. They usually have just:

1. **A Jenkins job** with a **Build with Parameters** form, and
2. **A script** (stored in Jenkins or in a script repo) that calls the IDMC REST API with the values you typed.

There is no package to store in Nexus and no promotion through SIT, UAT, and PROD, because you run the task directly in the org you choose on the form.

---

## 7. How they work together: one deployment, step by step

Example: a developer wants to deploy IDMC assets for the app `EU-CLAIMS-WORKVIEW` to SIT.

1. **Developer prepares IDMC.** The developer puts the same tag on the mappings, mapping tasks, and taskflows to deploy.
2. **Developer edits the app repo.** On the `sit` branch, the developer sets `deploy_override: 'IICS'` and `tagName` in `flo_sit.yml`, then commits (usually through a PR).
3. **Webhook.** GitHub sends an automatic message to Jenkins: "The `sit` branch of `EU-CLAIMS-WORKVIEW` changed."
4. **Jenkins job starts.** The job `EU-CLAIMS-WORKVIEW_sit` wakes up.
5. **Jenkins loads the pipeline template.** It loads `v1/pipeline/scalable_module.groovy` from `pipeline-templates`.
6. **The pipeline reads the order form.** It reads `flo_sit.yml` and sees what to deploy and which tag.
7. **The pipeline looks up `division-store`.** It finds the target org and environment settings for this app.
8. **The pipeline calls shared functions.** It uses the IDMC functions from `jenkins-global-library` (under `vars/`).
9. **The pipeline gets secrets.** It fetches the service-user password from the secrets vault at run time.
10. **IDMC REST API calls.** Jenkins logs in to IDMC, exports the tagged assets into a zip, stores the zip in **Nexus** with a build number, and imports it into the target org. In IDMC Monitor, this import shows as started by the API.
11. **Notification.** Jenkins emails the people listed in `notification_users` with success or failure.

For **PROD**, the team later puts the tested `build_number` in `flo_master.yml` on the `master` branch. Jenkins then **downloads that exact package from Nexus** and imports it into PROD. It does not build again.

```mermaid
flowchart TD
    D["1. Developer edits flo_sit.yml<br/>in the app repo"] -->|"2. Webhook"| J["3. Jenkins job<br/>EU-CLAIMS-WORKVIEW_sit"]
    P["pipeline-templates<br/>v1/pipeline/scalable_module.groovy"] -->|"4. loads"| J
    J -->|"5. reads"| F["flo_sit.yml<br/>what to deploy, tag name"]
    J -->|"6. looks up"| S["division-store<br/>target org and settings"]
    J -->|"7. calls"| L["jenkins-global-library<br/>shared IDMC functions"]
    V["Secrets vault"] -->|"8. password at run time"| J
    L -->|"9. export / import"| I["IDMC REST API"]
    L -->|"stores package"| N["Nexus<br/>build number"]
    J -->|"10. result email"| M["notification_users"]
```

---

## 8. Best way to modify things when needed

First ask: **"What exactly do I want to change?"** Then use this table.

| I want to change... | Go to... | Who approves | How |
|---|---|---|---|
| **What my app deploys** (tag name, folder path, deploy type, build number, email list) | The app's own repo: its `flo_sit.yml` / `flo_master.yml` on the right branch | The app team's reviewer (a tech lead for `master`) | Create a branch, edit, open a PR, get review, merge. Test in SIT first. |
| **Add a new application** | Ask DevOps for a new app repo, Jenkins jobs (one per branch), and a `division-store` entry | DevOps / platform team | Raise a request or ticket. Do not create these by hand unless you are asked to. |
| **Target org or environment settings** | `division-store` | The `division-store` owners (usually DevOps) | Raise a request to the owners. Do not edit it yourself unless you own it. |
| **A bug in how the IDMC import works** | `jenkins-global-library` (or `pipeline-templates`) | DevOps / platform team | Open a PR if you have access, or raise a ticket with the Console Output attached. |
| **An admin form job** (group, user, connection, project) | That job's script (in Jenkins or its script repo) | The owner of that admin job | Change through a branch and PR in the script repo, and test in a lower org first. |
| **Service user permissions in IDMC** | IDMC Administrator | Informatica admin team | Change in IDMC, following your change process. |

### Golden rules

1. **Never edit `master` / `main` directly in shared repos.** Use a branch and a Pull Request.
2. **Always use a branch and a PR**, even for a one-line change. Someone else reviews it.
3. **Test in SIT first**, then move up.
4. **Read the Console Output before changing anything.** It tells you which stage and which step failed.
5. **One change per PR**, and put the ticket number in the commit message, so the history explains why.
6. **Never put passwords in Git.**
7. **If you are not the owner, raise a request** instead of editing.

---

## 9. Try it yourself (5 read-only exercises)

All five are **read-only**. You only look; you do not change, commit, or run anything.

- [ ] **Exercise 1: Find both control files.** On the company GitHub server, open an app repo you can see. Switch the branch dropdown to `sit` and find `flo_sit.yml`. Then switch to `master` and find `flo_master.yml`. Compare `release` and `build_number`.
- [ ] **Exercise 2: See which template a job uses.** In the company Jenkins, open a CI/CD job (often named like `<APP>_sit`) and click **Configure** (or **View Configuration**). Scroll to the **Pipeline** section. Note the repository and the **Script Path** (for example `v1/pipeline/scalable_module.groovy`).
- [ ] **Exercise 3: Search the shared library.** In `jenkins-global-library`, open the `vars/` folder and look for file names related to IDMC or IICS. Just read; do not edit.
- [ ] **Exercise 4: Compare two teams.** Open `flo_sit.yml` from two different app repos. Notice they are separate files with different values, but the same structure.
- [ ] **Exercise 5: Read a run.** In Jenkins, open a finished build of a CI/CD job and click **Console Output**. Look for the stage names (checkout, build, upload, deploy, notify) and any error message.

After each exercise, write one line about what you saw. If something does not match this chapter, take a screenshot and ask your assistant.

---

## 10. Recap

1. There are many repos because each one has **one job and one owner**: app repos, `division-store`, `pipeline-templates`, and `jenkins-global-library`.
2. Each application usually has **its own repo**, so teams release independently and mistakes stay small.
3. Each app repo has **its own** `flo_sit.yml` and `flo_master.yml`. Teams never edit one shared order form.
4. The shared logic lives centrally, so app teams only fill in a few lines.
5. Teams work at the same time safely because of separate repos, separate Jenkins jobs, versioned templates, PRs, Nexus build numbers, and the Jenkins queue.
6. App teams own their code and `flo_*.yml` values; DevOps owns the central pipeline and library; config owners manage `division-store`; the Informatica admin team owns the IDMC side.
7. Admin form jobs need only a Jenkins job and a script, not app repos or `flo_*.yml` files.
8. To change something, find the right repo from the decision table, and always use a branch, a PR, and a SIT test first.

---

Previous chapter: [07-idmc-dev-to-sit-practice.md](07-idmc-dev-to-sit-practice.md) | Back to the guide home: [README.md](README.md) | Word list: [glossary.md](glossary.md)
