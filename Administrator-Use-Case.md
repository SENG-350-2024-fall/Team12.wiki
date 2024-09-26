![image](https://github.com/user-attachments/assets/42da11d4-bb03-4691-9610-07122289f1df)

| Use Case   | Manage_Content |
|------------|----------------------|
| Description | System administrators can add/edit/remove content in the system. Content includes users and their account, computers, databases, etc. |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is credentialed <br> System admin has permissions to modify content <br> System admin is logged in |
| Steps      | 1. Navigate to content to be modified in the system <br> 2. Select the functionality add/edit/remove <br> 3. Configure the content |
| Issues |  |

| Use Case   | View_Metrics |
|------------|----------------------|
| Description | System administrators can display, track, and analyze key performance indicators (KPI). |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is logged in |
| Steps      | 1. Click on Analytics Dashboard <br> 2. View the key performance indicators and metrics <br> 3. IF a KPI is underperforming THEN <br>&emsp;&emsp; 3.1 Run a diagnostic <br>&emsp;&emsp; 3.2 Address the issue |
| Variation | <b>3.2</b> The administrator may directly fix the issue, <b>or</b> open a ticket |
| Issues | Is the KPI performance due to third-party applications? Is there a way to distinguish? <br> How is the issue resolved? <br> How are issues prioritized? |

| Use Case   | Run_System_Diagnostics |
|------------|----------------------|
| Description | System administrators may run system diagnostics  |
| Actors     | System Administrators (primary) <br> Mister Ed |
| Assumptions | System admin is logged in |
| Steps      | 1. Find the user to manage <br> 2. Select the user upon finding <br> 3. Configure the user  <br>&emsp;&emsp; 3.1 Address the issue |
| Issue | What functionalities is the system maintaining? |

| Use Case   | Open_A_Ticket |
|------------|----------------------|
| Description | System administrators may open a ticket to document an issue they encountered using the system.  |
| Actors     | System Administrators (primary). <br> Mister Ed. |
| Assumptions | System admin is logged in <br> The issue encountered is not currently open |
| Steps      | 1. Navigate to open a new ticket <br> 2. Write exact steps to recreate the issue, including environment <br> 3. Submit the ticket |
| Issue | How does someone know that the issue has not been previously reported? |