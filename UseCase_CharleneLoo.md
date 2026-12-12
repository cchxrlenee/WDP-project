# UC-01: Learn to recognise online scams
**Actor:** Person with intellectual disability
**Goal:** Learn to recognise and respond safely to online scams through accessible lessons, interactive simulations and quizzes.
**Preconditions:** Scam awareness lessons are available

**Main flow:**
1. User opens the learning page
2. User selects a scam awareness topic
3. System displays the learning materials
4. User completes a interactive scam simulation
5. User attempts a quiz to test their understanding
6. System evaluates the user's answers
7. System provides feedback

**Alternative flow**
- 5a. Incorrect answer -> System provides an explanation and allow the user to retry

**Postcondition:** User completes the learning activity and receives feedback on their understanding

# UC-02: Create and retrieve learning content
**Actor:** Administrator
**Goal:** Create and view scam learning materials for PWIDs
**Preconditions:** Administrator is authenticated
                   Administrator has permission to manage learning content

**Main flow:**
1. Administrator opens the administrator login dashboard
2. Administrator enters the access code
3. Administrator selects 'Add topic'
4. System displays the learning content creation form
5. Administrator fills in the required information and save
6. Administrator selects "View" for a learning topic.
7. System displays the selected learning materials for preview.

**Alternative flow**
- 5a. Missing or invalid information -> System displays validation messages and allows correction

**Postcondition:** Newly created learning materials are created and saved on the Learn page

# UC-03: Update and delete learning content
**Actor:** Administrator
**Goal:** Ensure accurate and relevant scam awareness learning materials by updating or retrieving content
**Preconditions:** Administrator is authenticated
                   Existing learning materials are available

**Main flow:**
1. Administrator opens the administrator login dashboard
2. Administrator enters the access code
3. Administrator selects 'Edit' for a learning topic
4. System displays the existing learning materials in an editable form.
5. Administrator modifies the required learning content
6. Administrator selects "Save Changes".
7. System validates the updated information.
8. System saves the changes and displays a success message.
9. System updates the learning materials on the Learn page.

**Alternative flow**
- - 3a. Administrator selects "Delete" instead of "Edit".
  1. System displays a deletion confirmation dialog.
  2. Administrator confirms the deletion.
  3. System removes the selected learning topic.
  4. System displays a success message.
  5. System updates the content list and Learn page.
- 3b. Administrator cancels the deletion → System retains the existing learning topic.
- 6a. Administrator cancels editing → System retains the original content.
- 7a. Updated information is invalid → System displays validation messages and allows corrections.

**Postconditions:** Updated learning materials are saved and reflected on the Learn page, or
                    Deleted learning materials are removed from the content list and Learn page.



