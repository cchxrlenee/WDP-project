**USE CASE 1: Send Help Request**

1. Open Help page  
2. Tap "I need help"  
3. Pick supporter  
4. Confirm request  
5. Alert sent to supporter

*Actor: Person with Intellectual Disability (secondary actor: Supporter)*  
*Goal: Get help and protect the PWID from getting scammed*  
*Pre-condition: PWID is logged in and has at least one supporter*  
*Post-condition: Request is saved as the latest alert and the chosen supporter is notified*  
*If something goes wrong: no supporter linked → app asks PWID to add one first. PWID cancels at confirm → nothing is sent.*

---

**USE CASE 2: Edit Request**

1. Open Help page  
2. Go to Latest Alert  
3. Click Edit Request  
4. Change supporter or what happened  
5. Click Save Changes

*Actor: Person with Intellectual Disability*  
*Goal: Change who the help goes to and what it is about*  
*Pre-condition: PWID has sent a request that is still the latest alert*  
*Post-condition: Updated request is saved and the supporter sees the new details*  
*If something goes wrong: required field left empty → app shows a simple message and does not save. PWID leaves without saving → old request stays.*

---

**USE CASE 3: Delete Request**

1. Open Help page  
2. Go to Latest Alert  
3. Click Delete Request  
4. Confirm delete  
5. Request removed

*Actor: Person with Intellectual Disability*  
*Goal: Cancel a request sent by mistake or no longer needed*  
*Pre-condition: PWID has a latest alert*  
*Post-condition: Request is removed and no longer shown as the latest alert*  
*If something goes wrong: PWID taps "No" at confirm → request stays.*

---

**USE CASE 4: Remove Alert from History**

1. Open Help page  
2. Tap Alert history  
3. Select an old alert  
4. Click Remove  
5. Confirm remove

*Actor: Person with Intellectual Disability*  
*Goal: Keep alert history clear by removing old alerts*  
*Pre-condition: Alert history has at least one alert*  
*Post-condition: Selected alert no longer appears in history*  
*If something goes wrong: history is empty → app shows "No alerts yet". PWID cancels at confirm → alert stays.*

---

**USE CASE 5: Change Notification Settings**

1. Open Help page  
2. Tap Notification settings  
3. Choose Sound, Vibration or Both  
4. Click Save  
5. See confirmation

*Actor: Person with Intellectual Disability*  
*Goal: Choose how they are notified so alerts are easy to notice*  
*Pre-condition: PWID is logged in*  
*Post-condition: New setting is saved and used for future alerts*  
*If something goes wrong: save fails → old setting is kept and app asks PWID to try again.*

