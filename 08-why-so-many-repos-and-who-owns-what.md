# Chapter 08: Why so many repositories, how a deployment really runs, and who owns what

This chapter answers these questions in plain English:

- Why are there so many repositories (app repos, config repos, shared-library repos)?
- Does every team need its own repo and its own `flo_sit.yml` / `flo_master.yml`?
- What actually starts a deployment, and what happens step by step from SIT to PROD?
- How do many teams work at the same time without breaking each other?
- Who owns what, and where do I go when something needs to be changed?
- How could ServiceNow fit in, for deployments and for admin tasks?

It is written for an Informatica IDMC admin who is new to Git and GitHub. Every new word is explained before it is used.

> **Privacy note:** This guide is public, so all names here are made-up, generic examples, such as `enterprise-devops/jenkins-shared-library`, `data-division/division-config-store`, and `data-division/eu-workview-app`. The real names at work look different, but the pattern is the same.

> **Updated version:** This chapter was revised after a read-only review of the real CI/CD repositories. It corrects two points from the first version: (1) a deployment is **not** started by a GitHub webhook straight into Jenkins; it is started by a **GitHub Actions workflow** that runs only when a `flo_*.yml` file changes. (2) IDMC export, import, and publish are done with Informatica's **`iics` command-line tool (CLI)**, which calls the IDMC REST API underneath.

---

## How to read this chapter

1. Read it **top to bottom, one section at a time**. Each section answers one question.
2. **On a computer:** open this file on github.com. GitHub shows it as a formatted page, and the Mermaid diagram is drawn as a picture.
3. **On a phone:** open the same github.com page in your mobile browser and turn the phone sideways for tables. If a table is still hard to read, use the **ASCII flow** in section 7, which is plain text and does not need a picture. You can also download the file and open it in any Markdown reader.
4. Keep [glossary.md](glossary.md) open in another tab for any word you do not know.
5. Lines marked **"Not fully confirmed"** are points the review could not see directly. Treat them as likely, and check with DevOps before relying on them.
6. When you finish, do the read-only exercises in **"Try it yourself"**. They are safe: nothing is changed.

**Words you will see a lot:**

| Word | Simple meaning |
|---|---|
| **Repository (repo)** | One project folder stored in Git, together with its full change history. |
| **Branch** | A named copy of the repo, such as `sit`, `uat`, or `master`. Each environment usually has its own branch. |
| **Commit** | One saved change, with a short message saying what changed and why. |
| **Pull Request (PR)** | A request: "Please review my change and merge it." Someone else checks it before it goes in. |
| **GitHub Actions** | GitHub's built-in automation. A workflow file in `.github/workflows/` runs automatically when something happens in the repo. |
| **Jenkins** | The automation server (the "robot") that runs builds and deployments. |
| **Pipeline** | The list of steps a Jenkins job runs, written in Groovy code. |
| **YAML (`.yml`)** | A simple settings file. Think of it as a filled-in form, not a program. |
| **Nexus** | A storage warehouse where finished deployment packages (zip files) are kept, each with a build number. |
| **CLI** | Command-line interface: a tool you run by typing commands, instead of clicking in a screen. |
| **AWX** | The web version of Ansible Tower. It runs Ansible playbooks (lists of automation steps) on servers, for example copying files to a Linux server. |
| **Secrets vault** | A secure locker for passwords, so passwords never sit in GitHub files. Examples: Conjur (CyberArk), Azure Key Vault. |

---

## 1. The 3-repo mental model: Toolbox, Rulebook, Work Order

The CI/CD setup uses three main kinds of repository. Each has one job.

| Mental model | Repository (generic example) | One-line job |
|---|---|---|
| **The Toolbox** | Shared library: `enterprise-devops/jenkins-shared-library` | Reusable code that does the real work. |
| **The Rulebook** | Division config store: `data-division/division-config-store` | Where and how each app is allowed to deploy. |
| **The Work Order** | App repo: `data-division/eu-workview-app` | The team's code, plus what to do this time. |

Two more central pieces take part: the **CI/CD Orchestrator** (`enterprise-devops/CICD-Orchestrator`), which joins the rulebook and the work order and starts Jenkins, and the **pipeline templates**, which the orchestrator picks from. More on these in section 7.

### 1a. The Toolbox: `jenkins-shared-library`

- Holds reusable **Groovy, Python, and Shell** code.
- Supports **200+ applications**, so one fix helps every app.
- Examples of what it contains:
  - Informatica **`iics` CLI** steps: export, import, publish, and backup.
  - A **SQL runner** for database scripts, with checks.
  - **Nexus** upload and download.
  - **AWX** playbooks that copy Linux files.
