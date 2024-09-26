![image](https://github.com/user-attachments/assets/42da11d4-bb03-4691-9610-07122289f1df)

| Use Case   | Manage_Users |
|------------|----------------------|
| Description | System administrators can manage a user's information in the system. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is credentialed <br> System admin has permissions to access users <br> <br> System admin has permissions to modify user's content <br> System admin is logged in |
| Steps      | 1. Admin is informed of user(s) that need to be managed <br> 2. Admin searches for user(s) to be managed in the system <br> 3. Admin modifies user's content <br> 4. Admin notifies their team that the task is complete |
| Issues | How is the admin informed about the necessary modifications, and how do they inform their team that it's completed ? <br> What content can be modified? <br> How are permissions determined? |

 Use Case   | Manage_Content |
|------------|----------------------|
| Description | System administrators can add/edit/remove content in the system. Content includes users and their account, computers, networks, etc. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is credentialed <br> System admin has permissions to modify content <br> System admin is logged in |
| Steps      | 1. Navigate to content to be modified in the system <br> 2. Configure the content |
| Issues | What content can be modified? <br> How are permissions determined? |

| Use Case   | View_Metrics |
|------------|----------------------|
| Description | System administrators can display, track, and analyze key performance indicators (KPI) and make data-informed decisions. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is logged in |
| Steps      | 1. Admin is responsible for monitoring the key performance indicators <br> 2. Admin clicks on Analytics Dashboard <br> 3. Admin views the key performance indicators and metrics <br> 4. IF a KPI is underperforming THEN <br>&emsp;&emsp; 4.1 Admin runs a diagnostic <br>&emsp;&emsp; 4.2 Admin addresses the issue |
| Variation | <b>4.2</b> The administrator may directly fix the issue, <b>or</b> open a ticket |
| Issues | How is the analytics displayed? <br> Is the KPI performance due to third-party application, and is there a way to distinguish? <br> How is the issue resolved? <br> How are issues prioritized? |

| Use Case   | Run_System_Diagnostics |
|------------|----------------------|
| Description | System administrators routinely runs a system diagnostic as a preventative measure, and recognize errors faults. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is logged in |
| Steps      | 1. Admin runs system diagnoses <br> 2. IF an issue is found THEN <br>&emsp;&emsp; 2.1 Admin addresses the issue |
| Variation | <b>2.1</b> The administrator may directly fix the issue, <b>or</b> open a ticket |
| Issue | How often should an administrator run a diagnostic, and can it be automated? <br> Are there guidelines the diagnoses needs to adhere to? |

| Use Case   | Open_A_Ticket |
|------------|----------------------|
| Description | System administrators may open a ticket to document an issue they encountered using the system, and for a Software Engineer to address appropriately. |
| Actors     | System Administrators (primary). <br> Software Engineer <br> Mister Ed. |
| Assumptions | System admin is logged in <br> The issue encountered is not currently open |
| Steps      | 1. Admin navigates to open a new ticket <br> 2. Admin describes the exact steps to recreate the issue, including environment <br> 3. Admin submits the ticket <br> 4. Software Engineer recreates issue <br> 5. Software Engineer fixes issue |
| Issue | How does someone know that the issue has not been previously reported? |