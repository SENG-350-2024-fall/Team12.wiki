
<img width="539" alt="image" src="https://github.com/user-attachments/assets/1e18ce72-c07d-46aa-8936-231b520b36f6">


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
| Steps | 1. Navigate to View Patient Queue <br/> 2. Select desired Patient <br/> 3. Select View Patient Triage Info |
| Issues | Must ensure Patient's Triage info being logged is a requirement for admittance into the Patient Queue |

| Use Case | Physician_Views_Patient's_Health_History |
| --- | --- |
| Description | ER Physician is able to select a Patient from the Patient Queue and view that Patient's Health history to prepare for or assist in a Patient's ER visit |
| Actors | ER Physician |
| Assumptions | - Physician is logged in as valid user <br/>- Patient has valid Health History logged in the MisterED System |
| Steps | 1. Navigate to View Patient Queue <br/> 2. Select desired Patient <br/> 3. Select View Patient Health History |
| Variations | Physician must also be able to view Health History of Patient's not currently admitted into the Patient Queue |
| Issues | Need to implement Database that stores Patient Health History |

| Use Case | Physician_Creates_Patient_Visit_Notes |
| --- | --- |
| Description | Physician writes notes during Patient's visit, to be logged under Patient's Health History in MisterED System |
| Actors | Physician |
| Assumptions | - Physician is logged in as valid user <br/>- Patient is currently visiting ER |
| Steps | 1. Physician opens notes for Patient's Visit Session <br/> 2. Physician and Patient discuss Patient's condition <br/>3. Physician logs conversation details and observations into Patient's Visit Notes <br/> 4. Physician saves Visit Notes <br/>5. Patient's Visit Notes are saved under Patient's Health History in MisterED System |
| Issues | Need to implement system for creating active Patient Visit Session |

| Use Case | Physician_Sends_Patient_Follow_Up_Instructions |
| --- | --- |
| Description | Physician has treated Patient, needs to provide follow up instructions that the Patient can view in MisterED System |
| Actors | ER Physician|
| Assumptions | - Physician is logged in as valid user <br/>- Physician has Patient's ER Visit Session Open<br/>- Patient has been sufficiently treated and is ready to be discharged from ER |
| Steps | 1. Select Add Follow-Up Instructions <br/> 2. Write notes for Patient to view <br/> 3. Save Instructions to Patient's ER Visit Session |
| Issues | Need to implement system for managing active Patient Visit Session |

| Use Case   | Create Account/Login |
|------------|----------------------|
| Description | Register with the Mister ED by creating an account and have the ability to access your account with user login details. |
| Actors     | Patient              |
| Assumptions | Users have the means to access Mister ED (WiFi, computer) |
| Steps      | 1. Search for Mister ED in the browser <br> 2. Sign Up <br> IN PARALLEL <br>&emsp;&emsp; - Enter name <br>&emsp;&emsp; - Enter health care number <br>&emsp;&emsp; - Enter contact information <br>&emsp;&emsp; - Create password and username <br> 3. Log In <br>&emsp;&emsp; - Enter username and password |
| Variations (Optional) | Users may not have their health card number and can enter this in person if needed. |