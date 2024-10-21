# Contribution Summary

Ryan:
- Collaboration Diagram
- Sequence Diagram
- 2 State Machine Diagrams
- Component Diagram
- Created Incremental Construction Goals
- Implemented ER Capacity Database

Josephine:
- Class Diagram
- Data Flow Diagram
- Admin Sequence Diagram
- 2 Admin State Diagram
- Deployment Diagram
- Navigation Bar
- Emergency Department Table

Mateya:
- 2 sequence diagram
- State machine diagram
- Activity diagram
- Component diagram
- login, register, and home page plus user database

Nahir:
- Sequence Diagram
- State Machine Diagram
- Entity Relationship Diagram
- Check if ED is at capacity
- Update current load of EDs

# Sequence Diagrams
## Sequence Diagram 1: Physician Treats Patient
![image](https://github.com/user-attachments/assets/1702c524-b3ad-4695-8580-d2df277b495d)

Description:
Once Patient's are at the front of the Patient ER Queue, the Physician can access and view that Patient's Triage Info Form, as well as view that Patient's Health History. Once treatment of the Patient has finished, the Physician will use the system to create Patient Visit Notes to record the treatment given during the visit.

## Sequence Diagram 2: Admin Configures an Account / Content
![SENG350_Admin_SequenceDiagram](https://github.com/user-attachments/assets/77c97423-3d85-4378-82b2-54a363619593)

Description:
This sequence diagram generalizes the process an admin takes to search for a particular user. Once a query is successfully made to the database of users, the admin is able to modify the account content, only if permitted. Changes are updated to the database, and the session is closed.

## Sequence Diagram 3: Patient goes to the ER
![image](https://github.com/user-attachments/assets/91c81d5c-d079-438f-b20a-316a848544e2)

Description:
This sequence diagram is from the patient actor's perspective and depicts the sequence flow of a patient who needs to go to the ER. First, a patient logs in and completes the triage form, which can be accessed through the MisterED program. The nurse then interacts with MisterED by viewing the submitted triage forms. The nurse adds the patient to the queue, where the patient waits until a physician is ready to treat them. The physician then accesses the patient and removes them from the queue. The physician can also provide notes for the patient in their associated MisterED account. Finally, the patient can view the notes and log out.

## Sequence Diagram 4 : Patient completes the triage and does not go to ER
![image](https://github.com/user-attachments/assets/5911ffa8-4155-470a-8f55-159723d224cb)

Description:
This sequence diagram is also from the perspective of a patient actor using MisterED. However, the patient is not required to go to the ER because, after a nurse evaluates the triage form, the nurse decides it is not necessary for a patient to come to the ER and provides alternative solutions. The sequence starts with a patient logging into MisterED and then completing the triage. The nurse evaluates the triage and then provides alternative solutions. The patient then has an opportunity to read these solutions and log out. This diagram shows the sequence of events that occur when a patient does not need to go to the ER.

## Sequence Diagram 5 : Nurse assesses Patient
![image](https://github.com/user-attachments/assets/f052b69d-d685-471c-946d-a6b48c38d2e7)

Description:
This sequence diagram shows the process of a Nurse interacting with the MisterED system to manage and assess patients in the virtual triage queue. The Nurse first logs into the system and views the patient queue, which is retrieved from the Queue database. After selecting a patient, the system retrieves the patient's triage information and the Nurse provides a recommendation. The system then updates the patient's status and the queue.

# Class Diagram
![ClassDiagram](https://github.com/user-attachments/assets/5f716a1b-6124-43ba-bffe-8de954f392fb)

Description:
This class diagram represents a system to manage virtual triages, emergency department occupancy, and patient information. It includes four roles: patients, nurses, doctors, and administrators. The central component, Mister Ed, handles user accounts and their interactions with the applications functions, such as queuing or checking the queue of the virtual triage or an emergency department, conducting a virtual triage, and accessing patient notes.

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
![image](https://github.com/user-attachments/assets/13fbe2ec-ea64-4212-833b-8f7c968dbb63)

Description:
This activity diagram depicts the use and flow of MisterED interacting with different actors. Each actor has their own swim lane, showing how different actions switch between different lanes. Initially, a patient logs into MisterED and checks the capacities of nearby ERs. Then the patient completes a triage for the associated ER. An event then transitions to the nurse lane, where the nurse evaluates the triage. Two options are now available. Either the nurse will add the patient to the ER queue or provide the patient with alternative solutions. The flow transitions back to the patient lane, where the patient can either go to the ER or view the solutions, and the flow ends. If the patient is coming to the ER, they would have been added to the queue by the nurse. The next lane is the physician's lane. The physician pops the next patient off the queue and treats them. This can also include adding notes to the patient's MisterED account. Finally, the flow enters the admin lane, where the admin can ensure there are no support tickets or other issues, and they make sure the ER is running smoothly.


# State Models

## State Model 1: Patient Visit Notes
![image](https://github.com/user-attachments/assets/b9daa2de-00a6-46ea-bf14-83e9c2e85ea4)

Description:
This State Model illustrates the different states that a Patient Visit Note object will go through in our Mister ED System.
1. Initially the PVN is created and is Incomplete.
2. Once the Dr has filled in form with necessary information, the PVN will be considered Complete.
3. After the Dr submits the PVN, the PVN will undergo a Validation Check. If the form is lacking information in certain fields or missing details it will be returned to the Complete state for re-writing.
4. If the PVN passes the Validation Check, it will be submitted to the Patient Health History Database.

## State Model 2: Patient Triage Info Form in PTI Queue
![image](https://github.com/user-attachments/assets/17172921-d314-4e99-a6a9-afc19105a057)

Description:
This State Model illustrates the transition of states for a PTI form in the ER Queue.
1. The PTI is in the Enqueueing state when the system is adding the PTI to the ER Queue, based on time of submission and priority.
2. the PTI is In Queue after it has been successfully added.
3. After all the PTI's in front our our form has been dequeued, our PTI is the in Next state.
4. Once the Dr dequeues our PTI form, it is in the Retrieved state and is viewable by the Dr.
5. After the Dr is done viewing the PTI form and treating the Patient, the Dr submits the form to the Health History DB for record keeping.

## State Model 3: Admin Ticket / Issue
![AdminTicketStateDiagram](https://github.com/user-attachments/assets/60bf591c-1291-4b43-a580-3a9892943b5b)

Description:
The ticket / issue state diagram shows the 6 states of a ticket / issue. It is first opened and goes through the process of being in progress, pending, confirming, resolving before either being closed or re-opened (in-progress). It also has the option of being opened and immediately closed in the case it’s not a valid ticket / issue.

## State Model 4: Content / Account Configuration <br>
![AdminContentStateDiagram (1)](https://github.com/user-attachments/assets/823e62ad-64e9-40c6-b22e-d6c6bcaafccf)

Description:
The content / account state diagram shows the four states of a modifiable content that the admin or general user can configure. It is first opened for modification, previewed, confirmed, and then saved. Between the preview and confirmed states, it can go back to being modified.

## State Model 5:
![image](https://github.com/user-attachments/assets/ef1233ab-1f43-49ae-92e5-ca14571c042b)

Description:
This state machine diagram depicts the different states a triage goes through when a patient uses MisterED.
The first state is the incomplete state of the triage. This state occurs when a patient logs in but hasn't selected an ER or filled out a form before. The state of the triage form transitions to complete after the patient finishes filling it out. The complete state can transition back to incomplete if there is an error with the form or if, for some reason, the form fails to submit.
The next state of the triage is pending. The pending state occurs when a nurse is reviewing the triage forms. Because many patients are completing forms, there is a queue, and the forms are not evaluated immediately.
The pending state transitions to the result state once the nurse has determined the result. Once the results are final, the triage is finished, and it can exit the state machine. Alternatively, the patient can log out or fill out another form, transitioning back to the incomplete state of the triage.

## State Model 6: Queue Entry
![image](https://github.com/user-attachments/assets/0290260a-e82b-4a35-a368-359b91016557)

Description:
This state machine shows the states of a Patient's status in the MisterED queue. The process begins with the Nurse adding a Patient to the queue, transitioning into the NewEntry state. The Patient is then assigned a position in the queue and moves into the InQueue state, where their position is updated until they reach the top of the queue and are Notified. When the patient arrives at the ER, the status becomes Complete. If the Patient fails to arrive, the status changes to Cancelled.

# Data Flow Diagrams
![Data Flow Diagram](https://github.com/user-attachments/assets/ecaff028-1e18-4e74-929e-01d781ea64bb)

Description:
The data flow diagram illustrates how the data of the patient, nurse, and doctor interact with the Mister Ed system in tandem. Specifically, it follows the flow of data from the point of view of a patient who needs to go to the emergency department. This way, the entirety of the data flow of a patient is demonstrated.

# Entity Relationship Diagram
![image](https://github.com/user-attachments/assets/8ff7dec7-8012-47e5-b74d-ef7b53001c54)

Description: 
This Entity Relationship Diagram represents the structure of the MisterED system, showing the relationships between different entities. The Patient entity stores patients' personal details, medical history and a unique PatientID. Each ED stores information about its current load and has an associated Queue. Patients can enter the Queue of a certain ED, which tracks their position. Nurses work at these EDs, conducting the Triage for Patients and providing a recommendation, with this data linked to the PatientID and stored under a unique TriageID. Physicians of the ED access the Triage information to provide treatment. SupportTickets are linked to both a Patient, who opened the support ticket, and an Administrator, who handles the support ticket and updates its status.

# Component Diagram

![image](https://github.com/user-attachments/assets/3dc52e3b-a8d1-4124-9af5-6b2eccb6ec6d)

Description:
Our Mister ED System will have seven main Components that will interact to form the system. Many of the Components have subcomponents. 

UI: Here we will have our Login/Register Component which will work together with the Account Credentials subcomponent of the UserDatabase to create verify valid logins and will be used to create a User Session. This user session interacts with the 4 other subcomponents within UI to provide our main functionality to Patient Users.

The Triage component relies on a valid User Session and is relied upon by the Triage Queue component.

The Nurse Evaluation component relies on the NextTriage interface supplied by the Triage Queue component, and the ER Admissions subcomponent within ER Queue is accessed and used by the ER Queue component. 

The ER Queue component is vital as it allows for the functionality of the Notifications, View ER Capacities, and View Queue subcomponents within UI.

the ER component also accesses the ER Queue and provides the Visit Notes interface that provides functionality to the Notes subcomponent of the UI.


# Deployment Diagram
![DeploymentDiagram](https://github.com/user-attachments/assets/1e5ed602-bfd8-4ae8-9a2a-329da66a1c7f)

Description:
The above diagram contains the devices and environments required for the Mister ED system to operate.

Devices:
- Client Devices - the device that all users use to access the web application including PC’s and mobile phones
- Application Server - the application server is the execution environment of the application, and it is controlled primarily by FLASK_ENV

Components:
- Triage Queue - queue that maintains the patient's position for a virtual triage
- Triage - a form that allows the patient to communicate their symptoms with the nurse conducting the triage
- Nurse Evaluation - the steps given to the patient after finishing the triage
- ED Queue - a queue that updates the capacity of emergency departments and allows patients to enqueue and dequeue

Artifacts:
- Web Application - the web application stack uses HTML, CSS, and Flask.