- **Owned by Central DevOps.** A `CODEOWNERS` file names the DevOps team as the owner of these files, so changes need their review.

### 1b. The Rulebook: `division-config-store`

- There is **one division store per GitHub organization** (a GitHub organization is a shared account that holds many repos).
- It holds **one YAML file per app**, under `v1/<app-name>.yml`. For example: `v1/eu-workview-app.yml`.
- That file holds the app's **environment and security settings**, such as:
  - which pipeline **template** to use,
  - the **Jenkins agent label** (which Jenkins worker machine runs the job),
  - **database hosts**,
  - **credential IDs** (the *names* of stored credentials, **never the passwords themselves**),
  - **Ansible** server limits (which servers AWX may touch),
  - **approver lists**,
  - the **Jira project** used for approvals.

**Important fact: the division store also has environment branches.**

The division store has its own `sit`, `uat`, and `master` branches. The **same app file** can hold **different values** on each branch. Example for one app:

| Setting in `v1/eu-workview-app.yml` | On the `sit` branch | On the `master` branch (PROD) |
|---|---|---|
| SQL server | The SIT SQL host | The PROD SQL host |
| DB credential ID | The SIT credential name | The PROD credential name |
| Ansible limit | The SIT server group | The PROD server group |
| Approvers | None | A list of approver emails |

So the environment decides **which branch of the rulebook** is read, and that branch decides the real servers and approvers.

**The "Division Wins" merge rule.**

Before a run, the orchestrator **merges** two files into one set of settings:

1. the app's settings from the division store (`v1/<app-name>.yml`), and
2. the app's own `flo_<branch>.yml`.

If both files set the same thing, **the division store value wins**. This means an app team **cannot** change production hosts or approvers by editing its own repo. Those controls stay with the rulebook owners.

### 1c. The Work Order: the app repo

- Holds the team's own code: **SQL scripts, IICS lists, shell scripts, and parameter files**.
- Holds small **branch control files**: `flo_sit.yml`, `flo_uat.yml`, `flo_master.yml`.
- These files say **what to do this time**, for example "deploy IICS assets with this tag" or "deploy build 971 from SIT".

### Why split it this way?

- **Control:** environment and security settings sit where app teams cannot change them.
- **Reuse:** one library fix reaches every app.
- **Separation:** app teams only touch their own repo.

---

## 2. Does every application team have its own repository?

**Yes, usually.** The normal setup is **one repository per application**, and **one file per app** in the division store. Sometimes one team owns several applications; then it has several repos.

| Reason | Plain-English meaning |
|---|---|
| **Independent release schedules** | Team A can release on Monday and Team B on Friday. Neither waits for the other. |
| **Permissions** | Each team gets access only to its own repo. |
| **Clean history** | A repo's history shows only that app's changes. |
| **Smaller blast radius** | "Blast radius" means how much damage one mistake can cause. A mistake stays inside one app. |

**Why not one big shared repo for everyone?** Two teams editing the same files cause merge conflicts, one team's broken change can block others, everyone can see and change everyone's code, and the history becomes a mix of unrelated changes.

---

## 3. Does each team need its own `flo_sit.yml` and `flo_master.yml`?

**Yes.** Every app repo carries **its own copies**. Teams do **not** edit one common shared file.

The CI/CD framework picks the file by the **branch name**:

| Branch | Control file | Typical job |
|---|---|---|
| `sit` | `flo_sit.yml` | Build the package (`release: build`). |
| `uat` | `flo_uat.yml` | Promote to UAT. |
| `master` | `flo_master.yml` | Deploy the tested package to PROD (`release: deploy`). |

Each branch is a separate copy, so `flo_sit.yml` and `flo_master.yml` can hold different values.

The **logic** is not in these files. It lives in the shared library and templates. The **where and how** lives in the division store. So the app team only fills in a small work order.

---

## 4. Field-by-field split: rulebook vs. work order

### Which file holds what

