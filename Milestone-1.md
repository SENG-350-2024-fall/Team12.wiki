# System Description

**System Description**

The Mister Ed system will help address overloaded and overcrowded Emergency Departments (EDs). The system will display the availability and load of an ED and assist patients in determining whether they need to visit based on a "virtual triage." If it is determined that a patient needs to visit an ED, they can wait at home until notified about availability.
The system has four primary actors: Nurse, Patient, System Administrator, and ER Physician, each interacting with the system differently to enhance the efficiency of Emergency Departments.

A Patient is expected to create an account and enter details such as their name, location, health card number, etc.—information that can be used to identify and track the patient’s records. The patient will then have the opportunity to see the capacities of nearby EDs by setting their location and radius preferences in their account. The patient will then complete the virtual triage, which will determine if they need to go to the ER or if they can utilize an alternative health solution. If they need to go to the ER, they can enter a queue for their desired ER, which they searched for earlier. Once it’s their time to go to the ER (top of the queue), they will be notified.

The Nurse also has unique capabilities within the Mister Ed system. Nurses have their own accounts, which allow them to update the availability of the ED, assess registered patients through virtual triage, and if necessary, conduct an in-person triage. They can also log notes for the physician to review and provide patients with instructions on what to do next, such as visiting the ED, going to a primary care clinic, taking over-the-counter medication, or contacting a nurse hotline over the phone.

The Administrator uses Mister Ed to coordinate and communicate with healthcare providers to ensure patients receive the highest quality of care and service. Administrators are responsible for managing patient health information and visit history, modifying content, monitoring key performance indicators, troubleshooting system issues, and addressing or opening support tickets.

The ER Physician actor has access to their own version of Mister Ed, where they interact with the system in two primary ways. Physicians can view the Patient Queue, which lists patients who have completed virtual triage. From here, they can review each patient’s triage information and health history. Physicians can also create Visit Notes for a patient's visit and provide Follow-Up Instructions, which will be viewable by the patient.

# Contributions
Mateya: 
- Patient Actor use cases
- Intro of system description and edits
- Patient description in system description

Ryan:
- ER Physician use cases
- Created Use Case template in markdown for use by group members
- Wrote ER Physician section of System Description

Nahir: 
- Nurse use cases
- Nurse section of System Description

Josephine:
- Administrator use cases
- Administrator section of System Description

# ER Physician Use Case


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
| Actors     | ER Physician              |
| Assumptions | Users have the means to access Mister ED (WiFi, computer) |
| Steps      | 1. Search for Mister ED in the browser <br> 2. Sign Up <br> IN PARALLEL <br>&emsp;&emsp; - Enter name <br>&emsp;&emsp; - Enter health care number <br>&emsp;&emsp; - Enter contact information <br>&emsp;&emsp; - Create password and username <br> 3. Log In <br>&emsp;&emsp; - Enter username and password |



# Patient Use Case


