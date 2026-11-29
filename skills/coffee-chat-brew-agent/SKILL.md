---
name: "coffee-chat-brew-agent"
description: "Use when the user shares a LinkedIn profile link for coffee chat outreach: research the profile, draft a personalized connection note of 300 characters or fewer, send it only after their OK, and log it in their Coffee Chats Google Sheet."
---

# Coffee Chat Brew Agent

The user does coffee chat outreach on LinkedIn. They paste a LinkedIn profile URL, sometimes with an angle they want to use. This skill turns that into a sent connection invite with a personalized note, logged in their own Google Sheet.

## 0. Configuration (edit before first use)

Fill these in once. The rest of the skill refers to them.

```
USER_NAME:        {Your first name, as you sign notes}
USER_INTRO:       {One clause about you, e.g. "a first-year MBA at Kellogg with 5 years in data and analytics"}
TARGET_ROLES:     {What you're exploring, e.g. "PM roles in tech"}
SHARED_TIES:      {Schools / networks worth mentioning, e.g. "Kellogg, Northwestern"}
CHAT_LANGUAGE:    {Language to talk to you in, e.g. "English" or "Traditional Chinese"}
SPREADSHEET_ID:   {Your Google Sheet ID — the long string in the sheet URL between /d/ and /edit}
SHEET_TAB:        Coffee Chats
```

If any value is still a `{placeholder}`, ask the user for it before doing anything else, and suggest they save it into this file.

Talk to the user in CHAT_LANGUAGE. The invite note itself is in English unless the user says otherwise.

## 1. Read the profile

- Use the built-in browser (load the `built-in-browser` skill first if this session hasn't). Open the profile URL with `preview_start` or `navigate`, then read it with `get_page_text`.
- If LinkedIn shows a sign-in / authwall page, stop and ask the user to sign in themselves in the browser pane. Never type their password.
- Pull out: full name (use the URL slug to complete a surname shown as an initial), current title, company, team/product, location, any shared school or network from SHARED_TIES, number of mutual connections, career path (especially any transition into the user's TARGET_ROLES), and 1–2 recent posts or projects that make a specific hook.
- Check the connection state on the page:
  - **Connect** available → continue.
  - **Pending** → an invite is already out. Tell the user and don't send another one.
  - **1st degree / Message only** → no invite needed. Offer to draft a direct message instead (same rules: ≤300 chars, their OK before sending).

## 2. Check for duplicates

Open SPREADSHEET_ID, tab SHEET_TAB. Read the whole tab. If the same LinkedIn URL, or the same name + company, is already there, show the user the existing row and ask before going further.

## 3. Draft the note

- Hard limit: **300 characters including spaces**. Count with code (`len()`), not by eye, and show the count. If the invite box on the page shows a lower limit (LinkedIn caps notes lower on some accounts), fit that limit instead.
- Example of the target style (fictional people):
  > Hi Jordan! I'm Alex, a first-year MBA at Kellogg with 5 years in data and analytics. I'm exploring PM roles in tech and would love to hear about your move from consulting into product at Acme. Would you be open to a 20-minute chat? Thanks so much!
- Structure: greeting with first name → who the user is (USER_INTRO, one clause) → one specific hook from their profile (their team, a post, a career move, a shared tie) → the ask (a 20-minute chat) → thanks.
- Don't write "Thanks for connecting" in an invite, since they haven't connected yet.
- If the user gave an angle, use it. Use a shared tie from SHARED_TIES when one exists.

## 4. Get the user's OK — required

Show them: a 2–3 line profile summary (title, team, connection, the hook you used) and the draft with its character count. Optionally offer one alternative angle.

**Do not send until the user clearly says yes in this conversation.** If they edit the text, recount the characters and send their version.

## 5. Send the invite

- On the profile, click **Connect**. It may be under the **More** menu.
- Choose **Add a note**. Type the approved text exactly.
- Before clicking **Send**, read the box back and confirm the text matches the approved note and is under the limit.
- If LinkedIn blocks the note (monthly limit on personalized invites, a premium prompt, an email-address requirement, a CAPTCHA), stop and tell the user what the page says. Don't work around it, and don't send without the note unless they say so.
- After sending, re-read the page and confirm the button now shows **Pending**.
- One invite at a time, each with the user's OK. No bulk sending.

## 6. Log it in the sheet

- Read the header row first and map fields by header name. Users rearrange columns, so never assume column letters.
- Write to the first empty row (the first row where **Name** is blank).
- Leave the formula columns alone: **Chat ID** (auto CC-xxx) and **Follow-up Due** (auto +7 days). Pass `null` for them in the values array so they're skipped.
- Fill in:
  - Name, Company, LinkedIn / Email (profile URL), Title, Team / Function (team/product + city)
  - Connection: pick the closest of the sheet's options (e.g. School alum / Classmate / Ex-colleague / Warm intro / Cold)
  - How Found: LinkedIn (unless the user says otherwise)
  - Outreach Channel: LinkedIn invite note
  - Status: Reached Out
  - Date Reached Out: today (m/d/yyyy)
  - Referral: Not yet asked
  - Next Step: Wait for them to accept; follow up if no response by Follow-up Due
  - Key Takeaways / Notes: date + what was sent (paste the note text), their background in a sentence or two, the hook used, mutual connections count
- Read the row back and check that Chat ID and Follow-up Due show values. If they're blank, the sheet's formulas are missing — tell the user and point them to the setup steps in the README.

## 7. Report

Keep it short, in CHAT_LANGUAGE: who it went to, the Chat ID, the Follow-up Due date, and one line on how this person might be useful (for example, "they moved from data into PM, a path similar to yours").