| Division store `v1/<app-name>.yml` ("where and how") | App repo `flo_sit.yml` / `flo_master.yml` ("what, this time") |
|---|---|
| `app_type` (for example `iics`) | `release` |
| `deploy_type` | `deploy_override` |
| `jenkins_template` (for example `pipeline_managed`) | `folderPath` |
| Agent label (`override_slave_label`) | `tagName` |
| `hostEndpoint`, `dbName` | `publishEnabled`, `publishFilePath` |
| Credential IDs (`credentialId`, `buildCredentialId`, `deployCredentialId`) | `r360_target_path` |
| `podHostName` | `scripts_target_path` |
| `ansibleServerLimit`, `ansibleCredentialName` | `params_target_path` |
| `sql_validation_approvers`, `non-dev-environments` | `notification_users` |
| `approvers`, `jira.*`, `code_scanner` | `build_number`, `source_env` (`flo_master.yml` only) |
| | Metadata block: `app.*`, `build_tool`, `artifacts`, `poll_interval` (marked "do not modify") |

The division file holds credential **IDs** (names), never passwords.

### What each key means

| Key | Plain-English meaning |
|---|---|
| `release` | What kind of run this is. `build` = build the package only. `deploy` = deploy an existing package. `build_deploy` = do both. Comments in the app files say: `build` builds only, `deploy` deploys an existing build, `build_deploy` does both. Database scripts run only when `release` is `deploy` or `build_deploy`. |
| `deploy_override` | What to deploy: `DB`, `IICS`, `LScripts`, or combinations such as `DB,IICS`. The pipeline uses this to choose which steps to run. |
| `tagName` | The IDMC tag on the assets to promote. The build runs `iics list -q "tag==<tag>"` and then `iics export` for exactly those objects. |
| `publishEnabled`, `publishFilePath` | For publishing taskflows. The publish step runs `iics publish -f <file>`, and the file is a list of `.TASKFLOW` paths. **Not fully confirmed:** no shared-library code was found that reads `publishEnabled` itself, so the exact switch may live in the template that was not reviewed. |
| `r360_target_path`, `scripts_target_path`, `params_target_path` | Destination folders on the Linux Informatica server, or `NA` to skip. The AWX Linux deploy playbook uses them. The zip must contain `Param/`, `Scripts/`, and `R360/` folders with no subfolders. Parameter files must be `.par`, `.parm`, or `.prm`. R360 files must be `.csv`. Scripts must be `.sh`, `.ksh`, `.sql`, `.head`, `.template`, `.env`, `.lst`, or `.conf`. |
| `app.code` | By its comment, the name of the Jenkins job, with the branch added as a suffix. |
| `app.name` | The **join key**: the name of this app's YAML file in the division store. The orchestrator uses it to fetch `v1/<app-name>.yml`. |
| `artifacts` | Names the package zip and where to find it, for example `<app-name>.zip: iics/sit`. **Not fully confirmed:** the code that reads this value was not visible. |
| `poll_interval` | A comment says this is for polling SCM (Jenkins checking Git on a timer). It is set to `disabled`, and the library says polling is disabled. Deployments are started by GitHub Actions instead (section 6). |
| `build_number` | Which earlier build to promote, for example `971`. Used with `source_env` to find the package in Nexus. |
| `source_env` | Which environment the build came from, for example `sit`. |

---

## 5. Who owns and is responsible for what?

| Owner | What they own or do |
|---|---|
| **Central DevOps** | The shared library (protected by `CODEOWNERS`), the division store, the pipeline templates, the orchestrator, Jenkins job setup, and the secrets vault integration. |
| **Division and admin owners** | Entries in the division store (one division store can hold a few hundred app entries). Changes go through them. |
| **Application team** | Their code, the `flo_*.yml` fields they are told to edit, the notification list, tagging IDMC assets, PRs, SIT testing, and choosing `build_number` for PROD. |
| **Approvers (master)** | Approve the Jira "Deploy" ticket before a PROD deployment continues. |
| **Informatica admin team** | IDMC orgs, service users' roles and permissions, connections, runtime environments, admin jobs (groups, users, connections, projects, Secure Agent restarts), and troubleshooting IDMC-side failures. |

### Your role as an Informatica admin

- Make sure the target project, connections, and runtime environment already exist in the target org.
- Make sure the service user used by the pipeline has the right roles and permissions.
- Run or support admin tasks (section 9).
- When a deployment fails, read the Jenkins **Console Output** and the IDMC Monitor log to see whether the problem is on the IDMC side (missing project, missing connection, permission, wrong tag) or in the pipeline.

---

## 6. How jobs actually get triggered

This is the part that is easy to get wrong.

