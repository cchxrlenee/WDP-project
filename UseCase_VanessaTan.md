# Feature: Trusted Supporter & Consent Management

## Actors

- **PWID User:** owns the consent settings and decides who supports them and what they can see or get.
- **Trusted Supporter:** a parent, caregiver or friend (for example Jane Doe, Mother) who sees or gets only what the PWID allows.
- **System:** validates input, saves consent records, sends invites and notifications.

## Assumptions

- The Supporter page lists each supporter by name and relationship, and each one expands to show access options.
- Four access options, all **off by default**: View my alerts, Get my help requests, View my scam reports, Get emergency notifications.
- Each supporter card has Pause supporter and Remove supporter buttons.
- A Privacy panel on the Supporter page says "Supporters cannot read your private messages. You choose what to share."
- A supporter needs an account to accept an invite. [CONFIRM]
- Supporter statuses: Pending, Active, Paused, Declined, Removed. [CONFIRM]
- Invites expire after 7 days. [CONFIRM]

---

# Use Case 1: Invite & Accept a Supporter

## Goal
Allow a PWID user to invite a trusted supporter, choose what they can see or get, and have the supporter accept.

## Primary Actor
PWID User

## Secondary Actors
Trusted Supporter, System

## Preconditions

- User is logged in.
- User can open the Supporter page.

## Main Flow

1. User selects Supporter in the menu.
2. System displays the Supporter page ("People you trust to help you") with the list of supporters and the Privacy panel.
3. User selects Add a supporter.
4. User enters the supporter's name, relationship and contact details. [CONFIRM fields]
5. System validates the details.
6. System displays "What they can see or get" with the four access options, all switched off:
   - View my alerts
   - Get my help requests
   - View my scam reports
   - Get emergency notifications
7. User switches on the access they want to allow.
8. System displays a short summary, for example "Jane can get your help requests. She cannot see anything else." [CONFIRM]
9. User confirms.
10. System saves the supporter as Pending with a dated consent record and sends the invite.
11. Supporter opens the invite, sees exactly what they would see or get, and selects Accept. [CONFIRM]
12. System changes the status to Active, adds the supporter to the list and notifies the PWID user.

## Alternative Flow

### User Allows No Access

1. User leaves every option switched off.
2. System saves the supporter with no access.
3. User can switch options on later.

### Supporter Has No Account

1. Supporter opens the invite.
2. System asks them to register.
3. Supporter registers and returns to the invite.

### Supporter Declines

1. Supporter selects Decline.
2. System changes the status to Declined and notifies the PWID user.
3. No access is given.

### User Opens the Privacy Panel

1. User selects Privacy on the Supporter page.
2. System displays "Supporters cannot read your private messages. You choose what to share."

### User Reads the Page Aloud

1. User selects Read this page at any step.
2. System reads the page content aloud.

## Exception Flow

### Invalid Information

1. User enters missing or invalid details.
2. System displays a simple error message.
3. Nothing is saved until the user corrects the details.

### Duplicate Supporter

1. User enters someone already in the list.
2. System tells the user and shows the existing entry.

### User Cancels

1. User leaves before confirming.
2. Nothing is saved.

### Save Fails

1. System cannot save the supporter.
2. System displays "Something went wrong, nothing was changed."
3. No partial record or access is stored.

### Invite Not Delivered

1. System cannot send the invite.
2. Supporter stays Pending.
3. User can resend the invite.

### Invite Expired or Cancelled

1. Supporter opens an expired or cancelled invite.
2. System explains the invite is no longer valid.
3. No access is given.

## Postconditions

- Dated consent record is saved in the database.
- Supporter is Active and appears on the Supporter page.
- Supporter sees or gets only what the PWID user allowed.
- Supporter has no access before accepting.

---

# Use Case 2: Manage a Supporter's Access

## Goal
Allow a PWID user to view their supporters and change or pause what each one can see or get.

## Primary Actor
PWID User

## Preconditions

- User is logged in.
- User has at least one supporter.

## Main Flow

1. User opens the Supporter page.
2. System displays each supporter with their name and relationship (for example Jane Doe, Mother; John Tan, Friend).
3. User selects a supporter to expand their card.
4. System displays "What they can see or get" with the four access options and their current settings.
5. User switches one or more options on or off.
6. System validates and saves the change straight away with the date and time.
7. System displays a confirmation message.

## Alternative Flow

### User Pauses a Supporter

1. User selects Pause supporter.
2. System stops all access for that supporter and keeps their settings.
3. User can later resume the supporter to restore the earlier settings.

### Independent Support Level

1. User's support level is Independent.
2. System shows "Independent mode does not send automatic notices."
3. The saved options remain, but no automatic notices are sent.

## Exception Flow

### No Supporters Yet

1. System displays a friendly message.
2. System shows the Add a supporter button.

### Save Fails

1. System cannot save the change.
2. Previous access settings stay in force.
3. System tells the user the change was not saved.

### Supporter Already Removed

1. Supporter was removed on another device.
2. System tells the user and refreshes the list.

## Postconditions

- New access or Paused status applies immediately.
- The change is recorded with a date.

---

# Use Case 3: Remove a Supporter

## Goal
Allow a PWID user to stop sharing with a supporter at any time.

## Primary Actor
PWID User

## Preconditions

- User is logged in.
- The supporter is in the list.

## Main Flow

1. User opens the Supporter page and expands a supporter's card.
2. User selects Remove supporter.
3. System asks the user to confirm. [CONFIRM]
4. User confirms.
5. System changes the status to Removed and ends all access immediately.
6. System records the removal with the date.
7. System removes the supporter from the list and displays a confirmation message.

## Alternative Flow

### User Cancels

1. User selects Cancel.
2. Supporter remains unchanged.

## Exception Flow

### Save Fails

1. System cannot complete the removal.
2. Supporter stays in their current state.
3. System asks the user to try again.

## Postconditions

- Supporter has no access and receives no notifications.
- A dated history record remains.

---

# User Journey

## Scenario

A PWID user wants help from someone they trust, but wants to stay in control of what that person can see.

### Step 1

User opens the Supporter page and sees the people they trust.

### Step 2

User selects Add a supporter and enters the supporter's details.

### Step 3

User chooses exactly what the supporter can see or get. Everything starts switched off.

### Step 4

User reads a one-sentence summary and confirms.

### Step 5

System saves the consent with a date and sends the invite.

### Step 6

Supporter opens the invite, sees what they would get, and accepts.

### Step 7

System confirms that the supporter is now Active and shows them on the Supporter page.

### Step 8

Later, the user can change, pause or remove the supporter at any time.

## Alternate Paths

- User allows no access and adds it later.
- Supporter registers first, then accepts.
- Supporter declines, so no access is given.
- User pauses a supporter and resumes later.
- User selects Read this page to hear any screen aloud.

## Exception Paths

- Invalid details: a simple message is shown and nothing is saved.
- Save fails: nothing changes and the user can try again.
- Invite not delivered: the user can resend.
- Invite expired: no access is given.

## Outcome

The user gets protection from people they trust without losing their privacy or independence. Nothing is shared until the user chooses it and the supporter accepts.

---

# AI Collaboration Record

| Item | Details |
|---|---|
| AI tool(s) used |  Claude |
| Sections AI-assisted | first draft, exception flows, formatting |
| How the output was evaluated | checked against the problem statement and prototype |
| What I changed | rewrite steps and adjusted invite expiry |
| What I rejected | features my prototype does not have |
| Self-check and peer review | date, teammate names, comments |
