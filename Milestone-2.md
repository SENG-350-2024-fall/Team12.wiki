# Contribution Summary

Ryan:
- Collaboration Diagram
- Sequence Diagram
- 2 State Machine Diagrams
- Component Diagram
- Created Incremental Construction Goals
- Implemented ER Capacity Database

# Sequence Diagrams
Sequence Diagram 1: Physician Treats Patient
![image](https://github.com/user-attachments/assets/1702c524-b3ad-4695-8580-d2df277b495d)
Description:
Once Patient's are at the front of the Patient ER Queue, the Physician can access and view that Patient's Triage Info Form, as well as view that Patient's Health History. Once treatment of the Patient has finished, the Physician will use the system to create Patient Visit Notes to record the treatment given during the visit.

# Class Diagram

# Collaboration Diagram

![image](https://github.com/user-attachments/assets/a6e8e692-608a-4b9a-bc91-4a4095a0a0b8)

Description:
The Collaboration Diagram shows how 3 of our primary actors will interact with 4 of the main objects and data structures in our Mister ED System. The three actors are:
1. Patient
2. Nurse
3. Physician/Dr

The 2 main objects are:
1. Patient Triage Info Form (PTI)
2. Patient Visit Notes

The 2 main data structures are:
1. Patient Triage Info Form Queue (PTIQ)
2. Patient ER Queue (PERQ)

There are 4 processes being illustrated in the diagram:
1. Patient Submits PTI and the PTI is enqueued to the PTI Queue
2. Nurse Attempts to view next in line PTI form from the PTI Queue, may enqueue to PERQ if Nurse deems that Patient needs emergency care
3. Patient Views ER Wait Time once admitted to the PERQ
4. Physician views next PTI form from the PERQ to prepare for treating patient, created Patient Visit Notes after treating Patient

# Activity Model

# State Models

State Model 1: Patient Visit Notes
![image](https://github.com/user-attachments/assets/b9daa2de-00a6-46ea-bf14-83e9c2e85ea4)
Description:
This State Model illustrates the different states that a Patient Visit Note object will go through in our Mister ED System.
1. Initially the PVN is created and is Incomplete.
2. Once the Dr has filled in form with necessary information, the PVN will be considered Complete.
3. After the Dr submits the PVN, the PVN will undergo a Validation Check. If the form is lacking information in certain fields or missing details it will be returned to the Complete state for re-writing.
4. If the PVN passes the Validation Check, it will be submitted to the Patient Health History Database.

State Model 2: Patient Triage Info Form in PTI Queue
![image](https://github.com/user-attachments/assets/17172921-d314-4e99-a6a9-afc19105a057)
Description:
This State Model illustrates the transition of states for a PTI form in the ER Queue.
1. The PTI is in the Enqueueing state when the system is adding the PTI to the ER Queue, based on time of submission and priority.
2. the PTI is In Queue after it has been successfully added.
3. After all the PTI's in front our our form has been dequeued, our PTI is the in Next state.
4. Once the Dr dequeues our PTI form, it is in the Retrieved state and is viewable by the Dr.
5. After the Dr is done viewing the PTI form and treating the Patient, the Dr submits the form to the Health History DB for record keeping.

# Data Flow Diagrams

# Entity Relationship Diagram

# Component Diagram

# Deployment Diagram