1. A developer edits code and `flo_sit.yml` (or `flo_master.yml`), opens a PR, and merges it.
2. Each app repo has a **GitHub Actions workflow**: `.github/workflows/trigger-cicd.yml`.
3. That workflow runs on a push to **any branch**, **but only when a file matching `**/flo_*.yml` changed**.
4. **A merge that does not touch a `flo_*.yml` file does not start a deployment.** Changing only SQL or IICS files is not enough; the `flo_*.yml` file must change too.
5. The workflow calls the central **CI/CD Orchestrator**.
6. Jenkins does not watch GitHub itself: polling is `disabled`, and the GitHub Actions workflow plus the orchestrator drive Jenkins.

**Not fully confirmed:** an older description mentions a different starter ("init-flo"). How that relates to the GitHub Actions workflow was not visible.

**Manual runs:** none of the files checked describes running a job by hand.

---

## 7. The end-to-end flow

### Step by step

**Start (both environments)**

1. Developer edits code and `flo_<branch>.yml`, opens a PR, and merges.
2. If a `flo_*.yml` file changed, `.github/workflows/trigger-cicd.yml` runs.
3. The workflow calls `CICD-Orchestrator`.
4. The orchestrator fetches `v1/<app.name>.yml` from the division store. **Not fully confirmed:** that it uses the division-store branch matching the environment is a likely reading, not something the docs state.
5. It merges that file with `flo_<branch>.yml` (**division wins**) and validates it against `schema_version`.
6. It picks the pipeline template and creates or runs the Jenkins job.
7. The job runs on a Jenkins agent. Credentials are looked up **by ID** in the Jenkins folder: either a Conjur (CyberArk) secret or a Jenkins username/password credential.

**On `sit` (`release: build`)**

8. **DB:** SQL syntax check and `DROP` detection. If a `DROP` is found, it emails the approvers and pauses Jenkins for a manual **Proceed** gate (1 hour).
9. **IICS:** `iics list -q "tag==<tag>"`, then `iics export`.
10. The result is zipped and uploaded to **Nexus** as a numbered build, for example build `#971`.
11. An email goes to `notification_users`.

**On `master` / PROD (`release: deploy`)**

12. Later, the team sets `build_number: 971`, `source_env: sit`, and `release: deploy` in `flo_master.yml`, and merges a PR.
13. The same trigger runs. A **Jira approval gate** creates a Jira **"Deploy"** ticket assigned to the `master` approvers. The ticket goes from **OPEN** to **APPROVED**. **Not fully confirmed:** how an APPROVED status then resumes the deployment was not visible.
14. Jenkins fetches the **exact tested build zip** from Nexus. It does **not** rebuild.
15. **DB:** runs the SQL scripts in the order listed in `dynafloDbSeq.txt`, on the PROD database.
16. **IICS:** first **backs up the existing PROD objects to Nexus**, then runs `iics import`, then optionally `iics publish`. Any WARNING from publish counts as a failure.
17. **Linux files** (`.PRM` parameter files, shell/SQL scripts, R360 `.csv` files): Jenkins calls **AWX** to validate, back up, and deploy the files onto the Linux Informatica server.
18. **R360:** deployed with scripts, using a secret from **Azure Key Vault**.

**Two facts worth knowing**

- IDMC is driven through the **`iics` command-line tool**, not by Groovy code calling REST directly. The `iics` tool talks to IDMC's REST API underneath, which is why IDMC Monitor shows **Start Method: API**.
- No PowerCenter command-line tools (`pmrep`, `infacmd`, `pmcmd`) are used. `.PRM` files are simply **copied as files**.

**Two warnings found in the app files**

- The app files set `artifacts_validation: disable` and `follow_hierarchy: disable`. By the file's own comment, the checks that the artifact exists and was deployed to the previous environment are off. A wrong `build_number` would fail at download rather than being caught up front.
- The `iics` scripts set the region and pod host themselves.

### ASCII flow (easy to read on a phone)

