1. Establish purpose of the review  
The purpose of the review is to verify the suitability of the SAD for supporting an evaluation.
2. Establish the subject of the review  
The subject of the review is the MisterEd SAD written by Team 12 for Seng 350
3. Build or adapt appropriate question sets 

| Question set name: | Capturing the Analyst stakeholder and concerns  |
| --- | --- |
| Purpose | Use this question set to verify that the architecture documentation supports analysts' needs, ensuring detailed, complete, and clear views (module, C&C, and allocation) that align with their concerns and facilitate informed analysis |
| Stakeholders and concerns: | Analyst |

| # | Questions | 4a. Respondents | 4b. Expected Answers | 4c. Criticality |
| --- | --- | --- | --- | --- |
| 1 | What specific tasks or decisions do you need this architecture to support? | Analysts | Analysts provide detailed responses about tasks (e.g., risk analysis, resource planning). | High |
| 2| Does the module view clearly define the components of the system? Are their responsibilities and dependencies sufficiently described? | Analysts | Each module is clearly defined with descriptions of its purpose and relationships to other modules. Missing or unclear modules should be flagged. | High |
| 3 | Does the C&C view provide sufficient detail on runtime interactions (e.g., data flow, sequence of operations, and API interactions)? Are any interactions unclear or missing? | Analysts | Runtime interactions are detailed and clearly show how the system operates in real time. Missing details or confusing elements should be identified. | High |
| 4 | Does the allocation view describe how the architecture maps to physical or virtual resources (e.g., deployment, hosting, servers)? Is this information sufficient for your analysis? | Analysts | Clear mapping of components to infrastructure, including servers, databases, and services. Missing details are flagged. | High |
| 5 | Are scalability and performance considerations addressed in the SAD (e.g., how the system will handle increased users)? Do you have any concerns about these aspects? | Analysts | Scalability and performance are addressed with clear plans or analysis. Analysts should flag concerns or gaps. | High |
| 6 | Are security concerns (e.g., data protection, authentication) addressed in the documentation? If not, how might this impact your analysis? | Analysts | Security concerns are clearly outlined, with mechanisms for handling vulnerabilities explained. Missing or unclear details should be noted. | High |
| 7 | Does the documentation include diagrams that are easy to understand and adhere to conventions? Are there specific diagrams that need improvement? | Analysts | Diagrams are clear, well-labeled, and follow conventions. Analysts should note confusing or missing diagrams. | Medium |
| 8 | Do you find the documentation sufficient for identifying risks, gaps, or areas for improvement in the architecture? | Analysts | Documentation provides clear information for risk analysis and recommendations. Gaps are noted. | High |
| 9 | Are there any tasks you cannot perform effectively due to missing, unclear, or overly complex details in the SAD? | Analysts | Tasks like risk assessment, decision-making, or planning should not be hindered by the documentation. Missing details are flagged. | High |
| 10 | Do you agree with the prioritization of concerns in the documentation (e.g., security > scalability > performance)? If not, why? | Analysts | Concerns are prioritized logically and align with project goals. Analysts should note issues with prioritization. | Medium |

| Advice |
| --- |
| Pre-review: Provide analysts with a quick walkthrough of the SAD to orient them to the structure and contents. Have analysts review the question set before reviewing the document to know which areas to focus on during the review. 
Review sessions: Use this question set to structure the review. Let analysts take their time to provide thoughtful answers. |



4. Plan the details of the review  
Review process with Team 6 on November 22 in class session.  
Review process with Team 9 on November 28 in lab session.
Plan to give a quick overview of our SAD and the question set then ask for answers to be inputted in a document for analysis afterwards. 
5. Perform the review  
![image](https://github.com/user-attachments/assets/ec9a1a7c-9e6d-4930-9cc8-aba4dd66ac32)

![image](https://github.com/user-attachments/assets/6e625a39-bbca-414b-b7af-8129ccd73978)

6. Analyze and summarize results

Based on the results of the first review we learned: 
- SAD needs more detail generally, and more diagrams would help.

Based on the results of the second review we learned:
- Our C&C sockets were inverted in come cases.
- Our singleton design pattern is not very scalable

Both reviews suggested:
- Label arrows for clarity.
- Give more detail on scalability.

From this we changed:
- C&C sockets
- Module view descriptions