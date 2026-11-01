# Customer 360 developer course

This file is the October 2025 course **Customer 360 SaaS for Developers** (C360SaaS-OCT25-DEV-202510), written so you can read every topic and every lab without clicking them.

The people in this file are the course people only: **Tara**, the travel company **Travel Infa**, **Robert Davis**, **Melissa Davis**, **Trevor Global Solutions**, and the class files such as `Person_Data.csv`. This file does not use any other practice project.

**Read these steps. Do not run them in your company org.** The course tenant is a classroom. Its first lab deletes Person and Organization data. Your org already has live customers. Purge, match, import, and API create would change that data.

The pictures below are maps of the screens. They are not copies of the course PDF figures. When you open this file on GitHub, the diagrams draw themselves.

`<SN>` means the student's own suffix. The course example is Tara, so a folder is `TaraStudent01_Customer360` and a field group is `TripDetails_Tara`.

## How the course fits together

```mermaid
flowchart LR
  setup[Lab 0 clean the classroom]
  model[Module 2 draw Person]
  load[Module 3 type and import people]
  match[Module 4 match and approve]
  learn[Module 5 teach the model]
  tree[Module 6 tree and charts]
  api[Module 7 same work by API]
  family[Module 8 Family form]
  setup --> model --> load --> match --> learn --> tree --> api --> family
```

Two apps do the work.

```mermaid
flowchart TB
  admin[Administrator: users, agent, license]
  shop[Customer 360: the shop a clerk uses]
  workshop[Business 360 Console: the workshop a developer uses]
  admin --> shop
  admin --> workshop
  workshop -->|forms, rules, jobs| shop
```

| You want to | Open |
|---|---|
| Draw a form, a rule, a rank, a tree shape, or a job | Business 360 Console |
| Type a person, search, import a file, approve, or open a real tree | Customer 360 |
| Add a user or a license | Administrator |

A save in the workshop shows in the shop after a refresh. The course uses Ctrl+F5.

## The course story

Tara works at Travel Infa. The company sells trips. She must:

1. Start from the forms the product already has: **Person** and **Organization**.
2. Add a repeating group, **Trip Details**, for number of trips, loyalty status, and passport number.
3. Reject a loyalty reward when the person has fewer than two trips.
4. Rank which system wins when two sources disagree, and let old values lose trust over time.
5. Copy the Person match model and replace its rules.
6. Type Robert Davis, his employer Trevor Global Solutions, and his spouse Melissa Davis.
7. Import a file of people and a file of organizations.
8. Run match. The strict rule finds no auto-merge. A manager approves the pairs that remain.
9. Compare a small file to the masters and download the pairs, without storing that file.
10. Know how a model is trained, without training on this data.
11. Draw a company tree: Informatica Business Solutions, the people who work there, and the company it bought, GreenBay Technologies.
12. Put two charts on the home page, then delete that practice dashboard.
13. Do the same read and update through the API.
14. Add a custom form, **Family SJD**, for a family travel package.

Read the picture below as the project being built. Each box is one object the course creates. Nothing in this picture is a second practice project.

```mermaid
flowchart TB
  person[Person already in the product]
  trip[TripDetails_Tara added under Person]
  rules[MinNoOfTrips and Min_Len_Checker]
  rank[Source rank and decay]
  model[TaraStudent01_C360_Ruleset published]
  typed[Robert Davis, Melissa Davis, Trevor Global Solutions]
  files[Person_Data.csv and Organization-Import.csv]
  match[Match_Person_Records_Tara]
  tree[Orgs_Hierarchy_Tara then Org_People_Hierarchy_Tara]
  api[API: Infa renamed to Informatica]
  family[Family SJD added to the shop]
  person --> trip --> rules --> rank --> model --> typed --> files --> match --> tree --> api --> family
```

Related idea: a **source system** is the name of the sending system, written onto a row. It is not a folder of people. The course source names are already in the classroom: Informatica Customer 360, Human Resources, and Steward_Source. The lab ranks them. It does not create them.

## Module 0. Start, then wipe the classroom data

### Lab 0-1. Get the files and open the shop

About 20 minutes.

1. On the classroom PC, create `C:\C360 Dev Data Files`.
2. Download the lab zip from the class portal and copy these files into that folder:
   - `Person_Data`
   - `Organization-Import`
   - `Person_Data_For_Match`
   - `CustomerDataforMatchTraining`
   - `Person_Data_French`
   - `French_Translation`
   - `Report_Data`
   - `Public API Copy.postman_collection`
   - `Preview Pod.postman_environment`
3. In Chrome, open the IDMC home page the instructor gives you and bookmark it.
4. Log in with the classroom admin user. The sample name looks like `S01_NA_Admin`. Use the password the instructor gives you. Do not type that password into your company org.
5. On My Services, open **Customer 360**.

