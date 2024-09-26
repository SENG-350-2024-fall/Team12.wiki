| Use Case | Conduct virtual triage |
|--|--|
| Description | Nurse assesses patients online |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions |
| Steps | 1. Nurse navigates to virtual triage queue <br> 2. Nurse selects a patient <br> 3. Nurse reviews patient's submitted information and medical history <br> 4. Nurse asks any additional questions via chat <br> 5. Nurse determines severity and notifies patient of next steps <br> 6. Nurse marks triage as complete |
| Variations | #5. Nurse may mark triage as incomplete if patient needs to be triaged in person |
| Non - Functional | System must display patient information for nurse within 2 seconds |
| Issues | What happens if patient becomes unresponsive in the chat? |

| Use Case | Add notes in patient's record |
|--|--|
| Description | Nurse logs notes about a patient's condition and any additional observations |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions <br> Nurse has conducted patient's virtual triage |
| Steps | 1. Nurse navigates to patient's record in the system <br> 2. Nurse selects "Add note" button" <br> 3. Nurse enters observations <br> 4. Nurse selects "Save note" |
| Variations |  |
| Non - Functional | Notes can be added for both virtual and in person triages |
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

| Use Case | Conduct in person triage |
|--|--|
| Description | Nurse assesses patients who were advised to be triaged in person |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions <br> Nurse conducted virtual triage and determined patient should be triaged in person <br> Patient has arrived at ED |
| Steps | 1. Nurse finds patient's record in the system <br> 2. Nurse assesses patient <br> 3. Nurse determines severity and notifies patient of next steps <br> 4. Nurse marks triage as complete |
| Variations |  |
| Non - Functional |  |
| Issues |  |

| Use Case | Provide instructions to patient |
|--|--|
| Description | Nurse notifies patient of appropriate course of action after triage |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions <br> Nurse has conducted patient's virtual triage |
| Steps | 1. Nurse determines course of action for patient <br> 2. Nurse notifies patient of the instructions <br> 3. Nurse records instructions to patient's record |
| Variations |  |
| Non - Functional |  |
| Issues |  |

![image](https://github.com/user-attachments/assets/ebf70117-abfb-44fa-9d06-4c719f3c914e)
