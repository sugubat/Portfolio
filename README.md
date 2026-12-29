# Raul Lemian

**Operations, process automation and Microsoft 365** | Cluj-Napoca, Romania

**Contact:** [lemian.raul@gmail.com](mailto:lemian.raul@gmail.com)

I find where daily work breaks, fix it with the tools a company already has, and write it down so others can run it without me.

This page is a case study of one role: **Operations and Business Development Coordinator** at an international recruitment company, August to December 2026.

**Prefer slides?** [See the case study in 21 slides](https://claude.ai/artifact/RSfFe4bG3FvSfSpee5tWcU)

## In 30 seconds

- **The problem.** Candidate data lived in spreadsheets and daily work ran over chat. It was hard to know what was up to date and who had done what.
- **What I did.** Moved the data into one shared system, set up daily reporting for remote offices, made file sharing safer, and coordinated the opening of a company abroad.
- **What I had.** Microsoft 365 tools the company already paid for. No extra software budget, no developer, and only part of the admin rights.
- **The time.** Four months. The largest project took eight weeks, at 10 to 20 hours a week, next to my daily job.

## The numbers

| Number | What it means |
|---|---|
| **4 weeks** | From my first day to daily reporting live in the first two offices |
| **1,502 placements and 2,170 documents** | Held in one shared system when I closed the project |
| **About 210 hours a year** | What the old manual process cost, estimated from tasks I timed |
| **95 instead of 133** | A planning total I found to be wrong, because a formula missed the last rows |
| **From about 10% to about 45%** | Scheduled shifts with a clock-in, four days apart (small sample) |

**Hiring for a specific role? Start here.**

| Role | What to read |
|---|---|
| Operations manager | [Project 1](#1-moving-a-candidate-pipeline-out-of-spreadsheets) and [Project 4](#4-opening-a-company-abroad) |
| Technical account manager | [Project 2](#2-daily-reporting-for-remote-offices): how I traced a fault that looked technical and was not |
| Executive assistant | [Project 4](#4-opening-a-company-abroad): several providers and open questions handled in parallel |
| Microsoft 365 and automation | [Project 1](#1-moving-a-candidate-pipeline-out-of-spreadsheets), [Project 2](#2-daily-reporting-for-remote-offices) and [Project 3](#3-safer-file-sharing) |

## How I think

**Find where it really breaks → list the limits → pick the smallest fix that works → test it safely → write down what worked and what did not.**

- **Measure before building.** I timed real tasks and counted how often they happened. Filing documents took about as long as all the spreadsheet work together. The whole chain cost roughly 210 hours a year. I had been improving the cheaper half, so I changed my plan.
- **Make silence visible.** A missing report looks the same as a quiet day. So my system adds a line that says "no report".
- **Do not guess.** When two records might be the same, I keep both and flag them. Someone can fix a visible duplicate. A wrong merge stays hidden.

## Main projects

### 1. Moving a candidate pipeline out of spreadsheets

*Ran next to the old workbook until I left.*

**Problem.** All candidate data sat in one large workbook. Statuses were typed by hand, some meaning existed only as cell colour, and searches failed because of hidden spaces in names. 639 of 1,233 rows carried meaning in cell colour alone, and one planning total showed 95 when the real number was 133.

**My thinking.** The team could not stop working, so the new system had to run next to the old one. If both could change the same data, they would overwrite each other. So I let data move in one direction only.

```mermaid
flowchart LR
    A["Old workbook<br/>still in use"] --> B["Dated<br/>copy"]
    B --> C["Clean<br/>and check"]
    C --> D["A person<br/>reviews"]
    D --> E["Backup"]
    E --> F["New system<br/>in SharePoint"]
    F -. "never writes back" .-> A
```

**What I did**
- Set the rules for cleaning the data, and logged every unclear row instead of guessing.
- Kept the most sensitive data in a separate restricted list, because hiding a column in SharePoint does not protect it.
- Wrote down more than 50 decisions, each with the reason and the option I rejected.

**Resources and time.** SharePoint, Excel, and scripts written with AI. Eight weeks, 10 to 20 hours a week.

**Result.** One shared place to find a candidate, their status and their documents. At closing it held 1,502 placements and 2,170 documents.

**What I would do differently.** Measure first, not three weeks in. I also never measured the time the new system saved, so I do not claim any.

### 2. Daily reporting for remote offices

*In daily use when I left.*

**Problem.** Offices in different countries reported over chat. There was no reliable record of who had started work or what had been done.

**My thinking.** These are two questions, not one. "Were you at work?" needs a clock. "What did you do?" needs a short form. Each question got its own tool, and one list joined the answers.

**What I did**
- Set up clock-in, a short end-of-day form, and automated flows that write one row per person per day.
- Built it for one office first, then reused the same pattern for the others.

**A fault worth telling.** One office's reports stopped arriving. I checked the form, the flow and the list for weeks, and all of them worked. The person was using an old link. The real gap was that the system could not say "nothing arrived", so I added that.

**Resources and time.** Teams Shifts, Microsoft Forms, Power Automate and SharePoint, at no extra cost. Live in the first two offices four weeks after I joined.

**Result.** One record per person per day, instead of a search through chat. Clock-ins rose from about 10% to about 45% of scheduled shifts between two checks four days apart. It was a small sample.

### 3. Safer file sharing

*In place when I left.*

**Problem.** Staff shared files from personal drives. Links never expired, and nobody could see who had shared what.

**My thinking.** People work around a rule that slows them down. So I kept the same clicks and changed what happens behind them.

**What I did.** Moved sharing to a managed site, made links view-only by default with an expiry date, and wrote down how to check who shared a file.

**Resources and time.** SharePoint Online and Microsoft Purview. September 2026.

**Result.** Safer sharing, with no new steps for the team.

### 4. Opening a company abroad

*Company registered. Some later steps were still open when I left.*

**Problem.** The business needed a company in another country. Registration, accounting and immigration paperwork all had to move at the same time.

**My thinking.** Some steps were blocked by others. I separated what had to wait from what could start now, so one delay did not stop everything.

**What I did**
- Compared providers for each service separately, instead of giving everything to one firm.
- Turned the legal requirements into a working checklist.
- Turned meetings with advisers into actions, each with an owner.

**Resources and time.** Outside legal and accounting firms, from August to November 2026, next to my other projects.

**Result.** The company was registered in November 2026.

## Skills, with proof

| Skill | Where you can see it |
|---|---|
| Process analysis | Timed real tasks, and changed the plan because of the result (Project 1) |
| Data cleaning and migration | One-way import with checks, backups and a log of unclear rows (Project 1) |
| Automation without code | Forms and flows that write one row per person per day (Project 2) |
| Troubleshooting | Followed a fault from the system to its real cause (Project 2) |
| Getting people to use new tools | Introduced new tools in two offices first, then in the others (Project 2) |
| Microsoft 365 administration and access control | Restricted lists, expiring links, sharing history (Projects 1 and 3) |
| Coordination and vendor management | Several providers and workstreams in parallel (Project 4) |
| Clear documentation | Decisions, guides and checklists others can follow (all projects) |

**How I use AI.** I am not a developer. I set the rules, made the design decisions and checked the results. AI wrote the scripts. They run as a test by default, make a backup first, and log anything unclear.

## Smaller projects

| Project | What I did | Where it ended |
|---|---|---|
| Lead tracker | Rebuilt a spreadsheet people avoided into one simple sheet | In use |
| Device management | Set up laptop and phone management with free and open source tools | Laptops done, phones in progress |
| Company accounts | Moved staff to company accounts and planned multi-factor authentication | Accounts done in the first offices, authentication not rolled out |
| Supplier choice abroad | Put offers with different pricing on the same basis to compare them | Recommendation made, not signed |
| Partner agreements | Replaced one-off terms with a standard agreement | In use |
| Work visa checklist | Merged several checklists into one and listed the real exceptions | Built and agreed |
| Reading data from scans | Tested Azure AI on scanned documents and priced it | Pilot only |
| Social media procedure | Wrote a posting guide and tracker | Draft only |

---

*Disclaimer: this is a case study I made about my own work, for my portfolio. It is not an official document of any company I worked for.*