You should see Home, with New, Search, File Import, Workflow Inbox, Hierarchies, My Jobs, and Reports. The dashboard can be empty. That is normal. The course warns that 30 idle minutes logs you out, so save often. A product update can move a button. The name of the button in this file is what you look for.

### Lab 0-2. Purge

About 10 minutes. **Do not do this in your company.** Purge deletes master records, source records, relationships, and history. It does not delete the form design. You cannot get the rows back.

The course purges so the classroom is empty before anyone types Robert Davis. One purge can run at a time. The limit in the course is about 1 million masters per job. While it runs, nobody else should be in the shop, no job should be running, and you do not edit a form or train a model.

What the course clicks, so you can recognize the screen:

1. Open **Business 360 Console**.
2. Copy the org id from the organization menu at the top. The purge box asks you to paste it, so you cannot purge the wrong org by mistake.
3. **Global Settings → Purge Data → Start.**
4. Choose **Purge records that belong to a specific business entity**.
5. Pick **Organization**. Records to purge: **All Records**. Next.
6. Paste the org id. Tick the line that says purged data cannot be recovered. Click **Purge**.
7. A job named like `data-purge-...` is submitted. On My Jobs, wait until status is Success. The course waits a few minutes.
8. Open Customer 360 in a new tab. Search Organization for `*`. The course expects **No records found**.
9. Repeat for **Person**. Search Person for `*`. Again, no records.

`*` means every record. After both purges, a search of either form is empty. The forms themselves are still there.

## Module 1. What the product is

Customer data is split across many systems. Names differ. Rows repeat. A clerk cannot see one customer. The product collects, cleans, matches, relates, and then publishes one trusted row. That last publish is egress.

What is hard, in the course's own framing: the same person is incomplete in one system, spelled differently in another, and stored again in a third. A sales system and a service system can both be wrong. Large volume makes the problem worse, because a decision maker still needs one row now.

What the product claims to give you: one trusted customer, a screen a business user can open, file import that a non-technical user can start, and the cloud checks the vendor lists (ISO, SOC 2, SOC 3, Cloud Security Alliance, Privacy Shield, GDPR, and HIPAA). You do not configure those checks in this course. You only need to know they are named as product claims.

The course also says the setup is meant to be days of configuration, not months of building every form. That speed comes from the two forms that already exist.

What you get on day one, after an admin sets Customer 360 up **once**:

| | Customer 360 | Multidomain MDM |
|---|---|---|
| Forms | Person and Organization are loaded for you | None. You draw every form |
| Match model | A published baseline for those forms | None |
| Pages and search | Yes | No |
| Reports | Yes | No |
| Workshop | Business 360 Console | The same console |
| Shop | Customer 360 | Multidomain MDM |

The setup is once per org. Opening the shop tomorrow does not create Person again.

```mermaid
flowchart TB
  sources[Oracle, Salesforce, files, workflows]
  workshop[Business 360 Console]
  dq[Data Quality]
  di[Data Integration]
  mm[Match and merge]
  shop[Customer 360 shop]
  sources --> workshop
  workshop --> dq
  workshop --> di
  workshop --> mm
  mm --> shop
```

Roles:

| Role | Can | Cannot |
|---|---|---|
| Customer 360 Analyst | Create and edit a record | Skip the manager when a review is required |
| Customer 360 Manager | Approve, or edit with no approval | Draw the match rule |
| Customer 360 Data Steward | Records, jobs, and approvals | Change the license |
| MDM Business User | Look | Save |
| Designer, in the console | Forms, rules, jobs | Approve a clerk's edit |
| Administrator | Users, agent, connections, licenses | Is not the form canvas |

A workflow is the queue that holds a change until the right role approves it. Until then, it is not the trusted master.

## Module 2. The data model

The data model is the whole design, not one screen: forms, fields, picklists, relationships, match, survivorship, and data-quality rules.

Before you draw, the course says to name the source systems, the fields they send, and the lists you need, such as country, gender, and salutation.

A **business entity** is one form. Person and Organization are predefined. A custom form is one you draw. The course later draws Family SJD. A car company might also need supplier or product. Those are examples of forms, not buttons you click.

Open Person or Organization from **Explore → Customer360**. The canvas lists the fields. Organization already has Name, address, phone, email, and many more. Person is the same idea.

### Two names on one field

| Name | Who reads it | Course example |
|---|---|---|
| Display name | A person | Number of Trips |
| Internal id | A job or an API | `X_number_of_trips` |

The value is separate. For the loyalty rule, the value is `1` or `2`. You can change the display name. If you change the internal id after a job uses it, the job looks for a code that is gone.

Organization's own internal id is `c360.organization`. Person's is `c360.person`. The API uses those codes, not the words on the screen.

### What you can add

| Kind | What it is | Course example |
|---|---|---|
| Smart field | A ready-made box, such as address, email, or phone | Already on Person |
| Basic field | Text, number, date, yes/no | Passport Number, Number of Trips |
| Picklist | A list from reference data | Loyalty Status uses LoyaltyAccountType |
| Field group | Many child rows under one person | Trip Details. You can nest groups up to six levels |