![image](https://github.com/user-attachments/assets/8b397091-cfae-44a5-b4cf-78f581e76d77)
| Use Case   | Create Account/Login |
|------------|----------------------|
| Description | Register with the Mister ED by creating an account and have the ability to access your account with user login details. |
| Actors     | Patient              |
| Assumptions | Users have the means to access Mister ED (WiFi, computer) |
| Steps      | 1. Search for Mister ED in the browser <br> 2. Sign Up <br> IN PARALLEL <br>&emsp;&emsp; - Enter name <br>&emsp;&emsp; - Enter health care number <br>&emsp;&emsp; - Enter contact information <br>&emsp;&emsp; - Create password and username <br> 3. Log In <br>&emsp;&emsp; - Enter username and password |
| Variations (Optional) | Users may not have their health card number and can enter this in person if needed. |


| Use Case   | Check ER Capacities |
|------------|----------------------|
| Description | Allow users the ability to check the current state/capacity of nearby ER's |
| Actors     | Patient              |
| Assumptions | - Users have the means to access Mister ED (WiFi, computer) <br> - Users already have an account with Mister ED |
| Steps      | 1. Search for Mister ED in the browser <br> 2. Log In <br>&emsp;&emsp; - Enter username and password <br> 3. Navigate to "see ER capacity" page. <br>&emsp;&emsp; - Enter your location <br>&emsp;&emsp; - Enter desired radius <br> 4. Click on the displayed nearby ERs to see the capacity. |


| Use Case   | Complete Virtual Triage |
|------------|----------------------|
| Description | Patients are prompted to answer questions
regarding symptoms to determine best next steps |
| Actors     | Patient              |
| Assumptions | - Users have the means to access Mister ED (WiFi, computer) <br> - Users already have an account with Mister ED |
| Steps      | 1. Search for Mister ED in the browser <br> 2. Log In <br>&emsp;&emsp; - Enter username and password <br> 3. Select virtual triage <br> 4. Answer questions about symptoms. <br> 5. IF result is severe THEN <br>&emsp;&emsp;5.1 Go to the emergency department <br> ELSE <br>&emsp;&emsp;5.2 Go to a primary care clinic within 24 hours <br>&emsp;&emsp;5.3. Schedule an appointment with a health care provider <br>&emsp;&emsp;5.4. Try home treatment, or over-the-counter medication <br>&emsp;&emsp;5.5. Other |
| Non - Functional (Optional) | Scalability: Support 2,600 visits [1] <br> Performance: Must provide a 3-second or less response time <br> Reliability: Function must perform without failure in 90 percent of use cases during a month <br> Availability: Function should be available 100 percent of the time during the month <br> Security: Must comply with PIPEDA and PIPA, or province equivalent act |
| Issues | How is the virtual triage conducted (ex. purely AI or nurse-driven)? <br> How does the patient proceed to the ED, and how they processed? |


[1] K. Ho et al.,“Health system use and outcomes of urgently triaged callers to a nurse-managed
telephone service for provincial health information after initiation of supplemental virtual physician
assessment: a descriptive study,” cmajOPEN, vol. 11, no. 3, pp. 459-465, May 2023. Accessed:
Sept. 15, 2024. Doi:10.9778. [Online]. Available: https://www.cmajopen.ca/content/11/3/E459


| Use Case   | Enter Queue or see Alternative Health Solutions |
|------------|----------------------|
| Description | After completing the Virtual Triage users can enter a waiting queue to be seen at the ER or view alternative solutions offered by the Virtual Triage if it is deemed not necessary to go to the ED  |
| Actors     | Patient              |
| Assumptions | - Users have the means to access Mister ED (WiFi, computer) <br> - Users have an account with Mister ED <br> - Users have completed the virtual triage|
| Steps      | 1. Search for Mister ED in the browser <br> 2. Sign Up <br>3. IF the results of the triage say to go to the ER THEN <br>&emsp;&emsp; 3.1 Enter Queue button will appear and users can click it<br> ELSE <br>&emsp;&emsp; 3.2 Users can click the view alternatives button that is produced based on triage results. |
| Issues | Will users be able to see alternatives even if they should go to the ER? |


| Use Case   | Check Queue Status |
|------------|----------------------|
| Description | Users can check if it is time for them to go to the ER  |
| Actors     | Patient              |
| Assumptions | - Users completed the Virtual Triage and entered the waiting queue.|
| Steps      | 1. Search for Mister ED in the browser <br> 2. Sign Up <br>3. Click "Check Queue Status" button. <br>PARALLEL<br> Wait for notification that user is next in queue.|
| Non - Functional (Optional) | The Queue status must be real-time and updated immediately after any change has been made.| 
| Issues | Will users have the option to leave the queue?|




# Nurse Use Case

![image](https://github.com/user-attachments/assets/60b6e042-9924-409a-9751-c3d0c27933c8)

| Use Case | Conduct_Virtual_Triage |
|--|--|
| Description | Nurse assesses patients online |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions |
| Steps | 1. Nurse navigates to virtual triage queue <br> 2. Nurse selects a patient <br> 3. Nurse reviews patient's submitted information and medical history <br> 4. Nurse asks any additional questions via chat <br> 5. Nurse determines severity and notifies patient of next steps <br> 6. Nurse marks triage as complete |
| Variations | #5. Nurse may mark triage as incomplete if patient needs to be triaged in person |
| Non - Functional | System must display patient information for nurse within 2 seconds |
| Issues | What happens if patient becomes unresponsive in the chat? |

| Use Case Extension | Add_Notes_In_Patient_Record extends Conduct_Virtual_Triage and Conduct_In_Person_Triage|
|--|--|
| Change| Nurse logs notes about a patient's condition and any additional observations |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions <br> Nurse has conducted patient's virtual triage |
| Steps | 1. Nurse navigates to patient's record in the system <br> 2. Nurse selects "Add note" button" <br> 3. Nurse enters observations <br> 4. Nurse selects "Save note" |
| Non - Functional | Notes can be added for both virtual and in person triages |
| Issues | Will there be a format to follow so notes are more standardized? |

| Use Case | Update_ED_availability |
|--|--|
| Description | Nurse updates the ED's current load |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Nurse has access to current ED availability |
| Steps | 1. Nurse navigates to ED availability page <br> 2. Nurse updates load information such as number of patients waiting and expected wait times <br> 3. System reflects these updates in real time |
| Non - Functional | System must display updated information across all connected devices within 30 seconds |
| Issues | Does nurse notify patients of when to come in or is this automated? |

| Use Case Extension | Conduct_In_Person_Triage extends Conduct_Virtual_Triage |
|--|--|
| Change | Nurse assesses patients who were advised to be triaged in person |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions <br> Nurse conducted virtual triage and determined patient should be triaged in person <br> Patient has arrived at ED |
| Steps | 1. Nurse finds patient's record in the system <br> 2. Nurse assesses patient <br> 3. Nurse determines severity and notifies patient of next steps <br> 4. Nurse marks triage as complete |


| Use Case | Provide_Instructions_To_Patient |
|--|--|
| Description | Nurse notifies patient of appropriate course of action after triage |
| Actors | Nurse |
| Assumptions | Nurse can access Mister Ed and is logged in <br> Patient has registered online and answered preliminary questions <br> Nurse has conducted patient's virtual triage |
| Steps | 1. Nurse determines course of action for patient <br> 2. Nurse notifies patient of the instructions <br> 3. Nurse records instructions to patient's record |


# ~~System Administrator Use Case~~
## Note: SYSTEM ADMINISTRATOR HAS BEEN REMOVED DUE TO TIME CONSTRAINTS
![image](https://github.com/user-attachments/assets/e53bb41a-9063-43e4-9153-a167b3ddc2d4)

| Use Case   | Manage_Users |
|------------|----------------------|
| Description | System administrators can manage a user's information in the system. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is credentialed <br> System admin has permissions to access users <br> <br> System admin has permissions to modify user's content <br> System admin is logged in |
| Steps      | 1. Admin is informed of user(s) that need to be managed <br> 2. Admin searches for user(s) to be managed in the system <br> 3. Admin modifies user's content <br> 4. Admin notifies their team that the task is complete |
| Non-Functional | **Security:** Must comply with PIPEDA and PIPA, or province equivalent act <br> **Reliability:** System regularly performs data backup of sensitive user information |
| Issues | How is the admin informed about the necessary modifications, and how do they inform their team that it's completed ? <br> What content can be modified? <br> How are permissions determined? |

 Use Case   | Manage_Content |
|------------|----------------------|
| Description | System administrators can add/edit/remove content in the system. Content includes users and their account, computers, networks, etc. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is credentialed <br> System admin has permissions to modify content <br> System admin is logged in |
| Steps      | 1. Navigate to content to be modified in the system <br> 2. Configure the content |
| Non-Functional | **Security:** Must comply with PIPEDA and PIPA, or province equivalent act |
| Issues | What content can be modified? <br> How are permissions determined? |

| Use Case   | Run_System_Diagnostics |
|------------|----------------------|
| Description | System administrators routinely runs a system diagnostic as a preventative measure, and recognize errors faults. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is logged in |
| Steps      | 1. Admin runs system diagnoses <br> 2. IF an issue is found THEN <br>&emsp;&emsp; 2.1 Admin addresses the issue |
| Variation | **2.1** The administrator may directly fix the issue, **or** open a ticket |
| Issue | How often should an administrator run a diagnostic, and can it be automated? <br> Are there guidelines the diagnoses needs to adhere to? |

| Use Case   | View_Metrics |
|------------|----------------------|
| Description | System administrators can display, track, and analyze key performance indicators (KPI) and make data-informed decisions. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is logged in |
| Steps      | 1. Admin is responsible for monitoring the key performance indicators <br> 2. Admin clicks on Analytics Dashboard <br> 3. Admin views the key performance indicators and metrics <br> 4. IF a KPI is underperforming THEN <br>&emsp;&emsp; 4.1 Admin runs a diagnostic <br>&emsp;&emsp; 4.2 Admin addresses the issue |
| Variation | **4.2** The administrator may directly fix the issue, **or** open a ticket |
| Issues | How is the analytics displayed? <br> Is the KPI performance due to third-party application, and is there a way to distinguish? <br> How is the issue resolved? <br> How are issues prioritized? |

| Use Case   | Open_A_Ticket |
|------------|----------------------|
| Description | System administrators may open a ticket to document an issue they encountered using the system, and for a Software Engineer to address appropriately. |
| Actors     | System Administrators (primary). <br> Software Engineer <br> Mister Ed. |
| Assumptions | System admin is logged in <br> The issue encountered is not currently open |
| Steps      | 1. Admin navigates to open a new ticket <br> 2. Admin describes the exact steps to recreate the issue, including environment <br> 3. Admin submits the ticket <br> 4. Software Engineer recreates issue <br> 5. Software Engineer fixes issue |
| Issue | How does someone know that the issue has not been previously reported? |


| Use Case   | Login |
|------------|----------------------|
| Description | The system administrator can securely log in to their Mister Ed account to complete some of their work tasks. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | The system administrator can log in successfully  |
| Steps      | 1. The admin selects the login button <br> 2. The admin passes their credentials <br> 3. The system processes their credentials <br> 4. On successful attempt, the admin is logged into their account |
| Non-Functional | **Security:** The user should not log in with incorrect credentials <br> **Security:** Sensitive data is encrypted <br> **Usability:** There is feedback to inform users that they logged in successfully <br> **Reliability:** |
| Issue | Do admins create their own account, or is it provided for them? <br> Will there be an admin facing login page with additional measures? |

| Use Case   | Logout |
|------------|----------------------|
| Description | The system administrator can log out of their Mister Ed account after finishing their work. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | User is logged in |
| Steps      | 1. The user clicks the logout button <br> 2. The user is prompted to confirm that they want to log out <br> 3. The user logs out  |
| Issue | Is the information from a session stored in a cookie? Should it be? |

| Use Case  | Multi-Factor Authentication |
|------------|----------------------|
| Description | When accessing certain content in the system, the administrator is prompted to authenticate their account to prevent improper use. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | Admin has the necessary tools to authenticate their account |
| Steps      | 1. Admin is accessing certain content in the system <br> 2. Admin is prompted to complete the remaining steps of the multi-factor authentication, the first being logged in |
| Variations | **#1** The admin is logging into their account, **or** they are managing a user, **or** they are modifying system settings |
| Issue | What types of multi-factor authentication is being used? |

| Use Case Extension  | Invalid_Credentials **extends** Login |
|------------|----------------------|
| Description | Deals with the assumption that the system administrator logs into the Mister Ed system successfully. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin entered incorrect credentials |
| Steps      | 3.1 **IF** the user inputs incorrect credentials **THEN** the user cannot log into the account |
| Issue | How many tries does the user get? <br> Are they told which of the fields are incorrect (passkey, or username, etc.)? <br> In the case that the user doesn't remember one or all of the fields, how is that resolved? |
