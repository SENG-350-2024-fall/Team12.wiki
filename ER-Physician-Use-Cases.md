| Use Case | Physician_Views_Patient_Queue |
| --- | --- |
| Description | ER Physician views patient queue |
| Actors | ER Physician |
| Assumptions | - ER Physician is logged in as valid user <br/>- Patient Queue is populated |
| Steps | 1. Select View Patient Queue <br/> 2. Select desired ER branch |
| Non - Functional | Must be fast as Physicians don't have much time in between Patients |
| Issues | Need to implement fast and efficient Queue algorithm |

| Use Case | Physician_Views_Patient's_Triage_Info |
| --- | --- |
| Description | ER Physician navigates to notes from Patient's Triage to prepare for Patient's visit |
| Actors | ER Physician |
| Assumptions | - Physician is logged in as valid user <br/>- Patient has been triaged and notes have been logged by Nurse |
| Steps | 1. Navigate to View Patient Queue <br/> 2. Select desired Patient for viewing |
| Issues | Must ensure Patient's Triage info being logged is a requirement for admittance into the Patient Queue |