You cannot add or delete the inner fields of a smart field. You cannot disable a field that the default search layout still uses. You cannot put a smart field in the deepest nested group.

Search flags on a field:

| Flag | Effect |
|---|---|
| Searchable | The word can be found |
| Auto Suggest | Ideas appear as someone types |
| Facetable | The field becomes a filter on the results |
| Reportable | A chart can count it |

### Data quality

A rule cleans or checks a value. It does not decide that two people are the same person.

| Kind | What it uses | Course example |
|---|---|---|
| Basic | A simple function | Minimum value, minimum length, or concatenate |
| Advanced | A Cloud Data Quality rule | The course names DUNS and SSN checks |
| DaaS | An outside service | Address, email, or phone only. The license sits in Global Settings |

Full Name on Person is already a concatenate of first and last. That is why typing Robert and Davis fills Robert Davis.

If a check fails, you can lower the **trust score** of that field. The value can stay, but the product trusts it less. Severity can be an error, which blocks the value, or information, which warns.

### Survivorship

Match finds the pair. Merge makes one master and keeps every source row under it. Survivorship then picks the winning value when the sources disagree.

```mermaid
flowchart LR
  a[Two source rows] --> b[Match: same person?]
  b --> c[Merge: one master, both keys kept]
  c --> d[Survivorship: which value wins]
```

You rank source systems. The course rank for Trip Details is:

| Rank | Source system |
|---|---|
| 1 | Informatica Customer 360 |
| 2 | Human Resources |
| 3 | Steward_Source |

**Decay** means an old value slowly loses trust. The course sets one clock per source. The graph is only a picture of that loss. The color does not matter.

| Source system | Rank | Max trust | Min trust | Clock | Pattern | What it means |
|---|---|---|---|---|---|---|
| Informatica Customer 360 | 1 | 0.9 | 0 | 10 days | Linear | If this source is not updated for 10 days, trust falls from 0.9 to 0 |
| Human Resources | 2 | 0.8 | 0.3 | 1 year | Linear | Trust falls more slowly, and it never falls below 0.3 |
| Steward_Source | 3 | 0.7 | 0.1 | 10 months | Linear | Lowest rank, and trust can fall almost to zero |

```mermaid
flowchart LR
  day0[Day 0 trust 0.9] --> day10[Day 10 trust 0]
  day0 -. Human Resources stays near 0.8 for a year .-> year1[After 1 year trust 0.3]
```

A higher rank wins only while its trust is still higher. The course points this out on the passport rule: if Informatica Customer 360 sends an empty passport, the lower-ranked Human Resources value can win. That is why a validation rule then lowers trust. Validation runs after survivorship.

If you set the rank on the whole form, you choose:

- **Override field configuration.** Every field uses this rank.
- **Retain field configuration.** Only fields that do not already have their own rank.

A field group can **survive as a block**, meaning its child fields stay together. Clear that if you need one child to follow a different rule.

### Match model

A match model holds the rules, a population, and how many candidates to compare. For a predefined form, the course starts from a **copy** of the baseline. For a custom form, you would start from scratch.

A directed AI rule is either:

- **Exact.** The values must be the same.
- **Fuzzy.** Small spelling differences still count.

**Automated** merge joins the pair by itself when the score is high enough. **Manual** merge only proposes the pair. A person must approve it. Threshold rules run after the ranked rules.

The course warning: publish the match model **before** the first load. Rows already in the store are not matched by a model you publish later. A published model cannot be deleted and cannot go back to draft.

### Lab 2-1. Add Trip Details to Person

About 30 minutes. Shared classroom: other students have folders. Touch only yours.

1. Business 360 Console → Explore → project **Customer360_Developer**.
2. New Folder. Name `TaraStudent01_Customer360` if you are Tara, student 01. Save. The folder was created successfully.
3. Go back to **All Projects**. Open the predefined folder **Customer360**, not your new folder.
4. Open the **Person** business entity.
5. Double-click **Field Group**. Display name `TripDetails_Tara`. If that name exists, use `TripDetails_Tara01`. Leave the generated internal id. Status Enabled.
6. Open the group and add three fields:

| Display name | Type | Extra |
|---|---|---|
| Number of Trips | Integer | Searchable |
| Loyalty Status | Picklist | Reference data **LoyaltyAccountType**, then Searchable |
| Passport Number | Text | Searchable |

7. Save. The toast says the business entity was saved. The canvas says Valid.

```mermaid
flowchart TB
  person[Person]
  trip[TripDetails_Tara]
  n[Number of Trips]
  l[Loyalty Status]
  p[Passport Number]
  person --> trip
  trip --> n
  trip --> l
  trip --> p
```

### Lab 2-2. A rule, a rank, and a passport check

**Minimum trips.** On your Number of Trips field, Data Quality → Basic → plus.

