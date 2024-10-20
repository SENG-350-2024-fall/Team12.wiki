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

# Data Flow Diagrams

# Entity Relationship Diagram

# Component Diagram

# Deployment Diagram