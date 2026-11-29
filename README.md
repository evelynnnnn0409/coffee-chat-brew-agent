<p align="center"><img src=".claude-plugin/icon.png" width="160" alt="Coffee Chat Brew Agent icon"></p>

# ☕ Coffee Chat Brew Agent

**Turn a LinkedIn link into a sent, personalized coffee chat invite, logged in your tracker. You approve every message.**

Paste a LinkedIn profile link, and Claude will:

1. Read the profile (title, team, career path, shared schools, recent posts)
2. Check your tracker so you don't message the same person twice
3. Draft a personalized connection note of **300 characters or fewer**, counted in code rather than by eye
4. **Wait for your OK**, then send the invite in the browser
5. Log the outreach in your own Google Sheet, with an auto-generated ID and follow-up date

Built for MBA students and job seekers who do a lot of coffee chat outreach.

> ⚠️ **Use responsibly.** The skill sends **one invite at a time, and only after you approve each note**. Don't change it to send in bulk. LinkedIn restricts automated activity, and mass outreach can get your account limited. You're responsible for how you use it.

---

## Requirements

- Claude with **skills** enabled, and a browser Claude can control (the built-in browser in the Claude desktop app, or Claude in Chrome)
- The **Google Sheets connector**, so Claude can read and write your tracker
- You stay signed in to LinkedIn yourself. Claude never types your password.

## Install

**Claude Code (terminal):**
```
/plugin marketplace add evelynnnnn0409/coffee-chat-brew-agent
/plugin install coffee-chat-brew-agent@coffee-chat-brew-agent
```

**Claude app (desktop / web):** download this repo as a ZIP (green **Code** button → *Download ZIP*), unzip it, then zip just the `skills/coffee-chat-brew-agent/` folder and upload it under Settings → Capabilities → Skills.

**Manual:** copy `skills/coffee-chat-brew-agent/` into your skills folder (for example `~/.claude/skills/coffee-chat-brew-agent/`).

---

## Step 1 — Create your Google Sheet

Make a new Google Sheet with a tab named **`Coffee Chats`**. The fastest way is to import [`templates/coffee-chats-template.csv`](templates/coffee-chats-template.csv) (File → Import → Upload → *Replace current sheet*), then rename the tab to `Coffee Chats`.

Or set up row 1 by hand with these headers. Claude maps columns **by header name**, so you can reorder them, but keep the names exactly as written:

| Column | Header | What goes in it |
|---|---|---|
| A | **Chat ID** | Formula, auto-filled (`CC-001`, `CC-002`, …) |
| B | **Name** | Person's full name |
| C | **Company** | |
| D | **LinkedIn / Email** | Profile URL |
| E | **Title** | |
| F | **Team / Function** | Team or product, plus city |
| G | **Connection** | Dropdown (see below) |
| H | **How Found** | Dropdown |
| I | **Outreach Channel** | Dropdown |
| J | **Status** | Dropdown |
| K | **Date Reached Out** | Date |
| L | **Follow-up Due** | Formula, auto-filled (+7 days) |
| M | **Chat Date** | Date of the actual chat |
| N | **Thank-you Sent** | Date or ✓ |
| O | **Referral** | Dropdown |
| P | **Next Step** | Free text |
| Q | **Key Takeaways / Notes** | Free text. Claude pastes the sent note here. |

### Formulas

Put these in **row 2**, then drag them down as far as you'll need (row 500 or so). Claude leaves these columns alone.

**Chat ID** (A2):
```
=IF(B2="","","CC-"&TEXT(ROW()-1,"000"))
```

**Follow-up Due** (L2). Shows 7 days after you reached out, and clears once the chat is booked or the thread has ended:
```
=IF(OR(K2="",M2<>"",J2="Declined",J2="No Response",J2="Completed",J2="Thank-you Sent"),"",K2+7)
```

Format columns K, L and M as **Format → Number → Date**.

### Dropdowns

Select the column (from row 2 down), go to **Data → Data validation → Dropdown**, and add these options. The skill writes the **bold** values, so keep those exactly as written. Change the others however you like.

- **Connection**: School alum · Classmate · Ex-colleague · Warm intro · **Cold** (add your own school or community groups, e.g. "Kellogg alum")
- **How Found**: **LinkedIn** · Alumni directory · Company event / info session · Club / trek · Referral / intro · Other
- **Outreach Channel**: **LinkedIn invite note** · LinkedIn InMail · Email · Intro email · In person
- **Status**: To Reach Out · **Reached Out** · Followed Up · Scheduled · Completed · Thank-you Sent · No Response · Declined
- **Referral**: N/A · **Not yet asked** · Asked · Offered · Referred · Declined

### Get the Sheet ID

The ID is the long string in the sheet's URL:

```
https://docs.google.com/spreadsheets/d/  THIS_PART_IS_THE_ID  /edit
```

## Step 2 — Configure the skill

Open `skills/coffee-chat-brew-agent/SKILL.md` and fill in section **0. Configuration**:

```
USER_NAME:        Alex
USER_INTRO:       a first-year MBA at Kellogg with 5 years in data and analytics
TARGET_ROLES:     PM roles in tech
SHARED_TIES:      Kellogg, Northwestern
CHAT_LANGUAGE:    English
SPREADSHEET_ID:   1AbC...xyz
SHEET_TAB:        Coffee Chats
```

If you leave anything blank, Claude will ask for it the first time you run the skill.

> 🔒 If you fork this repo, **don't commit your filled-in config to a public repo**. Your Sheet ID and personal details belong only in your local copy.

## Step 3 — Use it

Just paste a profile link:

> Coffee chat invite: https://www.linkedin.com/in/someone/ — angle: she moved from consulting into PM

Claude shows you a short profile summary and a draft with its character count. Reply "send", or edit the text first, and it sends the invite and logs the row.

---

## License

MIT