| Box | Value |
|---|---|
| Name | MinNoOfTrips |
| Function | Minimum Value |
| Value | 2 |
| Error severity | Error |
| Message | To be eligible for the loyalty rewards, a user must have completed at least two trips. |
| Downgrade trust score | 100 percent, on Number of Trips |

Test with input `1`. The error appears. Save the rule, then save Person.

Prove it in the shop, then throw the row away:

1. Customer 360 → New → Record → Person → Create.
2. First name John, last name Smith. The tick fills Full Name `John Smith`.
3. Add a Trip Details row. Number of Trips `1`. The loyalty error shows.
4. Change it to `2`. The error goes away.
5. Close and **Discard**. Do not Submit. The course does not keep John Smith.

**Rank and decay.** On Person → Survivorship, tick only your Trip Details group. The three source systems already exist. Add them in this order: Informatica Customer 360, then Human Resources, then Steward_Source. Apply. Add one Decay rule and enter the three clocks in the table above. Select all three, look at the graph, click OK, Apply, then Save Person.

**Passport length.** On Passport Number, basic rule `Min_Len_Checker`, function Minimum Length, value `7`. Severity Information. Message: `Invalid! Passport Number cannot be less than 7 characters.` Downgrade trust score 90 percent. Test `BPQ123` (fails) and `BPQ1234567` (passes). Save.

Prove it with a discarded person: Sasha Josh, Number of Trips `4`, Loyalty Status Bronze, Passport `AY1234`. The information warning appears. Close and Discard.

### Lab 2-3. Your own match model

1. Person → Match.
2. Find **Baseline Match Model for person Deduplication**. Copy it. Do not copy another student's model.
3. Name `TaraStudent01_C360_Ruleset`. The copy is Draft.
4. Directed AI Match Rules → Edit. Delete all four baseline rules. They were: similar name plus identifier, similar name and address plus birth date, similar name plus email, and similar name plus phone.

Rule 1, automated, score 90 to 100:

| Role | Field | Compare |
|---|---|---|
| Fuzzy, required | Full Name | Similar |
| Exact | Email electronic address | Identical |
| Exact | Postal code | Identical |
| Exact | Birth date | Identical |
| Fuzzy, optional | Address line 1 | Similar |
| Fuzzy, optional | Address line 2 | Similar |

Merge strategy Automated. Match criterion Person_Name. Match level Typical. Do not turn on segment matching or null matching.

Rule 2, manual, score 70 to 100: Full Name fuzzy, Address line 1 optional. No exact fields. This rule runs only when rule 1 does not claim the pair.

Save. Publish. Confirm. Status becomes Published. Refresh if it still says Draft. You cannot delete it after this.

## Module 3. Put people in the shop

### How search words work

| You type | You get |
|---|---|
| John Smith | John, or Smith, or a close spelling |
| "John Smith" | That exact phrase |
| John* | Starts with John |
| Jo*n | Starts with Jo and ends with n |
| * | Every record of the chosen form |
| -John* | Does not start with John |
| Joan~ | Up to two characters different |
| Hans && Williams | Both words in the same record |

Stopwords such as the, a, an, of, and with are ignored.

Filtered search is **Search → New Filtered Search**. You pick the form, add fields, and can save the filter. You can also search by business id. The business id is the long id the product creates. You do not type it when you create the person.

### What a save means

Status is Valid, or Validation Errors. Messages can be warning, information, error, or other. If the page says Validation Errors and you see none, a hidden field you cannot see is the cause.

An edit of a master writes a **patch** for the source system that the screen uses. Deleting a value on the master does not delete it from the source row. A record with a pending task cannot be edited until that task ends.

### Create, in general

The concept pages use Anthony Lomax as the person and CITIGROUP as the organization. The lab does not keep those two. The lab uses the people below. Remember both, and do not mix them.

### Lab 3-1. Robert, Trevor, and Melissa

About 20 minutes. Open Customer 360.

**Robert Davis**

1. New → Record → Person → Create.
2. First name Robert, last name Davis. Click away. Full Name becomes Robert Davis.
3. Prefix Mr. Tick to save that section.
4. Plus on Address:

| Field | Value |
|---|---|
| Default | ticked |
| Address type | Billing |
| Usage | Business |
| Status | Active |
| Line 1 | Citrus Heights, 6123 Sunrise Blvd |
| Country | United States |
| State | California |
| City | San Francisco |
| Postal code | 95610 |

5. Tick. Plus on Email. Address `Robert.davis@crm.com`. Tick.
6. Submit. Close.

**Trevor Global Solutions**

1. New → Record → Organization → Create.
2. Name Trevor Global Solutions. Employees 2000. Country of incorporation United States. Tick.
3. Address: default ticked, Billing, Business, Active, line 1 `Theodore Lowe, 859 Sit Road, New York – 39531`, country United States. Tick.
4. Submit. Close.

**Melissa Davis, then the spouse line**

