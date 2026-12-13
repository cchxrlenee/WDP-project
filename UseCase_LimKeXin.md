# Use Case 1: Manage Personal Profile

## Goal
Allow a PWID user to manage their personal profile information.

## Primary Actor
PWID User

## Preconditions
- User is logged in.
- User has access to the Preferences page.

## Main Flow

1. User navigates to Preferences.
2. User opens Profile Details.
3. System displays current profile information.
4. User selects Edit Profile.
5. User updates:
   - Full Name
   - Email Address
   - Contact Number
6. User selects Save Profile Details.
7. System validates the information.
8. System saves the changes.
9. System displays a success message.

## Alternative Flow

### Invalid Information

1. User enters invalid information.
2. System displays validation error.
3. User corrects the information.
4. System saves successfully.

## Postconditions

- Profile information is updated in the database.

---

# Use Case 2: Configure Support Level

## Goal
Allow a PWID user to select their preferred level of support.

## Primary Actor
PWID User

## Preconditions

- User is logged in.
- User accesses Preferences.

## Main Flow

1. User opens Support Level settings.
2. System displays:
   - Independent
   - Assisted
   - Protected
3. User reviews the descriptions.
4. User selects a support level.
5. User saves settings.
6. System updates support preferences.
7. System displays confirmation message.

## Alternative Flow

### User Cancels

1. User leaves without saving.
2. Previous support level remains unchanged.

## Postconditions

- Selected support level becomes active.

---

# Use Case 3: Customise Accessibility Preferences

## Goal

Allow a PWID user to customise accessibility settings based on personal needs.

## Primary Actor

PWID User

## Preconditions

- User is logged in.
- User accesses Preferences.

## Main Flow

1. User opens Display settings.
2. User chooses:
   - Text Size
   - Theme
   - Simple Mode
3. User opens Sound & Vibration settings.
4. User chooses:
   - Read Screen Titles Aloud
   - Vibration Strength
5. User saves settings.
6. System stores preferences.
7. System applies settings throughout the application.
8. System displays confirmation message.

## Alternative Flow

### User Changes Mind

1. User modifies settings.
2. User selects Cancel.
3. System discards changes.

## Postconditions

- Accessibility preferences are saved and applied.

---

# User Journey

## Scenario

A PWID user wants to make the application easier to use and ensure the support level matches their needs.

### Step 1

User opens the Preferences page.

### Step 2

User reviews personal profile information.

### Step 3

User updates profile details if necessary.

### Step 4

User chooses a preferred support level.

### Step 5

User adjusts accessibility settings such as text size, theme, simple mode, screen reader support, and vibration strength.

### Step 6

User saves settings.

### Step 7

System confirms that settings are applied throughout Guardly.

## Outcome

The user receives a personalised, accessible, and supportive application experience.