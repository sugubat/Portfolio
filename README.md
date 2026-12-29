# Raul Lemian: operations portfolio

Operations professional based in Cluj-Napoca, Romania. I fix the processes around the work: I find where they break, build something simple with the tools a company already has, and document it so other people can run it without me.

This page covers one role: **Operations and Business Development Coordinator, August to December 2026**, at an international recruitment company.

**How to read it.** Everything is described at the level of method. Company, partner and staff names, prices, volumes and internal details are left out on purpose. Where something was a pilot, a draft or unfinished, it says so.

## Main project

### Moving a candidate pipeline out of spreadsheets
**Status: ran alongside the old workbook until I left. Time saved was never measured**

Moved a recruitment pipeline from one large workbook into SharePoint, while the team kept working as usual.

- Kept data moving one way only, from the workbook into SharePoint, so the two could not overwrite each other.
- Put the most sensitive data in a separate restricted list, because hiding a column in SharePoint does not protect it.
- Used import scripts that run as a test by default, back up first, and log exceptions instead of guessing.
- Timed the old process partway through, which changed what I worked on next. Next time I would measure first.
- Kept a written log of decisions, including the options I rejected and why.

Scripts written with AI assistance.

`SharePoint Online` `PnP PowerShell` `Python` `Excel`

## Automation and systems

### Attendance and daily reporting
**Status: live when I left**

Replaced chat check-ins and a spreadsheet with one record per person per day.

- Kept two questions apart: when and where someone worked, and what they worked on. Each one has its own tool.
- Joined the two in a single list through automated flows.
- Fixed a time zone fault that filed late-night reports under the wrong day.

`Microsoft Teams Shifts` `Microsoft Forms` `Power Automate` `SharePoint`

### Lead pipeline tracker
**Status: in use when I left**

Rebuilt a lead spreadsheet that people avoided into a single sheet with one row per lead.

- Agreed the status list with the person who fills it in, by offering real options to choose from.
- Added automatic follow-up flags and a built-in guide.
- During the migration, flagged every old row that could not be mapped with confidence, instead of guessing.

`Excel` `data validation` `conditional formatting`

### Document data extraction
**Status: pilot, never went live**

Tested whether document AI could replace retyping data from scanned documents.

- Decided document type by document type what was worth automating, and what was not.
- Costed low, medium and high scenarios from public list prices.
- Set up the environment and built a first version of the classifier.

`Azure AI Document Intelligence` `Power Automate`

## IT and security

### External file sharing
**Status: in place when I left**

Moved external sharing from personal drives to a managed site with expiring links and an audit trail. The steps stayed the same for the people doing the sharing.

`SharePoint Online` `Microsoft Purview`

### Device management
**Status: laptops running, phones in progress when I left**

Set up management for a small mixed fleet of laptops and phones, using a self-hosted open source tool and the free tools built into the phones. Priced the paid options first and wrote down the reasons for the decision.

`FleetDM` `Docker` `Let's Encrypt` `cloud VM`

### Company accounts and multi-factor authentication
**Status: account migration done for the first offices, MFA planned but not rolled out**

Moved staff onto company accounts, ordered the MFA rollout by risk, and built the case for it on published research.

`Microsoft 365` `Entra ID`

## Business operations

### Setting up a company abroad
**Status: company registered, later steps still open when I left**

Coordinated formation, accounting and immigration filing in parallel, from comparing providers to registration. Turned the legal requirements into a working checklist and the open points into actions with owners.

### Choosing a supplier in another country
**Status: recommendation made, contract not signed**

Sent every firm the same company profile, then recalculated offers with different pricing models onto one basis so they could be compared fairly.

### Partner agreements
**Status: standard agreement in use when I left**

Replaced one-off terms with a standard agreement, and reviewed requested changes clause by clause.

### Work visa document checklist
**Status: built and agreed**

Merged several checklists for the same visa into one, kept the real differences as listed exceptions, and moved the checks that disqualify a candidate to the first conversation.

### Social media posting procedure
**Status: draft, not finalised**

Wrote a phone-based posting guide and a tracker that separates "content is ready" from "content is live", so it is clear where something is stuck.

## Tools

Microsoft 365, SharePoint, Power Automate, Microsoft Forms, Teams, Entra ID, Excel, PnP PowerShell, Python, Azure AI Document Intelligence, FleetDM, Docker.

---

*This page describes my own work and experience, in my own words. It is not published, reviewed or endorsed by any employer or partner. It contains no company documents, data or code. Product names belong to their owners.*