1. New Person. Melissa Davis. Prefix Mrs. Submit. Close.
2. Search. Turn off Organization. Choose Person. Search Robert. Open Robert Davis.
3. Related Records → plus. Relationship type **Spouse**. Direction Robert Davis toward the related record. Next.
4. Search Melissa. Add Melissa Davis. Tick. Submit.

Robert now has a spouse. That line is not a match and not a merge. They stay two people.

```mermaid
flowchart LR
  robert[Robert Davis]
  melissa[Melissa Davis]
  trevor[Trevor Global Solutions]
  robert -->|Spouse| melissa
  trevor -->|can employ a person| robert
```

Person already has these relationship names: Child, Parent, Sibling, Guardian, Spouse, Employee. Organization has Employs, Contact, and Subsidiary. A relationship keeps both records. A match would try to say two rows are the same record.

### Lab 3-2. Import the class files

About 20 minutes. A CSV can be up to 20 MB. It can hold records, relationships, or a hierarchy. Your role must allow import.

Mapping confidence:

| Mark | What you do |
|---|---|
| High | Keep it if the field is right |
| Medium or low | Remove it and drag the right column if you disagree |

If you map one field inside a group, map every required field in that group. Hierarchy files are mapped by hand.

**People**

1. File Import → Start → Browse → `C:\\C360 Dev Data Files\\Person_Data.csv`.
2. Next. Plus next to Target Business Entities. Choose **Person**.
3. Check the map. The course shows `sourcePKey` 493875 on Source Primary Key, and `firstName` Abby on First Name. `lastName` Ackins is also mapped. Leave Business ID empty. The product creates it.
4. Next. Save the mapping as **Person_File_Import**.
5. Import. My Jobs. Refresh. Open the job. Wait until Transform, Load, Enrichment, Index for Search, and Generate Tokens finish. About 1 to 2 minutes.
6. Search Person for `*`. The course figure shows 25 of 102. Your count can differ. You should see Robert Davis, Melissa Davis, and Abby Ackins.

**Organizations**

Repeat with `Organization-Import.csv` and target **Organization**. The first preview row is IBM, 4328 employees, company type Chartered. After the job, search Organization for IBM and for PWC. Both should be there. Log out.

The source primary key is the file's own key. Load the same key again and that source row is updated. A new key creates another source row.

## Module 4. Jobs, events, and a file you do not keep

Jobs you can define in the console:

| Job | What it does |
|---|---|
| Ingress | Rows come in |
| Egress | The master goes out |
| Generate search indexes or match keys | Rebuilds the copy that search uses |
| Match and merge | Runs the model, then merges |
| Match only | Finds pairs and does not merge |
| Generate merge tasks | Makes a review queue. Does not merge |
| Recover a failed job | Starts a failed job again |
| Publish business events | Sends the events the workflow needs |

Run match after the loads are finished. Do not run it after every small load, or the same people are matched again. Only one match-and-merge job may run for one form at a time.

A business event is the trigger. A person creates, updates, deletes, merges, or unmerges. Or the system finds pairs that need review. The event starts a workflow. The course uses **MDM One Step Approval** and the approver **Customer 360 Manager**.

Manual merge keeps the source rows and points them at the new master. If review is on, the old masters stay until a person approves.

**Match and export** compares a CSV to the masters and downloads a file. It does not store the CSV. The model must have declarative rules, not machine-learning rules only. The CSV must be under 20 MB. The preview is only the first rows, so a real match can be missing from the preview and still be in the download. Roles: Administrator or Customer 360 Data Steward.

### Lab 4-1. Match, then a manager approves

About 30 minutes. The rules from lab 2-3 must be published.

Rule 1 is strict, so the course expects **zero** automatic merges. That is a successful lesson, not a broken job. Names such as Bess, Betsy, and Bessie, or a search for `Liz*`, are the pairs a person would review.

1. Customer 360. Person. Search `*`. Sort by first name. Look at those similar names. Do not merge them by hand yet.
2. Business 360 Console → New → Jobs → Match and Merge → Create.
3. Name `Match_Person_Records_Tara`. Put it in your student folder.
4. Process `MDMMatchMerge`. Process type Match and Merge. Business entity Person. Model `TaraStudent01_C360_Ruleset`. Version Latest.
5. Save. Click **Run once**. A second click starts a second job. That second job can report zero pairs and then the review tasks never appear.
6. My Jobs until Success.
7. Open the job. Match tab. Record pairs for automatic merge: **0**.

Then the review path:

1. Business Events → Add Event → System-Generated Event.
2. Name `Manual_PersonMerge_Event_Tara`.
3. Scenario: asset Person, action **Resolve Potential Matches**. Next.
4. Workflow **MDM One Step Approval**. Final review role **Customer 360 Manager**. Next.
5. Title `Manual_Person_Merge_Tara`. Save.
6. New → Jobs → Generate Merge Tasks → Create. Name `Manual_Person_Merge_Tara`, in your folder.
7. Process stays `MDMGenerateMergeTasks`. Add asset Person from the Customer360 folder. Task limit in the figure is 25. Leave it.
8. Save. Run once. Wait for Success. The course groups up to 25 pairs. The count can change with the data.

