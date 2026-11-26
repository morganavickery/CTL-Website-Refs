# CTL Website — How to Add and Edit Content

This guide shows you how to add and update content on the CTL website (`/centers/ctl/`)
in dotCMS, step by step. You don't need to know any code.

> **Please don't change page layouts, designs, or anything inside a content block in dotCMS** unless you have access to this project's GitHub repository. If something looks broken, ask for help instead (see [Getting Help](#getting-help)).
>
> **Why:** every content block's code has a master copy in GitHub. A change made only in dotCMS (or only in GitHub) leaves two different versions of the same page. Tracking down which one is current and merging them back together is slow and error-prone. Any code edit has to be made in **both places!**
>
> Adding or editing **items** (events, people, resources, and so on, as described in sections 1–7) is always safe. Items aren't stored in GitHub.

## First, draft the content OUTSIDE dotCMS…

* **Instructional articles** *(that are hosted/live on the website)*

  
  1. Duplicate the [Template for CTL Articles](https://cortland.sharepoint.com/:w:/r/sites/InternalCTL/Shared%20Documents/CTL%20%F0%9F%93%9A%20Staff/Website%20Content%20%26%20Code%20Repository/Content%20Drafting/Article%20Drafts/Template%20for%20CTL%20Articles.docx?d=wb1d2b4275d624b7088b37e726a12e555&csf=1&web=1&e=ebSLaA) document (inside the [Article Drafts](https://cortland.sharepoint.com/:f:/r/sites/InternalCTL/Shared%20Documents/CTL%20%F0%9F%93%9A%20Staff/Website%20Content%20%26%20Code%20Repository/Content%20Drafting/Article%20Drafts?d=w8c72e855720e435f84f8a462c53c201c&csf=1&web=1&e=c8W3z8) folder) and rename it!
  2. Fill in everything in this document for your article!
  3. Once the draft is ready, create a "Task" in the [📌 Project Tracking](https://teams.cloud.microsoft/l/entity/com.microsoft.teamspace.tab.planner/_djb2_msteams_prefix_3158253250?context=%7B%22channelId%22%3A%2219%3AGPESZWM1BqfOJigZKTZKa-XGFVuCGeqLND9AQ0fo0FI1%40thread.tacv2%22%7D&tenantId=6c9b19b4-c847-442a-a49c-6d9d7fdae230) sheet under "Website Updates" for **each** article that needs to be added.
  4. These articles need to be reviewed before being published, so tag Morgan / Jennifer in the task so they know its ready to review. All edits / revisions should happen in the Teams document


* **Tech / tool-support articles** *(that link to Knowledge Base articles)*

  
  1. Draft the article directly in Knowledge Base.
  2. Once its live/published, add a row to [Tech Articles.xlsx](https://cortland.sharepoint.com/:x:/r/sites/InternalCTL/Shared%20Documents/CTL%20%F0%9F%93%9A%20Staff/Website%20Content%20%26%20Code%20Repository/Content%20Drafting/Tech%20Articles.xlsx?d=wb246903cb13141c6a6bd69c0cfa57c81&csf=1&web=1&e=pddyBB) and fill in all the columns for our records.
* **Want screenshots of where things are in dotCMS?** See [Lisa's illustrated walkthrough](https://cortland.sharepoint.com/:w:/r/sites/InternalCTL/Shared%20Documents/CTL%20%F0%9F%93%9A%20Staff/Website%20Content%20%26%20Code%20Repository/%5Blisa%27s%20version%5D%20How%20to%20Edit%20Website%20Content%20Yourself!.docx?d=w77fe236abac7414bb352d4c635cb8478&csf=1&web=1&e=Ms4b7f).

## The 4 Golden Rules


1. **Publish, don't just Save.** Saving keeps a draft. Only **Publish** makes it live.
2. **Check the live site, not the preview.** After publishing, open the real page in a
   private/incognito window. The dotCMS preview doesn't always match what visitors see.
3. **Edit the item, not the page.** Events, people, resources, and so on are separate
   items. Add the item and the website places it on the right pages automatically.
4. **Search before you add.** Check whether the item already exists so you don't create a
   duplicate.


## "I want to…" — Quick Index

| I want to… | Go to |
|----|----|
| Add an article, guide, or teaching tip | [1. Instructional Resource](#1-add-an-instructional-resource) |
| Add a link to a tech how-to article (Brightspace, YuJa…) | [2. Tech Support Article](#2-add-a-tech-support-article) |
| Add a workshop, event, or conference | [3. Event or Opportunity](#3-add-an-event-or-opportunity) |
| Add an award, grant, fellowship, or program call | [3. Event or Opportunity](#3-add-an-event-or-opportunity) |
| Close sign-ups early because something is full | [3. Event or Opportunity](#3-add-an-event-or-opportunity), step 4 |
| Add or update a staff or FDC bio | [4. Person](#4-add-a-person) |
| Add a past award or grant winner | [5. Award or Grant Winner](#5-add-an-award-or-grant-winner) |
| Add a downloadable file (slides, handout, agenda) | [6. Attachment](#6-add-an-attachment-downloadable-file) |
| Add or change a service on Request Support | [7. Service Card](#7-add-or-edit-a-service-card) |
| Change intro text, hours, report links, or other fixed page text | [8. Fixed Page Text](#8-edit-fixed-page-text) |


## How to Create or Edit Any Item

Every item works the same way:



1. Log in to dotCMS.
2. Go to **Content → Search**.
3. Pick the content type from the type dropdown (each section below tells you which one).
4. **To edit:** click an existing item. **To add:** click **Add** (the **+** button).
5. Fill in the form and click **Publish**.


**Good to know:**

* **Site:** if the form asks for a site or folder, choose `www2.cortland.edu/centers/ctl/`.
* **Required fields** are marked on the form. Anything else can be left blank, and the
  website hides empty fields.
* **Each field has a code name**, shown in `grey code text` in this guide. It helps you
  find the right field if the label on the form is worded differently.
* **"Slugs"** are the part of the web address for an item, like `udl-basics`. Use
  lowercase letters, numbers, and hyphens only. No spaces or punctuation, and no two items
  can share the same slug.

## Where Things Show Up

| Page | What feeds it |
|----|----|
| **Welcome to the CTL** (home) | Upcoming events/opportunities and featured resources (automatic), plus fixed welcome text |
| **Request Support** | Service cards (section 7) and CTL staff cards (section 4) |
| Request Support → **Request a GIFT** | Fixed page text only |
| **Events** | Event items (section 3), automatically split into Happening Now, Upcoming, and Past |
| **Opportunities** | A master list of every opportunity, marked Open or Closed |
| Opportunities → **Awards** / **Grants & Funding** / **Programs & Communities** | Opportunity items (section 3), sorted by category |
| Opportunities → **Past Recipients** | People linked to awards they've won (section 5) |
| **Resources → For Instructional Design** | Instructional resources (section 1) |
| **Resources → For Technologies** | Tech support articles (section 2) |
| **Resources → For Accessibility** | Fixed text about Title II and the three Rs of remediation, plus a row of accessibility-related resources and tech articles (automatic) |
| **About the CTL** | Fixed mission and vision text |
| About → **Meet the CTL Staff** | People with the **CTL** affiliation (section 4) |
| About → **Faculty Development Committee** | People with the **FDC** affiliation (section 4) |
| About → **Impact & Reports** | Fixed text, stat numbers, and report links (section 8) |
| **Instructional Design Internships** | Fixed page text (section 8) |
| Sidebar **"Visit the CTL"** box (every page) | Fixed location, hours, and contact text (section 8) |


## 1. Add an Instructional Resource

**Content type:** `CtlInstructionalResource`
**Shows on:** Resources → For Instructional Design, and its own page at
`/centers/ctl/resources/instruction/{your-slug}`. Featured resources also show on the home
page. Resources tagged with an accessibility topic also show on For Accessibility.




1. **Basics**
   * **Resource Title** (`resourceTitle`): the full title.
   * **URL Title** (`urlTitle`): the slug, e.g. `backward-course-design`.
   * **Short Description** (`shortDescription`): 1–2 sentences for the listing card.
   * **Thumbnail** (`thumbnail`): optional card image.
2. **Content**
   * **Body** (`body`): the main article. Use the editor's heading styles (Heading 2,
     Heading 3…) for sections. The page builds an "On This Page" menu from them.
   * **Highlights** (`highlights`): optional. Up to 4 short "need to know" points, **one
     per line**.
   * **Video:** paste a YuJa or YouTube link into **Embed URL** (`embedUrl`). Please use
     a link rather than uploading a video file.
   * **Citations** (`citations`): optional reference list. Links labeled `[Open Access]`
     or `[Cortland Access]` turn into buttons automatically.
   * **Downloadable Attachments** (`downloadableAttachments`): link files from
     [section 6](#6-add-an-attachment-downloadable-file).
3. **Filters** (these power the search and filters on the listing page)
   * **Modality** (`modality`): In Person, Async, and/or Sync.
   * **Format Type** (`formatType`): e.g. Guide, Teaching Tip, Deep Dive.
   * **Topics** (`topics`): pick every topic that applies. Topics marked Accessibility or
     Title II Remediation also put the resource on the For Accessibility page.
   * **Frameworks** (`frameworks`): optional badges (e.g. UDL, Bloom's Taxonomy).
4. **Credit and review**
   * **Author** (`author`) and **Last Updated** (`lastUpdated`).
   * **Reviewed By** (`reviewedBy`): the name of whoever checked the resource.
     **The resource stays hidden from listings until this is filled in.** Leave it blank
     while drafting.
5. **Optional extras**
   * **Featured** (`featured`): choose **Yes** to pin the resource to the top of the
     listing and add it to the home page.
   * **Related** fields (`relatedInstructionalResources`, `relatedEvents`,
     `relatedTechSupport`): pick a few related items. They show in a row at the bottom
     of the page.
6. **Publish**, then check both the listing and the resource's own page.


## 2. Add a Tech Support Article

**Content type:** `CtlTechSupport` (listed in dotCMS as "CTL Tech Resource")
**Shows on:** Resources → For Technologies. Accessibility-related articles also show on
For Accessibility. Each card links straight to the university knowledge base article.
There's no separate page for it on the CTL site.




1. **Article Title** (`articleTitle`): use the knowledge base article's own title.
2. **Short Description** (`shortDescription`): 1–2 sentences for the card.
3. **Knowledge Base URL** (`knowledgeBaseUrl`): the full link to the article.
4. **Tools Covered** (`toolsCovered`): every platform it covers (Brightspace, YuJa,
   Microsoft 365…).
5. **Tasks / Functions** (`tasksFunctions`): what it helps with (Grading & Assessment,
   Video…). Choosing **Accessibility & Remediation** also puts it on the For
   Accessibility page.
6. **Publish.**

> Need a tool or task that isn't in the list? Ask the site owner to add it.


## 3. Add an Event or Opportunity

**Content type:** `CtlActivity`
One content type covers both **events** (workshops, conferences, sessions) and
**opportunities** (awards, grants, programs, calls for participation). One item can be
both.

**Where it shows up:**

| If you check… | It shows on… |
|----|----|
| **Is Event** | Events: Happening Now, Upcoming, or Past, based on its dates |
| **Is Opportunity** + category **Award** | Opportunities → Awards |
| **Is Opportunity** + category **Grant**, **Fellowship**, **Teaching Grant**, or **Research Grant** | Opportunities → Grants & Funding |
| **Is Opportunity** + any other category (Book Club, Workshop…) | Opportunities → Programs & Communities |

Every item also gets its own page at `/centers/ctl/activities/{your-slug}`. Upcoming items
show in the home page's "Upcoming Events & Opportunities" row, and every opportunity shows
in the master list on the Opportunities page.




1. **Basics**
   * **Title** (`title`): the full name.
   * **URL Map Pattern** (`urlMapPattern`): the slug, e.g. `workshop-udl-spring-2027`.
   * **Categories** (`categories`): **required**. Pick all that apply. This decides which
     Opportunities page the item lands on (see the table above).
   * **Short Description** (`shortDescription`): the card blurb.
   * **Long Description** (`longDescription`): the full write-up.
   * **Thumbnail** (`thumbnail`): optional card image.
   * **Primary Contact** (`primaryContact`): type it as `Name, email@cortland.edu`. The
     email becomes a link.
   * **Attachments** (`attachments`): link files from
     [section 6](#6-add-an-attachment-downloadable-file).
2. **Pick the type:** check **Is Event** (`isEvent`), **Is Opportunity**
   (`isOpportunity`), or both.
3. **For events:**
   * **Location** (`eventLocation`), e.g. "Moffett 208."
   * **Start Date** (`eventStartDate`). For multi-day events, also fill in **End Date**
     (`eventEndDate`). Leave the end date blank for a one-day event.
   * **Start / End Time** (`eventStartTime`, `eventEndTime`).
   * You never need to move events between Upcoming and Past. The dates handle it.
4. **Sign-ups:**
   * **Signup Type** (`signupType`, required): Open (just show up), Registration
     Required, or Application Required.
   * **Register / Apply Link** (`registerApplyLink`): where people sign up.
   * **Signup Deadline** (`signupDeadline`): leave blank for "ongoing." After the deadline
     passes, the item moves to **Missed Connections** on its Opportunities page.
   * **Signup Capacity Reached** (`signupCapacityReached`): check this to **close sign-ups
     early**. The item moves to Missed Connections right away.
5. **If participants are paid or rewarded:**
   * **Amount Paid** (`oppAmountPaid`): a number like `500` gets a `$` added
     automatically. Text like `Free Book Copy` shows as typed.
   * **Labor Expectation** (`oppLaborExpectation`): about 10 words on what participants do
     to earn it.
6. **Calls for proposals** (optional): check **Accepts Submissions**
   (`acceptsSubmissions`), then fill in **Submission Link** (`submissionLink`),
   **Submission Deadline** (`submissionDeadline`), and optionally a button label
   (`submissionLabel`, defaults to "Submit to Present").
7. **Publish**, then check the listing page and the item's own page.

### Conferences with a session schedule




1. On the activity, check both **Is Event** and **Is Conference** (`isConference`).
2. In **Session Time Block Definitions** (`sessiontimeblockdefinitions`), add one row per
   time slot: **Key** = block number (`1`, `2`, `3`…), **Value** = the label shown on the
   page (e.g. `9:00–9:50am`).
3. Create each session as a separate `CtlActivitySession` item:
   * **Time Block** (`sessionTimeBlock`): the matching block number from step 2.
   * **Row Sort Order** (`sessionrowsortorder`): the order within that block (`1`, `2`…).
   * **Room** (`sessionRoom`), **Title** (`sessionTitle`), **Speakers**
     (`sessionSpeakers`, separated by commas), **Abstract** (`sessionAbstract`).
   * Optional **Tags** (`sessionTags`, separated by commas) and **Attachments**
     (`sessionAttachments`).
4. Back on the conference, link every session in **Activity Sessions**
   (`activitySessions`) and publish again.


## 4. Add a Person

**Content type:** `CtlPersonnel`
The **Affiliations** checkboxes decide where a person shows up:

| Affiliation | Shows on |
|----|----|
| **CTL** | About → Meet the CTL Staff, and the staff cards on Request Support |
| **FDC** | About → Faculty Development Committee |
| **Recipient** | A past award/grant winner with no other CTL role (see [section 5](#5-add-an-award-or-grant-winner)) |
| **Affiliate** | Faculty Associates (saved, but not shown on the site yet) |

A person can have more than one. For example, an FDC member who won an award has both
**FDC** and **Recipient**. The tabs on the form (CTL Staff, FDC, Associate, Recipients)
just group the fields. They're all the same item.




1. **For everyone** (main part of the form)
   * **Name** (`name`).
   * **Pronouns** (`pronouns`): pick one, or "don't show pronouns."
   * **Headshot Photo** (`headshotPhoto`): optional. Without one, the page shows the
     person's initials.
   * **Job Title** (`jobTitle`), **Department** (`department`), **Degrees** (`degrees`,
     e.g. "PhD").
   * **Affiliations** (`affiliations`): see the table above.
   * **Email** (`emailCortlandEdu`): their Cortland email. Leave blank to hide it.
   * **Website** (`websitePromo`) + **Button Label** (`buttonLabel`): optional. Only enter
     a real web address. The button label defaults to "Visit My Website."
2. **CTL Staff tab** (CTL staff only)
   * **Rank** (`rank`): a whole number for their position on the page (1 = first).
   * **Book With Me Link** (`bookWithMeFullLink`): their booking page, used for the
     "Meet with Me" button.
   * **Areas of Expertise** (`areasOfExpertise`) and **How I Can Help** (`howICanHelp`):
     **one bullet per line**.
3. **FDC tab** (FDC members only)
   * **Service Year Start / End** (`serviceYearStart`, `serviceYearEnd`), e.g. `2024` and
     `2026`. **Leave the end year blank for current members.** Current members are listed
     first.
   * Put "Chair" in the job title to list the chair first.
   * Emails are not shown on FDC cards.
4. **Associate tab** (Affiliates only): **Associate Title** (`associateTitle`), **Role
   Description** (`roleDescription`), **Term Years** (`termYearStart`, `termYearEnd`).
5. **Publish.**


## 5. Add an Award or Grant Winner

Winners show on **Opportunities → Past Recipients**, grouped by year. A winner is a
**person** linked to the **award** they received, so you need both items.

### Step 1: Find or create the award cycle

Each award or grant cycle is its own `CtlActivity` item (e.g. one for the Fall 2025
Excellence in Teaching Award, another for Fall 2026). Search `CtlActivity` first. If the
cycle is missing, create it ([section 3](#3-add-an-event-or-opportunity)) and make sure:

* **The title ends with the year in parentheses**, either `(2026)` or `(Fall 2026)`. The
  page reads the year from this ending. Without it, the winner is filed under "Year not
  listed."
* **Categories** include **Award**, **Grant**, **Fellowship**, **Teaching Grant**, or
  **Research Grant**.
* If the cycle is already over, check **Is Opportunity** and **Signup Capacity Reached**
  so it shows as closed.

### Step 2: Link the winner




1. Search `CtlPersonnel` for the winner.
   * **Found them?** Open their item.
   * **New person?** Create one ([section 4](#4-add-a-person)) with at least a **Name**.
     If they have no other CTL role, check **Recipient** under **Affiliations**.
2. Open the **Recipients** tab.
3. In **Honor Received** (`honorRecieved`), add the award cycle from Step 1. For someone
   with several awards, add each one. They'll show once per award.
4. **Publish.**


## 6. Add an Attachment (Downloadable File)

**Content type:** `CtlAttachment`
Attachments are the download buttons on events, conference sessions, and instructional
resources. You create the attachment first, then link it from the item it belongs to.




1. **Check the file for accessibility before uploading** (e.g. with the Adobe Acrobat or
   Microsoft Office accessibility checker) and fix any problems.
2. Create a new `CtlAttachment` item:
   * **Label** (`ctlAttachmentlabel`): the text on the download button, e.g. "Workshop
     Slides (PDF)."
   * **File** (`ctlAttachmentfile`): upload the file.
   * **Type** (`ctlAttachmenttype`): Slide Deck, Agenda, Schedule, Handout, or Reading.
   * Fill in any accessibility-check fields on the form.
3. **Publish.**
4. **Link it** from the item where it should appear, then publish that item:

| Attach to… | Open this item | Use this field |
|----|----|----|
| An event or opportunity | `CtlActivity` | **Attachments** (`attachments`) |
| A conference session | `CtlActivitySession` | **Session Attachments** (`sessionAttachments`) |
| An instructional resource | `CtlInstructionalResource` | **Downloadable Attachments** (`downloadableAttachments`) |


## 7. Add or Edit a Service Card

**Content type:** `CtlService`
**Shows on:** Request Support → Our Services. "Design Lab Drop-In Hours" and "One-on-One
Consultations" are always listed first. The rest are listed A–Z.




1. **Service Name** (`serviceName`) and **Short Description**
   (`serviceShortDescription`): the card title and blurb.
2. **Thumbnail Image** (`thumbnailImage`): optional card image.
3. **Long Description** (`longDescription`): optional. Adds a "Learn More" button that
   expands the card. Leave it blank if the service has its own page (like Request a GIFT).
4. **Is Currently Available** (`isCurrentlyAvailable`): **must be checked** for the
   button and the "Next Steps" section to show at all.
5. **Access Link** (`serviceAccessLink`) + **Button Label** (`serviceButtonLabel`): where
   the button goes. The label defaults to "Access this Service."
6. **Next Steps** (`nextSteps`): optional note, such as drop-in hours. Email addresses
   become links automatically.
7. **Publish.**


## 8. Edit Fixed Page Text

Some text is typed directly into the page rather than coming from items. This includes
intro paragraphs, mission copy, hours, and report links. Each one lives in a **content
block**, and every content block also has a master copy in GitHub. Even a one-word
change has to be made in both places, or the two versions drift apart.

**No GitHub access?** Don't edit these in dotCMS. Send the new wording (and which page and
section it's for) to the project owner, who will update both copies.

**Have GitHub access?**



1. Pull the latest version of the repository first.
2. Make the change in the matching file in [content blocks/](content%20blocks/).
3. Copy the same change into the content block in dotCMS: open the page in **Page** view,
   click the section's edit (pencil) button, and **Publish**.
4. Commit and push the change right away.

Either way, change only the words and leave everything inside `< >` brackets alone.

| What | Where |
|----|----|
| Welcome text and section tiles | Welcome to the CTL |
| Intro text | Events, Opportunities, Resources, Impact & Reports |
| Mission and Strategic Vision | About the CTL |
| Location, hours, and contact email | The sidebar **"Visit the CTL"** box (edit on any CTL page; it updates everywhere) |
| GIFT description and steps | Request Support → Request a GIFT |
| Title II overview and the three Rs | Resources → For Accessibility (the same text also appears in the Cortland REACH article, so update both) |
| Internship pitch and postings | Instructional Design Internships |
| Stat numbers (updated yearly) | Impact & Reports → Our Outcomes |
| Annual report links | Impact & Reports → reports grid (upload the PDF to the `/centers/ctl/about/` folder, then copy an existing report card and update its title, date, and link) |

> **Careful with the "Visit the CTL" sidebar box.** It also carries a hidden link that
> styles the whole CTL site. Edit only the visible text, and never delete or replace the
> box.


## Not on the Site Yet

* **Faculty Associates:** you can fill in the Associate tab on a person, but no page shows
  it yet.


## Troubleshooting

| Problem | Likely cause |
|----|----|
| My change isn't on the site | You saved but didn't **Publish**, or you're looking at the editor preview. Check the live page in a private window. |
| A resource doesn't show on the listing | **Reviewed By** is blank. |
| An opportunity is under Missed Connections too early | **Signup Deadline** has passed, or **Signup Capacity Reached** is checked. |
| An opportunity is on the wrong page | Check its **Categories** against the table in [section 3](#3-add-an-event-or-opportunity). |
| A winner is under "Year not listed" | The award's title doesn't end in `(YYYY)` or `(Semester YYYY)`. |
| A winner doesn't show at all | The award has no Award/Grant/Fellowship/Teaching Grant/Research Grant category, or it wasn't added under **Honor Received**. |
| A person is missing from a staff page | Check **Affiliations** (CTL or FDC). |
| A service has no button | **Is Currently Available** isn't checked, or **Access Link** is blank. |
| An item's page says "not found" | The slug has spaces, capitals, or punctuation, or another item already uses it. |


## Getting Help

For anything beyond entering or editing content, contact Morgan first! That includes page layout, new pages, new fields or content types, styling, or anything that looks like a bug rather than missing content. Even changing little things (urls, page names, folder names, etc) might have a domino effect and break something unexpected!)


## For Developers

* [CLAUDE.md](CLAUDE.md): project context, site structure, content-block map, and dotCMS
  quirks.
* [dotCMS Variable Map.md](dotCMS%20Variable%20Map.md): every content type, field, and
  category tree.
* [dev-checklist.md](dev-checklist.md): outstanding work.
* [content blocks/](content%20blocks/): source for every content block on the site.
* [articles/](articles/): drafted instructional-resource bodies, pasted into the
  `body` field.
* [imports (templates)/](imports%20(templates)/): blank CSV templates for bulk-adding
  items with the dotCMS content importer.


