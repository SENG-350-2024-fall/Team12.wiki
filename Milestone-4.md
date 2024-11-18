# Mister Ed
### SENG 350 Team 12
### Software Architecture Document (SAD)
**_Content Owner: NAMES_**

***

## Documentation Roadmap

## Architecture Background

## Views
### Module Views

#### Top Level Module Uses View
##### Primary Presentation
![image](https://github.com/user-attachments/assets/f2cef183-6934-4b1c-a094-a2799ac89283)

##### Element Catalog

MisterED App:

- The MisterEd System Contains several Modules that work together to provide Patients with the opportunity to submit Virtual Triage Forms to be assessed by Nurses. Nurses may then admit Patients to an ER Queue where Doctors can view their Triage Forms in preparation for treatment.

Consumer Website:

- The point of interaction for Users such as Patients, Nurses and Doctors.

Triage Service:

- Provides Patients the ability to submit Virtual Triage Forms for triaging.

ER Availability Service:

- Provides Patients the ability to check capacities and wait times for ER's.

Post Appointment Service:

- Provides Patients the ability to view Patient Visit Notes provided by Doctors post ER visit.

Util:

- Contains two of the Availability Tactics implemented by the MisterEd System: Heartbeat and Ping/Echo.

Flask:

- Python Framework for Web Apps

sqlDB:

- Database for User Information.

#### MisterEd Decomposition View
##### Primary Presentation
![image](https://github.com/user-attachments/assets/96f02c7f-6626-4cf6-a2e7-de3dc53bf489)


##### Element Catalog

MisterEd App:

- The MisterEd System Contains several Modules that work together to provide Patients with the opportunity to submit Virtual Triage Forms to be assessed by Nurses. Nurses may then admit Patients to an ER Queue where Doctors can view their Triage Forms in preparation for treatment.

Queue:

- The Queue Module consists of two queues: TriageQueue and PatientER Queue. These Queues are necessary for the MisterEd System to properly organize incoming Patients.

TriageQueue:

- The TriageQueue is used to queue completed Patient Triage Forms, so that they may be accessed by Nurses.

PatientERQueue:

- The PatientERQueue is used to queue Patient Triage Forms that have been assessed by Nurses and determined to qualify to emergency treatment. The PatientERQueue is also used to determine wait times for Patients that are waiting for ER Treatment.

MisterED:

- MisterED is the Web Interface presented to Users. It contains the Users, TriageForms, and ERManagament modules.

Users:

- The Users module contains the four main actors of the MisterED System: Patients, Nurses, Doctors, and Admins. The System presents different functionalities to the four different Users based on use cases.

TriageForm:

- The TriageForm module contains the information of the Reviewer and Creator of each form for traceability within the MisterEd System.

ERManagement:

- The ERManagement module consists of the Notes and ERavailability submodules.

Notes:

- This submodule contains the Patient Visit Notes that Doctors will provide for Patients post ER Visit

ERavailability:

- This submodule contains the functionality for Patients to view ER waiting times, capacity, and locations.

![image](https://github.com/user-attachments/assets/e33dd123-35a5-4f1f-a873-0340f652b5a8)



### C&C View

### Allocation View

## Referenced Materials

## Glossary and Acronyms