Approve as the manager user, sample name `S01_NA_Manager`:

1. Customer 360 → Workflow Inbox. Open Tasks shows those tasks.
2. Open one. **Claim**, then **Approve**. Reject skips the merge. Release gives the task back. Send Back returns it to the start.
3. The course's sample pair is written two ways on the page, Cathe Acebo and Cathie Acebo. Use the name on your own task.
4. Open the person. Source Records should show one master, with the old source rows underneath. Log out.

### Lab 4-2. Match the small file and download

About 30 minutes. File `Person_Data_For_Match.csv`. It is not stored.

1. File Import → Match and Export Data → Start.
2. Browse to that file. Next.
3. Business entity Person. Your match model, not another student's. Next.
4. Smart mapping runs. The course shows source key `1` and full name Abby Ackins. Map anything still empty. Next.
5. Fields to export: `sourcePKey` and `fullName` from the file, and Full Name from Person.
6. Next. Preview can already say MATCHED. Export.
7. Wait. The text says 5 to 7 minutes. One figure took about 9 minutes.
8. Match tab, Overview. The sample counts are 110 total, 6 matched, 3 unmatched, 101 skipped, and 6 rows in the download. Your file can differ.
9. Download. In the sheet, column A is Match Status, column K is the file name, column L is the master name.

Matched sample rows include Abby Ackins, Abigail Ackison, Abigeal Ackland, Nabby Ackins, Ana Weder, and Anna Weder, each with score 100. Unmatched sample rows are Jonathen Smith, Jacob Green, and Carlos Rodriguez. The master side of an unmatched row is blank.

## Module 5. Teach a model what a match looks like

Read this. Do not start training. Training uses **all** the data in the store. In a company org, that is live customer data.

An adaptive model predicts match or not-a-match after people label pairs. You start from a custom model, or from a copy. A hybrid model keeps the declarative rules. An ML-only model deletes them.

Metrics:

| Word | Meaning | Course example |
|---|---|---|
| Accuracy | Share of pairs judged correctly | 95 percent |
| Precision | Of the pairs called a match, how many really are | 80 percent |
| Recall | Of the real matches, how many the model found | 50 percent |

The error-matrix picture in the course is about 60.6 percent true match, 30.3 percent true non-match, 6.1 percent false match, and 3 percent false miss.

The course gives two size notes, and both are printed. One says a training file should be at least 10,000 rows, best between 50,000 and 100,000, and under 200,000. Another says the training action itself needs at least 1,000 rows and then uses the whole store. Do not "fix" that by loading data. Just remember both lines exist.

Other rules: the role is Admin, Designer, or MDM Designer. The population on the model must be the population of the data. Train at least 20 batches for a strong model. Stop when accuracy, precision, and recall rise and then level off. One batch is 30 pairs you mark Match or Not a Match. **Need More Data** and **Not Sure** do not count toward the 30.

The clicks, if you were in the classroom:

1. Import the training CSV with Customer 360.
2. Person → Match → open the model.
3. Match Fields. Add any extra field. A field you add is marked Training. You cannot remove a field that a declarative rule or the candidate selection still uses.
4. Start Training. When preparation ends, Start Labeling.
5. Label, Finish Batch, Continue Labeling. Close pauses. Continue Labeling resumes.
6. Finish Training, then Publish.

Publishing still cannot be undone. If you change candidate selection and publish, only rows loaded **after** that publish use the new selection.

## Module 6. A tree, then a chart

### Model and instance

```mermaid
flowchart TB
  org[Organization]
  person[Person]
  org -->|Organization to Organization| org
  org -->|Organization to Person| person
  person -->|Person to Person| person
```

The **hierarchy model** is the shape, drawn in the console. One form is the top. Every other form must connect to it, directly or through another form. A relationship can have an attribute. The course example is Status on Organization-to-Person, meaning the company still works with that person.

The **hierarchy instance** is one real tree of records, built in the shop. The shape says an organization can contain a person. The instance says Tilly Jackson sits under Informatica Business Solutions.

The teaching names John Smith under Informatica, and Jane Smith as John's spouse, are the concept pages. The lab uses the names in the steps below.

You can add, remove, move, or delete records in a tree. Delete is permanent. A move can include the children. Import can also load relationship rows, the same way a file import loads people.

### Lab 6-1. Informatica buys GreenBay

About 20 minutes.

In the console:

1. New → Model → Hierarchy → Create.
2. Display name `Orgs_Hierarchy_Tara`. Location: your student folder. Search on the model can stay Disabled. OK.
3. Click the empty node. Choose **Organization**.
4. Hover it, plus, choose **Person**. Leave the default parent relationship.
5. On Organization, add a recursive relationship so an organization can contain an organization.
6. On Person, add a recursive relationship so a person can relate to a person.
7. The top node should show Organization to Person and Organization to Organization. The person node should show parent Organization to Person and child Person to Person.
8. Save. The hierarchy is saved successfully.