```
Developer edits code + flo_<branch>.yml
        |
        v
Open PR  ->  merge
        |
        v
Did a flo_*.yml file change?
   NO  -> stop (no deployment)
   YES -> continue
        |
        v
GitHub Actions: .github/workflows/trigger-cicd.yml
        |
        v
CICD-Orchestrator
   1. fetch v1/<app.name>.yml from division-config-store
   2. merge with flo_<branch>.yml (division wins)
   3. validate against schema_version
   4. pick template, run Jenkins job
        |
        v
Jenkins agent gets credentials by ID
(Conjur / CyberArk or Jenkins credential store)
        |
        +---------------- sit (release: build) ---------------+
        |  DB:   syntax check + DROP check                     |
        |        (DROP found -> email + Proceed gate, 1 hour)  |
        |  IICS: iics list by tag -> iics export               |
        |  zip -> upload to Nexus (build #971)                 |
        |  email notification_users                            |
        +-----------------------------------------------------+
        |
        +------------- master / PROD (release: deploy) -------+
        |  flo_master.yml: build_number 971, source_env sit    |
        |  Jira "Deploy" ticket -> approvers (OPEN->APPROVED)  |
        |  download exact build #971 from Nexus (no rebuild)   |
        |  DB:    run SQL in dynafloDbSeq.txt order            |
        |  IICS:  back up PROD objects to Nexus                |
        |         -> iics import -> optional iics publish      |
        |  Files: AWX validate -> backup -> deploy to Linux    |
        |  R360:  scripts using Azure Key Vault secret         |
        +-----------------------------------------------------+
```

### Mermaid flowchart (drawn as a picture on github.com)

```mermaid
flowchart TD
    A["Developer edits code and flo branch yml"] --> B["Open PR and merge"]
    B --> C{"Did a flo yml file change?"}
    C -->|"No"| Z["No deployment"]
    C -->|"Yes"| D["GitHub Actions trigger-cicd.yml"]
    D --> E["CICD-Orchestrator"]
    F["division-config-store v1 app yml"] --> E
    E --> G["Merge settings, division wins, validate schema"]
    G --> H["Pick template and run Jenkins job"]
    V["Credentials by ID: Conjur or Jenkins store"] --> H
    H --> S["sit branch: release build"]
    H --> M["master branch: release deploy"]
    S --> S1["DB checks, IICS list and export by tag"]
    S1 --> N["Zip uploaded to Nexus as build 971"]
    M --> M1["Jira Deploy ticket to approvers"]
    N --> M2["Download exact build 971 from Nexus"]
    M1 --> M2
    M2 --> M3["DB scripts, IICS backup import publish, AWX file copy, R360"]
```

---

## 8. How do many teams work at the same time without stepping on each other?

| Rule | How it helps |
|---|---|
| **One repo per app, one division-store file per app** | Different teams edit different files. |
| **Environment branches** | `sit`, `uat`, and `master` values stay apart, in both the app repo and the division store. |
| **Division Wins** | App teams cannot override division settings. |
| **Shared library is read, not edited, by app teams** | Central code stays consistent. |
| **Separate Jenkins jobs** | Usually one job per app per branch. |
| **Nexus build numbers** | Each package has its own number. |
| **Branches and PRs inside a team** | Changes are reviewed before they merge. |

**Not fully confirmed:** the review found no direct evidence of how two runs of the same app at the same moment are handled.

---

## 9. ServiceNow: deployments vs. admin tasks

There are two clean patterns. Keep them separate in your mind.

### Pattern A: Deployments started from ServiceNow (GitOps)

**GitOps** means Git is the source of truth, and a change in Git is what starts the automation.

1. A user raises a **ServiceNow catalog request** for a deployment.
2. ServiceNow calls the **GitHub Enterprise API** to open a PR (or commit) that updates `flo_master.yml`.
3. The merge changes a `flo_*.yml` file, so `.github/workflows/trigger-cicd.yml` runs.
4. `CICD-Orchestrator` runs, the **Jira approval** gate still applies, and Jenkins deploys.

Because the change still goes through Git, **all the normal controls stay in place**: history, review, the Division Wins rule, and approval.

**Important:** this is a **design proposal**. The review found no API entry point for ServiceNow in the shared library, and said this design is its own analysis, not something the repos describe.

Inputs such a request would need: `release`, `build_number`, `source_env`, `deploy_override`, `folderPath`, `tagName`, `publishEnabled`, `publishFilePath`, the three target paths, and at least one `notification_users` email. The metadata block should be left as it is.

Preconditions: the division file must already exist on the right branch, the Jenkins job and credentials must exist, and the build must already be in Nexus.

### Pattern B: Non-deployment admin tasks (direct)

Tasks such as **restarting a Secure Agent, creating a user, or resetting a password** are **not deployments**. They do not build or promote a package.

They go **ServiceNow -> AWX or Jenkins directly**, outside the deployment pipeline. They do not need an app repo or `flo_*.yml` files.

The review noted that calling AWX or Jenkins directly would skip the Jira approval gate and the promotion-order check that the central CI/CD path applies. That is fine for admin tasks, but it is a reason **not** to use this direct path for deployments.

