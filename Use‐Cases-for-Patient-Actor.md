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



![image](https://github.com/user-attachments/assets/22e8be29-3554-4d99-98b5-e712f70a1d3e)