In the shop, log in again or press Ctrl+F5 so the new shape appears:

1. New → Hierarchy → `Orgs_Hierarchy_Tara` → Create. If the list is empty, refresh. Do not pick another student's model.
2. Name `Org_People_Hierarchy_Tara`. Create.
3. Add First Level Nodes. Search Informatica. Add **Informatica Business Solutions Pvt Ltd**.
4. Hover that company. Add a person. Search Tilly. Add **Tilly Jackson**.
5. The same way, add Karen Jones, Mary Gaskill, and Susan Grimshaw. The course says any people are fine. These are the ones in the figure.
6. On Informatica, add an organization. Search Greenbay. Add **GreenBay Technologies**.
7. Under GreenBay, add person **Micah Bell**.
8. Submit.

Read it:

```mermaid
flowchart TB
  infa[Informatica Business Solutions Pvt Ltd]
  tilly[Tilly Jackson]
  karen[Karen Jones]
  mary[Mary Gaskill]
  susan[Susan Grimshaw]
  green[GreenBay Technologies]
  micah[Micah Bell]
  infa --> tilly
  infa --> karen
  infa --> mary
  infa --> susan
  infa --> green
  green --> micah
```

1. Hierarchies. Open your tree.
2. Informatica's children are GreenBay plus the four people. GreenBay's child is Micah. GreenBay's parent is Informatica.
3. Open Informatica → Relationship Graph. Expand. Full screen.
4. The dashed line from Mary Beth Gaskill to the company is **Organization to Person**.
5. Hide on Canvas only hides a box in the picture. It does not delete the person.

The same shape can be a management chain: vice president, director, manager, team. That is still one model and many instances.

### Lab 6-2. Two charts, then delete them

About 15 minutes. The concept pages say up to six dashboards. This lab's overview says you can add as many as you want. Remember the conflict. The clicks below are the lab.

A widget is the box. A report is the table behind it. The widget shows when the report last ran and when it will run next. The first dashboard tab is the landing page. At least one widget is required before Home shows a chart.

1. Customer 360 → Home → New Dashboard.
2. Name `Customer_Details_Tara`. Layout **Grid 2 (4X2)**. Create.
3. Add Report → **Customer Distribution by State** → Add.
4. Add Report → **Number of Valid Records by Business Entity** → Add.
5. Save. View can show Chart, Report, and Data Set.
6. Home → Add Existing Dashboard → your dashboard → Add.
7. The course then deletes it: the three dots → Delete → confirm.

There is also a predefined monitoring dashboard for usage and job metrics. The numbered lab does not add that one.

## Module 7. The same work as an API

Read the calls. Do not send them to your company org. A create call writes a master.

A session starts at login and dies after 30 minutes with no use. Later calls send that id in the header `IDS-SESSION-ID`. JSON is the default. Names are case-sensitive. Logout ends the session.

Login, as the course prints it:

| Version | Method and path |
|---|---|
| V3 | POST `https://dm-us.informaticacloud.com/saas/public/core/v3/login` |
| V2 | POST `https://dm-us.informaticacloud.com/ma/api/v2/user/login` |

Body fields are username and password. Keep `sessionId` and the base URL from the response. Do not store a real password in a note.

| Family | What it does |
|---|---|
| Search | POST `.../search/public/api/v1/search` |
| Master record | Create, read by business id, read by source key, update, delete |
| Source record | Read or update one source row |
| Relationship | Create, read, update, delete a line |
| Merge | POST `.../entity-group/<businessEntity>`, up to 10 records |
| Unmerge | POST `.../entity-group/<businessEntity>/<businessId>` |
| Job | Start ingress, egress, or match, and read the job |

`<businessEntity>` is the internal id, such as `c360.person`.

Failure in the course table is HTTP 403 for every method. A create often returns 201. A read often returns 200. The same table says a PATCH can return 201. The lab text for the rename says to expect 200. Remember both lines. Do not treat a 200 on that rename as a mistake.

### Lab 7-1. Postman, in this order

About 20 minutes. Tara reads and updates data for Travel Infa. Install Postman, create your own Postman account, and import:

- `Public API Copy.postman_collection`
- `Preview Pod.postman_environment`

Set the environment to Preview Pod. Then the calls, in order:

1. **Login.** POST `{{Url}}/identity-service/api/v1/Login` with your classroom user. Expect 200 and a session id.
2. **Search all people.** POST `{{publicURL}}/search/public/api/v1/search` with `entityType` `c360.person` and `search` `*`. One figure shows 101 hits. Yours can differ. Headers that stay on: `IDS-SESSION-ID` and `Content-Type`.
3. **Search Robert.** Same call, `search` `Robert`. The figure shows 1 hit.
4. **Filter.** Same URL, filter equals on gender, value Male. The figure shows 55 hits. You can also filter birth date, country, state, or city.
5. **Create an organization.** POST `.../entity/c360.organization?sourceSystem=c360.default.system`. Name **Infa**. The sample body also has 10 employees, company type Government, incorporation date 2021-06-16, country India, a phone, and `test@infa.com`. Expect 201. Copy `businessId`. The figure's sample id looks like `MDM00000001I0I`. Yours will differ.
6. In the shop, search Organization for Infa. If search is empty, the index job has not finished. The course says to ask the instructor, not to import the file again.
7. **Rename.** PATCH the same organization URL with the business id. Body: operation replace, path `name`, value **Informatica**. Expect 200.
8. Search Infa: nothing. Search Informatica: the renamed row. Source Records can still show the old source value Infa next to the new master name. Survivorship picked the new name. It did not erase the source row.
9. Search Person for Robert again. Copy his business id.
10. **Read the master.** GET `.../entity/c360.person/<businessId>?_showContentMeta=true`. In `_contentMeta`, copy `sourcePrimaryKey` for a field such as first name. You also see the trust rule, often Decay, and a trust score.
11. **Read the source row.** GET `.../entity-xref/c360.person/c360.default.system/<sourcePrimaryKey>?_showContentMeta=true`.

The collection also has folders for relationships, merge, and jobs. The numbered lab does not run those requests. You only need to know they exist.

## Module 8. The workshop: a family form

Travel Infa adds family trip packages. David adds a custom form. The course does not give every click. The shape is the whole custom-form path, and it is the last thing the course asks you to remember.

1. Create a business entity named **Family SJD**.
2. Add Family Name, Family ID, and Members of the Family.
3. Mark the fields searchable.
4. Create a relationship from Person to Family SJD named **Belongs to**.
5. Create a view-and-edit page and a create page.
6. Create a search layout.
7. Add Family SJD to the Customer 360 application, so the shop can see it.
8. Add one sample family record.

Until step 7, the form exists only in the workshop. The shop does not list it. That is the same rule as any custom form.

```mermaid
flowchart LR
  person[Person Robert Davis]
  family[Family SJD]
  person -->|Belongs to| family
```

## The whole course on one page

| Step | Course object | What "done" looks like |
|---|---|---|
| Empty the classroom | Person and Organization data | Search `*` finds nothing. Forms remain |
| Extend Person | TripDetails_Tara | Three fields, canvas Valid |
| Check a value | MinNoOfTrips, Min_Len_Checker | 1 trip errors. A short passport warns. John and Sasha are discarded |
| Pick a winner | Three source systems, decay | Rank 1 is Informatica Customer 360 |
| Rules | TaraStudent01_C360_Ruleset | Published. Rule 1 auto, rule 2 manual |
| Type records | Robert, Melissa, Trevor | Melissa is Robert's spouse |
| Import | Person_Data.csv, Organization-Import.csv | Abby Ackins, IBM, and PWC can be searched |
| Match | Match_Person_Records_Tara | Success, and 0 automatic pairs |
| Review | 25 tasks, manager approves one | One master, source rows kept |
| Compare a file | Person_Data_For_Match.csv | Download shows MATCHED and UNMATCHED |
| Tree | Org_People_Hierarchy_Tara | Tilly under Informatica, Micah under GreenBay |
| Charts | Customer_Details_Tara | Two reports, then the course deletes the dashboard |
| API | Infa, then Informatica | 201, then the name on the master changes |
| Custom form | Family SJD | Not in the shop until it is added to the application |

## Words that get mixed up

| People say | It actually is |
|---|---|
| The form is the data model | The form is one business entity. The model is all of the forms, rules, and lines |
| Match and survivorship are the same | Match finds the pair. Survivorship picks the value |
| The source system stores the person | It stores the name of the sending system. The person row is stored on the form, stamped with that name |
| A hierarchy model is the tree of people | The model is the allowed shape. The instance is the real tree |
| A relationship is a duplicate | Spouse, Employs, and Belongs to keep two records and draw a line |
| Search reads the database at that second | Search reads an index. The index can be late |
| Publish can be undone | A published match model stays published |
| An API rename deletes the old name | The master shows the new name. The source row can still show the old one |

## Say it back

1. Why does the course purge Organization and Person before Robert Davis is typed, and why must you never do that in a company org?
2. What does Trip Details hold, and which value fails MinNoOfTrips?
3. Why is rule 1 allowed to merge by itself, while rule 2 only creates a task?
4. After the match job, why is zero automatic pairs still a success?
5. What is the difference between Robert's spouse Melissa and a match of two Robert rows?
6. What is the difference between Orgs_Hierarchy_Tara and Org_People_Hierarchy_Tara?
7. After the API renames Infa to Informatica, what can still show the word Infa?
8. Why is Family SJD invisible in the shop until the last workshop step?
