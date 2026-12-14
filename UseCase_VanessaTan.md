# Use Case: Trusted Supporter & Consent Management

| | |
|---|---|
| **Author** | Vanessa [add surname] |
| **Project** | SafeSteps (Dell InnovateDash x MINDS), Web Development Project |
| **Feature** | Trusted Supporter & Consent Management (Create, Retrieve, Update, Delete) |
| **Business need** | Privacy and consent |
| **Tech context** | Python, Flask, Jinja2, SQLite |

## Table of Contents

1. [Purpose](#1-purpose)
2. [Actors](#2-actors)
3. [Assumptions](#3-assumptions)
4. [Scenarios](#4-scenarios)
5. [End-to-End Scenario (Proposal Slide)](#5-end-to-end-scenario-proposal-slide)
6. [Use Case Details](#6-use-case-details)
7. [User Journey](#7-user-journey)
8. [Business Rules](#8-business-rules)
9. [Data Validation Rules](#9-data-validation-rules)
10. [Accessibility Requirements](#10-accessibility-requirements)
11. [Traceability](#11-traceability)
12. [AI Collaboration Record](#12-ai-collaboration-record)

## 1. Purpose

Persons with intellectual disability (PWIDs) need protection from online scams without losing their privacy and independence. This feature lets a PWID decide who their trusted supporters are, what each supporter can see or get, and when alerts may be sent. Consent is recorded, dated and can be changed or withdrawn at any time. The PWID stays in control.

## 2. Actors

| Actor | Type | Description |
|---|---|---|
| PWID | Primary | Registered user who owns the consent settings. Has different levels of independence and cognitive accessibility needs. |
| Trusted Supporter | Secondary | Parent, caregiver or friend invited by the PWID. Sees only what the PWID allows. |
| System | Supporting | Validates input, stores consent records, enforces permissions, sends invitations and notifications. |

Out of scope for this feature: alert creation (Help Request / Alert feature), scam link checking, learning content.

## 3. Assumptions

> [!NOTE]
> These assumptions must be confirmed with the team and checked against the prototype.

- **A1.** A supporter must have a SafeSteps account (or create one) to accept an invite.
- **A2.** A PWID has an independence setting. In **Independent mode** the system sends no automatic notices to supporters.
- **A3.** Each supporter has four permission toggles, all **off by default**: View my alerts, Get my help requests, View my scam reports, Get emergency notifications.
- **A4.** Supporter status values: Pending, Active, Paused, Declined, Removed.
- **A5.** Removing a supporter keeps a dated history record but ends all access.
- **A6.** An invite expires after 7 days.
- **A7.** Emergency notifications go only to supporters the PWID has already enabled for them. The system never adds recipients on its own.

## 4. Scenarios

| ID | Scenario | CRUD |
|---|---|---|
| UC1 | Invite a trusted supporter and choose their access | Create |
| UC2 | View my supporters and their permissions | Retrieve |
| UC3 | Change what a supporter can see or get | Update |
| UC4 | Pause a supporter | Update |
| UC5 | Remove a supporter | Delete |
| UC6 | Supporter responds to an invite (accept or decline) | Update |
| UC7 | Review consent history | Retrieve |

## 5. End-to-End Scenario (Proposal Slide)

The Week 9 proposal slide combines **UC1** and **UC6** into one scenario: *Invite and accept a trusted supporter*.

**Pre-condition:** PWID is logged in.

```mermaid
flowchart LR
    A["1. Invite<br/>by PWID"] --> B["2. Set access<br/>by PWID"]
    B --> C["3. Confirm<br/>by PWID"]
    C --> D["4. Save<br/>by System"]
    D --> E["5. Accept<br/>by Supporter"]
    D -.->|Save fails| F["Nothing changes"]
    E -.->|Supporter declines| G["No access given"]
```

| Slide step | Use case steps |
|---|---|
| 1. Invite | UC1 steps 1 to 3 |
| 2. Set access | UC1 steps 5 and 6 |
| 3. Confirm | UC1 steps 7 and 8 |
| 4. Save | UC1 steps 4 and 9 (validate, save with a date, send invite) |
| 5. Accept | UC6 steps 1 to 4 |

**Exceptions shown on the slide**
- Step 4 fails: nothing changes (UC1 exception E4).
- Step 5, supporter declines: no access given (UC6 alternate flow A1).

**Post-condition:** Dated consent is saved. The supporter sees only what the PWID allowed.

## 6. Use Case Details

### UC1: Invite a trusted supporter (Create)

**Primary actor:** PWID  **Supporting:** System, Trusted Supporter

**Pre-conditions**
1. PWID is logged in.
2. PWID is on the Supporter page.

**Main flow**
1. PWID selects "Add supporter".
2. System shows a simple form: supporter name, relationship (e.g. Mother), and email or phone.
3. PWID fills in the details.
4. System validates the input (required fields present, valid format, supporter not already in the list).
5. System shows the four permission toggles, all off, each with a plain-language explanation.
6. PWID switches on the permissions they want to give.
7. System shows a summary ("Jane can get your help requests. She cannot see anything else.") and asks the PWID to confirm.
8. PWID confirms.
9. System saves the supporter with status Pending and a dated consent record, then sends the invite.

**Post-conditions**
- A supporter record with status Pending exists.
- A dated consent record exists listing the chosen permissions.
- The supporter has access to nothing until they accept.

**Alternate flows**
- **A1.** PWID turns on no permissions. The system saves the supporter with no access, and the PWID can add permissions later.
- **A2.** Supporter has no account. The invite link lets them register first, then accept.
- **A3.** PWID is in Independent mode. The invite is still sent, but no automatic notices will go out after acceptance.

**Exception flows**
- **E1.** Required field missing or invalid format: the system highlights the field and shows a short, non-judgemental message ("Please enter an email like name@example.com"). Nothing is saved.
- **E2.** Duplicate supporter: the system says this person is already in the list and links to their entry.
- **E3.** PWID cancels at the confirmation step: nothing is saved.
- **E4.** Database save fails: the system shows "Something went wrong, nothing was changed. Please try again." No partial record or permission is stored.
- **E5.** Invite cannot be delivered: the supporter stays Pending and the PWID is told the invite did not send, with an option to resend.

---

### UC2: View my supporters and permissions (Retrieve)

**Primary actor:** PWID

**Pre-conditions:** PWID is logged in.

**Main flow**
1. PWID opens the Supporter page.
2. System retrieves all supporters linked to this PWID.
3. System displays each supporter with name, relationship, status, and the current state of each permission toggle.
4. PWID can search or filter by name or status.

**Post-conditions:** No data is changed.

**Exception flows**
- **E1.** No supporters yet: the system shows a friendly empty state and an "Add supporter" button.
- **E2.** Data cannot be loaded: the system shows a simple error and a retry button.

---

### UC3: Change a supporter's access (Update)

**Primary actor:** PWID

**Pre-conditions**
1. PWID is logged in.
2. The supporter exists with status Active, Pending or Paused.

**Main flow**
1. PWID opens a supporter's card.
2. System shows the current toggles.
3. PWID switches one or more toggles on or off.
4. System validates the change and saves it immediately with a date and time.
5. System confirms the change ("Jane can no longer see your alerts").

**Post-conditions**
- The new permissions apply immediately.
- A dated consent history entry records the change.

**Alternate flow**
- **A1.** PWID turns on "Get emergency notifications". The system shows a one-line explanation of what will be sent and to whom, and asks for confirmation before saving.

**Exception flows**
- **E1.** Save fails: the old permissions remain in force, and the system tells the PWID the change was not saved.
- **E2.** Supporter was removed on another device while editing: the system tells the PWID this supporter no longer exists and refreshes the list.
- **E3.** PWID is in Independent mode and turns on an automatic-alert permission: the system saves it but explains that no automatic notices are sent in this mode.

---

### UC4: Pause a supporter (Update)

**Primary actor:** PWID

**Pre-conditions:** Supporter status is Active.

**Main flow**
1. PWID selects "Pause supporter" on the supporter's card.
2. System asks "Pause Jane? She won't get anything until you turn her back on."
3. PWID confirms.
4. System sets status to Paused, keeps the saved toggle settings, and stops all notifications and access for this supporter.
5. System logs the change with a date.

**Post-conditions**
- Supporter has no access while Paused.
- PWID can resume at any time, and the earlier settings are restored.

**Exception flows**
- **E1.** Supporter is already Paused: the button shows "Resume supporter" instead.
- **E2.** Save fails: the supporter remains Active, and the system says nothing was changed.

---

### UC5: Remove a supporter (Delete)

**Primary actor:** PWID

**Pre-conditions:** Supporter exists (any status).

**Main flow**
1. PWID selects "Remove supporter".
2. System asks for confirmation in plain language ("Remove Jane? She will no longer see or get anything. You can invite her again later.").
3. PWID confirms.
4. System sets status to Removed, revokes all permissions, and ends access immediately.
5. System records the removal with a date in the consent history.
6. System shows a confirmation message.

**Post-conditions**
- Supporter has no access and receives no notifications.
- A dated history record remains (A5).

**Exception flows**
- **E1.** PWID cancels at confirmation: nothing changes.
- **E2.** Save fails: the supporter stays in their current state and the system asks the PWID to try again.
- **E3.** Supporter has a pending alert in progress: the removal still takes effect immediately and no further notifications are sent to this supporter.

---

### UC6: Supporter responds to an invite (Update)

**Primary actor:** Trusted Supporter  **Supporting:** System, PWID

**Pre-conditions:** Invite exists with status Pending and has not expired.

**Main flow**
1. Supporter opens the invite link.
2. System shows who invited them and exactly what they would be able to see or get.
3. Supporter selects "Accept".
4. System sets status to Active, applies the PWID's permissions, and notifies the PWID.

**Post-conditions**
- Supporter status is Active and has only the permissions the PWID chose.

**Alternate flow**
- **A1.** Supporter selects "Decline". The system sets status to Declined, grants no access, and tells the PWID.

**Exception flows**
- **E1.** Invite expired (A6): the system explains it has expired and tells the supporter to ask the PWID to send a new one.
- **E2.** PWID removed the invite before it was accepted: the system shows that the invite is no longer valid.
- **E3.** Supporter is not logged in: the system asks them to log in or register, then returns to the invite.

---

### UC7: Review consent history (Retrieve)

**Primary actor:** PWID

**Main flow**
1. PWID selects "Consent history".
2. System lists dated entries (invited, permission changed, paused, resumed, removed) for each supporter, newest first.

**Post-conditions:** No data is changed.

**Exception flow**
- **E1.** No history yet: the system shows a short message explaining that changes will appear here.

## 7. User Journey

| Stage | PWID does | PWID sees | PWID feels / needs | Pain point addressed |
|---|---|---|---|---|
| 1. Invite | Adds a supporter's name and contact | A short, simple form with example text | Safe, not rushed | Consent is informal and not recorded |
| 2. Choose access | Switches toggles on or off | Four toggles with plain-language labels, all off by default | In control | Supporters may see everything |
| 3. Agree to alert | Reviews the summary and confirms | One sentence stating who gets what | Informed and respected | Alerts may go out without the PWID knowing |
| 4. Adjust or remove | Changes, pauses or removes a supporter | Clear buttons: Pause supporter, Remove supporter | Independent | Support arrangements are hard to change |

**Alternate paths:** supporter declines, PWID stays in Independent mode, PWID invites a supporter without an account.
**Exception paths:** see the exception flows under each use case.

## 8. Business Rules

- **BR1.** All permissions are off by default.
- **BR2.** A supporter receives nothing before they accept.
- **BR3.** Every consent change is saved with a date and time.
- **BR4.** Alerts and notifications are sent only to supporters the PWID has enabled for that item.
- **BR5.** The PWID can change, pause or remove a supporter at any time, and the change applies immediately.
- **BR6.** A supporter cannot change a PWID's permissions.
- **BR7.** In Independent mode the system sends no automatic notices.
- **BR8.** Messages use short sentences, plain language and a non-judgemental tone.

## 9. Data Validation Rules

| Field | Rule |
|---|---|
| Supporter name | Required, 1 to 50 characters, letters, spaces and common name punctuation only |
| Relationship | Required, chosen from a list (Parent, Sibling, Caregiver, Friend, Other) |
| Contact | Required, valid email format or valid phone format |
| Permissions | Each is true or false, unknown fields are rejected |
| Status | Must be one of Pending, Active, Paused, Declined, Removed |
| Duplicates | A PWID cannot add the same supporter twice |

## 10. Accessibility Requirements

- Plain-language labels and short sentences.
- Large buttons and clear contrast, with a "Read this page" option (as in the wireframe).
- Confirmation before destructive or sensitive actions (remove, enable emergency notifications).
- Every error message says what happened and what to do next.

## 11. Traceability

| Business need (proposal slides) | Use case |
|---|---|
| Consent is recorded and dated | UC1, UC3, UC7 |
| Access is limited per supporter and per type of information | UC1, UC3 |
| Alerts go out only when the PWID has agreed | UC1, UC3, BR4 |
| Permissions can be changed or removed at any time | UC3, UC4, UC5 |

## 12. AI Collaboration Record

| Item | Details |
|---|---|
| AI tool(s) used | [e.g. Claude] |
| Sections AI-assisted | [e.g. first draft of structure, exception flows, validation rules, formatting for GitHub] |
| How the output was evaluated | [e.g. checked against the problem statement and wireframe; compared toggle names with the prototype] |
| What I changed | [e.g. rewrote actor descriptions, changed invite expiry, added Independent mode behaviour] |
| What I rejected | [e.g. removed suggestions that did not fit the prototype] |
| Self-check against checklist | [date, result] |
| Peer review | [teammate names, date, comments] |
