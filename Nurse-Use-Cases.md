| Use Case | Conduct virtual triage |
|--|--|
| Description | Nurse assesses patients and determines appropriate course of action |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions |
| Steps | 1. Nurse navigates to virtual triage queue <br> 2. Nurse selects a patient <br> 3. Nurse reviews patient's submitted information and medical history <br> 4. Nurse asks any additional questions via chat <br> 5. Nurse determines severity and notifies patient of next steps <br> 6. Nurse marks triage as complete |
| Variations | #6. Nurse may mark triage as incomplete if patient needs to be triaged in person |
| Non - Functional | System must display patient information for nurse within 2 seconds <br> System must support real-time chat |
| Issues | What happens if patient becomes unresponsive in the chat? |

| Use Case | Add notes in patient's record |
|--|--|
| Description | Nurse logs notes about a patient's condition and any additional observations |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Nurse has conducted patient's virtual triage |
| Steps | 1. Nurse navigates to patient's record in the system <br> 2. Nurse selects "Add note" button" <br> 3. Nurse enters observations <br> 4. Nurse selects "Save note" |
| Variations |  |
| Non - Functional | Notes can be added for virtual and in person triages <br> Notes can be viewed by nurse and physician |
| Issues | Will there be a format to follow so notes are more standardized? |

| Use Case | Update ED availability |
|--|--|
| Description | Nurse updates the ED's current load |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Nurse has access to current ED availability |
| Steps | 1. Nurse navigates to ED availability page <br> 2. Nurse updates load information such as number of patients waiting and expected wait times <br> 3. System reflects these updates in real time |
| Variations |  |
| Non - Functional | System must display updated information across all connected devices within 30 seconds |
| Issues | Does nurse notify patients of when to come in or is this automated? |