| | Pattern A: Deployment | Pattern B: Admin task |
|---|---|---|
| Examples | Promote build 971 to PROD | Restart Secure Agent, create user, reset password |
| Path | ServiceNow -> GitHub PR on `flo_master.yml` -> GitHub Actions -> Orchestrator -> Jira approval -> Jenkins | ServiceNow -> AWX or Jenkins directly |
| Uses app repo and `flo_*.yml`? | Yes | No |
| Keeps approval and promotion checks? | Yes | No (not needed for admin tasks) |

---

## 10. Do we really need all these repositories?

**Yes.**

| If we merged... | What would go wrong |
|---|---|
| **Shared library code into every app repo** | Hundreds of copies to fix when a bug is found. |
| **Division settings into app repos** | App teams could change PROD hosts and approvers. The Division Wins rule would be lost. |
| **Passwords into any repo** | Anyone who can read the repo could see them, and Git history keeps them forever. |
| **All apps into one repo** | Conflicts, blocked teams, and weak permissions. |

---

## 11. Best way to modify things when needed

| I want to change... | Go to... | Who approves | How |
|---|---|---|---|
| **What my app deploys this time** (tag, deploy type, build number, emails, target paths) | The app repo's `flo_sit.yml` / `flo_master.yml` | The app team's reviewer; `master` also goes through the Jira approval gate | Branch, edit, PR, review, merge. Remember: the deployment starts only if a `flo_*.yml` file changes. |
| **Where or how my app deploys** (DB host, credential ID, approvers, agent label) | `division-config-store`, the right environment branch | Division store owners / Central DevOps | Raise a request. App teams cannot override these from their own repo. |
| **A bug in export, import, SQL, Nexus, or AWX steps** | `jenkins-shared-library` | Central DevOps (`CODEOWNERS`) | PR or ticket, with the Console Output attached. |
| **How triggering or orchestration works** | `.github/workflows/trigger-cicd.yml` or `CICD-Orchestrator` | Central DevOps | Raise a ticket. |
| **An admin task job** | That job's AWX template or Jenkins script | The admin job owner | Branch and PR, test in a lower environment first. |

### Golden rules

1. Never edit `master` directly in shared repos. Use a branch and a PR.
2. Test in SIT first.
3. Read the Console Output before changing anything.
4. One change per PR, with the ticket number in the commit message.
5. Never put passwords in Git.
6. If you are not the owner, raise a request instead of editing.

---

## 12. Try it yourself (read-only exercises)

All of these are **read-only**. You only look.

- [ ] **Exercise 1:** In an app repo, open `.github/workflows/trigger-cicd.yml`. Find the rule that limits the run to changes in `**/flo_*.yml`.
- [ ] **Exercise 2:** In the same app repo, switch between the `sit` and `master` branches and compare `flo_sit.yml` and `flo_master.yml` (`release`, `build_number`, `source_env`).
- [ ] **Exercise 3:** In the division store, switch between `sit` and `master` and open the same `v1/<app-name>.yml`. Note which values differ.
- [ ] **Exercise 4:** In the shared library, open `vars/` and look for file names about `iics`, Nexus, or AWX.
- [ ] **Exercise 5:** In an app repo, open the **Actions** tab and look at a past run of the trigger workflow.
- [ ] **Exercise 6:** In Jenkins, open a finished build's **Console Output** and find the `iics` commands and the Nexus upload or download.

---

## 13. Recap

1. Think of three repos: the **Toolbox** (shared library), the **Rulebook** (division config store), and the **Work Order** (app repo).
2. The division store has its own `sit`, `uat`, and `master` branches with different values, and **division values win** over the app's `flo_*.yml`.
3. Each app has its own repo and its own `flo_*.yml` files.
4. A deployment starts only when a **`flo_*.yml`** file changes; a **GitHub Actions workflow** then calls the **CI/CD Orchestrator**, which runs Jenkins.
5. On `sit`, the build exports by tag and stores a numbered zip in **Nexus**. On `master`, after **Jira approval**, the exact zip is downloaded and deployed.
6. IDMC work is done by the **`iics` CLI**; Linux files are copied by **AWX**; there are no PowerCenter command-line tools.
7. ServiceNow deployments should go **through Git** (Pattern A); admin tasks can go **directly** to AWX or Jenkins (Pattern B).
8. Change only what you own, through a branch and PR, and test in SIT first.

---

Previous chapter: [07-idmc-dev-to-sit-practice.md](07-idmc-dev-to-sit-practice.md) | Back to the guide home: [README.md](README.md) | Word list: [glossary.md](glossary.md)
