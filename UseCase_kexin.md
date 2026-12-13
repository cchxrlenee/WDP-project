# UC-01: Manage Personal Profile

**Actor:** PWID (Person with Intellectual Disability)

**Goal:** Update personal information and preferences to keep the profile accurate and personalised.

**Preconditions:** PWID has successfully logged in.

## Main Flow

1. PWID navigates to the Profile page.
2. System displays the current profile information.
3. PWID selects **Edit Profile**.
4. PWID updates profile details such as:
   - Profile Picture
   - Name
   - Email
   - Contact Number
5. PWID clicks **Save Changes**.
6. System validates the entered information.
7. System updates the profile.
8. System displays a success message.

## Alternative Flow

- 4a. Invalid email address entered → System displays a validation error message.
- 4b. Invalid contact number entered → System displays a validation error message.
- 4c. Required fields are left blank → System prompts the user to complete missing information.

## Postcondition

The updated profile information is stored in the database and reflected in the user's account.

---

## User Journey

### Scenario

A PWID changes their contact number after getting a new phone.

### User Goal

Keep profile information accurate so supporters and the system can reach them when needed.

### Journey Steps

1. Login to SafeSteps.
2. Navigate to **Profile**.
3. View current profile information.
4. Click **Edit Profile**.
5. Update contact number.
6. Review the updated information.
7. Click **Save Changes**.
8. System validates the information.
9. Profile is updated successfully.
10. Success message is displayed.
11. PWID confirms the updated contact number is shown on the profile page.

### Expected Outcome

The PWID successfully updates their profile information and can continue using SafeSteps with accurate personal details.

---

## Business Need Supported

This use case supports **Personalised Support and Independence Levels** by allowing PWIDs to maintain accurate and up-to-date personal information, ensuring that support services and communication remain relevant to their individual needs.

## CRUD Mapping

| Operation | Function |
|-----------|----------|
| Create | Create Profile |
| Read | View Profile |
| Update | Edit Profile Information |
| Delete | Remove Profile |

# UC-02: Configure Support Level

**Actor:** PWID (Person with Intellectual Disability)

**Goal:** Select an appropriate level of support based on individual independence and assistance needs.

**Preconditions:** PWID has successfully logged in and created a profile.

## Main Flow

1. PWID navigates to the Support Level section.
2. System displays available support levels:
   - Independent
   - Assisted
   - Protected
3. PWID reviews the support level cards.
4. PWID selects a preferred support level.
5. System displays a confirmation popup.
6. PWID confirms the selection.
7. System updates the support level.
8. System displays a success message.

## Alternative Flow

- 5a. PWID decides not to change support level → System returns to current settings without making changes.
- 6a. PWID selects **Cancel** → Current support level remains unchanged.

## Postcondition

The selected support level is saved and applied to the user's account.

---

## User Journey

### Scenario

A PWID feels they need additional support and changes their support level from **Independent** to **Assisted**.

### User Goal

Choose a support level that provides the right balance of independence and support.

### Journey Steps

1. Login to SafeSteps.
2. Navigate to **Profile**.
3. Open the **Support Level** section.
4. View the three support level cards:
   - Independent
   - Assisted
   - Protected
5. Read the short descriptions on each card.
6. Compare the available support options.
7. Select **Assisted**.
8. Review the confirmation popup explaining the changes.
9. Click **Confirm**.
10. System updates the support level.
11. Success message is displayed.
12. The Assisted support level becomes active.

### Expected Outcome

The PWID successfully selects a support level that matches their current needs and receives the appropriate level of guidance and assistance.

---

## Business Need Supported

This use case supports **Personalised Support and Independence Levels** by allowing PWIDs to choose the amount of support they receive according to their personal preferences and daily needs.

## CRUD Mapping

| Operation | Function |
|-----------|----------|
| Read | View Current Support Level |
| Update | Change Support Level |

# UC-03: Customize Accessibility Preferences

**Actor:** PWID (Person with Intellectual Disability)

**Goal:** Personalise the application's interface according to accessibility and usability needs.

**Preconditions:** PWID has successfully logged in.

## Main Flow

1. PWID navigates to the Accessibility Settings section.
2. System displays available accessibility options:
   - Text Size
   - Theme
   - Simple Mode
   - Read Screen Titles Aloud
   - Phone Vibration
3. PWID selects preferred accessibility settings.
4. PWID reviews the selected preferences.
5. PWID clicks **Save My Settings**.
6. System validates the settings.
7. System saves the preferences.
8. System applies the settings across the SafeSteps application.
9. System displays a success message.

## Alternative Flow

- 3a. PWID selects invalid settings combination → System prompts the user to choose a valid option.
- 5a. PWID chooses not to save → Changes are discarded.
- 6a. System encounters an error while saving → Error message is displayed and the user is prompted to try again.

## Postcondition

Accessibility preferences are saved and automatically applied across Home, Learn, Help, Supporter, and Profile pages.

---

## User Journey

### Scenario

A PWID finds the text difficult to read and wants a simpler interface with larger text and voice assistance.

### User Goal

Make the application easier to read and navigate according to personal accessibility needs.

### Journey Steps

1. Login to SafeSteps.
2. Navigate to **Profile**.
3. Open the **Display & Reading** section.
4. Change **Text Size** from Medium to Large.
5. Change **Theme** from Light to Dark.
6. Enable **Simple Mode**.
7. Open the **Sound & Vibration** section.
8. Enable **Read Screen Titles Aloud**.
9. Set **Phone Vibration** to Normal.
10. Review the selected preferences.
11. Click **Save My Settings**.
12. System saves the accessibility preferences.
13. Settings are applied across:
    - Home
    - Learn
    - Help
    - Supporter
    - Profile
14. Success message is displayed.
15. PWID navigates to another page and confirms the new settings are applied.

### Expected Outcome

The PWID can comfortably use the application with accessibility settings that improve readability, navigation, and overall user experience.

---

## Business Need Supported

This use case supports **Personalised Support and Independence Levels** by allowing PWIDs to customise the application according to their individual accessibility and usability needs, enabling them to use SafeSteps more confidently and independently.

## CRUD Mapping

| Operation | Function |
|-----------|----------|
| Create | Create Accessibility Preferences |
| Read | View Accessibility Preferences |
| Update | Modify Accessibility Preferences |
| Delete | Reset Accessibility Preferences |
