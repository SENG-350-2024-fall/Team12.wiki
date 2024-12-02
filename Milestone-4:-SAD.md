# Mister Ed
### SENG 350 Team 12
### Software Architecture Document (SAD)
#### Content Owners: Mateya Berezowsky, Ryan Strange, Josephine Awor, Nahir Veizaga

***

## 1.0 Documentation Roadmap

### 1.1 Scope and summary  
This wiki describes the architecture of the MisterED application, which is part of SENG 350 lab project. MisterED is a medical services application that keeps track of ER capacities, remotely filters patients interested in coming to the ER, and organizes patient information and post-visit notes.

### 1.2 How the Document is Organized  
_**Documentation Roadmap and Overview:**_ Serves as the software architecture document’s introduction and overview. It provides readers with a comprehensive guide on how to read the document, outlining the document’s purpose, structure, and intended audience.

_**Architecture Background:**_ Provides historical context and valuable insights that designed the software architecture document. This section describes how an architectural views came to be, aiming to explain the design choices of a view and convince that the choices made are sound. In particular to the Mister Ed system architecture, it provides the functional and quality attribute requirements.

_**Views and Mapping Between Views:**_ Several architecture views are described, each describing a different structure of the system. There are module views, component & connector (C&C) views, and allocation views. The architecture views are the most important part of the document. The mapping between views specify how elements in one view map to elements in another view for a few selected pairs of views.

_**Directory:**_ Contains a glossary of technical terms and acronyms used in the documentation that may not be familiar to all readers. It also contains a list of referenced materials.

### 1.3 How a View is Documented  
**_Primary Presentation_** is often a visual representation of the views. They include the primary elements and relationships among them that come into play during normal and ‘happy-path’ operation. In the case that the primary presentation uses a graphical notation, a key is accompanied to explain its symbology.

**_Element Catalog_** includes sufficient explanations of the elements and relations in an associated primary presentation. The description of the element’s behaviour and related interfaces can also be included. In the case a primary presentation omits elements or relations, the element catalog is where they are explained.

**_Context Diagram_** depicts the relationship between the system and its environment.

**_Variability Guide_** documents the variation points of the architecture. They include the options (ie. module views have various versions or parameterizations) and their respective binding time (ie. at build time, or at runtime).

**_Glossary_** is the collection of terms and their description used in the architecture document.

**_Other information_** may include authorship, references for traceability, or any other non-architectural information.

## 2.0 Architecture Background

### 2.1 Problem Definition

Canada has a health system crisis regarding emergency departments. They are overloaded and understaffed leaving patients to wait for long periods of time. 

### 2.2 Purpose

The purpose of MisterEd system is to alleviate the burden on the EDs. It provides users with the opportunity to triage virtually. Upon inspection by a health care staff, the users will be enqueued to the ED and notified if they are up next for an examination from the comfort of their home. Alternatively, if their situation isn't sever, they receive personalized recommendations such as visiting the urgent care clinic, scheduling an appointment with their primary physician, or taking over-the-counter medication.

### 2.3 Scope

This Architecture Documentation Package provides an overview for the Mister Ed system. Particularly, within contains the critical information for the Mister Ed system, aiming to equip analysts and developers with a comprehensive understanding of the Mister Ed’s software architecture. 

### 2.4 System Overview

The Mister Ed system will help address overloaded and overcrowded Emergency Departments (EDs). The system will display the availability and load of an ED and assist patients in determining whether they need to visit based on a "virtual triage." If it is determined that a patient needs to visit an ED, they can wait at home until notified about availability. The system has four primary actors: Nurse, Patient, and ER Physician, each interacting with the system differently to enhance the efficiency of Emergency Departments.

A Patient is expected to create an account and enter details such as their name, location, health card number, etc.—information that can be used to identify and track the patient’s records. The patient will then have the opportunity to see the capacities of nearby EDs by setting their location and radius preferences in their account. The patient will then complete the virtual triage, which will determine if they need to go to the ER. If they do need to go to the ER, they can enter a queue for their desired ER, which they searched for earlier. Once it’s their time to go to the ER (top of the queue), they will be notified.

The Nurse also has unique capabilities within the Mister Ed system. Nurses have their own accounts, which allow them to update the availability of the ED, assess registered patients through virtual triage, and if necessary, conduct an in-person triage. Nurses determine whether a patient needs to visit the ER and can add them to the ER's queue accordingly. If time permits, the system may also support nurses in providing alternative solutions for patients who do not need to visit the ER.

The ER Physician actor has access to their own version of Mister Ed, where they can view the Patient Queue, which lists patients who have completed virtual triage. From here, they can review each patient’s triage information and health history to prepare for their arrival at the ER. Additional features like creating Visit Notes for a patient's visit and providing Follow-Up Instructions will be developed if time allows.

## 3.0 Views

This section contains the software architecture views, their respective elements, and applicable information such as a context diagram or a variability guide. The views included are the Module Views, C&C Views and Allocation View.

### 3.1 Module Views

This sections introduces the module views that the MisterEd system comprises of. The purpose is to follow a modular design to achieve maintainability. In turn it will ensure the architect can support reusability and scalability. 

#### <u> 3.1.1 Uses View </u>
##### Primary Presentation
![image](https://github.com/user-attachments/assets/59b8e24b-4691-43e9-b49a-d5f0c28d93fa)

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

#### <u> 3.1.2 Decomposition View </u>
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

#### <u> 3.1.3 Data Model View </u>
##### Primary Presentation
![image](https://github.com/user-attachments/assets/955bb6c0-c9f5-47eb-89bf-ca3de70df83b)

##### Element Catalog

Users:

- Parent Class for User Types. We store userid, username, password, and user type

Patient:

- Patient User Class. Extends User and adds functionality to submit Triage Forms and view ER Capacities as well as Patient Visit Notes

Doctor:

- Doctor User Class. Extends User and adds functionality to write Patient Visit Notes

Admin:

- Admin User Class. Extends User and allows for pinging MisterED System.

Nurse:

- Nurse User Class. Extends User and adds functionality to view Triage Forms and admit Patients to ER.

Triage Form:

- Form to be filled out and submitted by Patient. We record a Patient associated with the Form, as well as Symptoms, Medical History, and Medication being taking by the Patient.

Patient Visit Notes:

- Form to be filled out by the Doctor treating Patient. We record Doctor's Assessment, and Prescriptions and Recommendations.

ER:

- Emergency Room Class that contains information about ER's in the MisterEd System. We record Location, Max Capacity, and Current Occupancy.

#### <u> 3.2.1 Generalization View </u>
##### Primary Presentation
<p align="center">
  <img src="https://github.com/user-attachments/assets/6489cb8b-4706-45b1-b9b1-7a3392997b5a"><br><br>
  Figure 1. Updated Class Diagram without the Admin class
</p>

##### Element Catalog  
Mister Ed
- Contains the necessary fields and functions the system may need. It composes of the Queue, Capacity, and PatientVisit.

DashboardFactory
- Implements the Factory Pattern for the various dashboards required for the system.

PatientDashboardFactory
- The class responsible for creating the patient's dashboard.

NurseDashboardFactory
- The class responsible for creating the nurse's dashboard.

<<interface>>dashboard
- The interface for all dashboards.

PatientDashboard
- The concrete patient dashboard.

NurseDashboard
- The concrete nurse dashboard.

Queue
- The queue which a patient object may be put in.

Capacity
- Keeps track of the capacity of an emergency department.

PatientVisit
- Any notes regarding a patient's visit to an emergency department is maintained by this class.

Account
- The accounts through that users use to interact with Mister Ed.

Patient
- Inherits from Account Class and contains the necessary fields and functions a patient user may have/need.

Nurse
- Inherits from Account Class and contains the necessary fields and functions a nurse user may have/need.

Doctor
- Inherits from Account Class and contains the necessary fields and functions a doctor user may have/need.

PatientTriageForm
- Implementation of a State Pattern. Information relevant to a patient's triage are maintained by this class.

PatientEDQueue
- Implementation of a State Pattern. Information relevant to a patient's status in a queue for an ED is maintained by this class.

<<interface>>state
- The interface for PatientTriageForm and PatientEDQueue

OutQueue
- The state of being out of a queue.

InQueue
- The state of being in a queue.

FrontQueue
- The state of being at the front of a queue.

### 3.2 C&C Views  
The component-and-connecter views comprise of elements at runtime and their communication vehicles among components.
#### <u> 3.2.1 Client-Server View </u>
##### Primary Presentation
![image](https://github.com/user-attachments/assets/c5fcac9c-62e6-467b-8967-eef1dd423efd)

##### Element Catalog

PatientUI:
- Interface for patients to view ER capacities, submit a triage, and view notes from physician.

NurseUI:
- Interface for nurses to view the queue of submitted triages and admit patients to the ER or not.

PhysicianUI: 
- Interface for physicians to view patients' triage information and add patient visit notes.

UserCredentials: 
- Stores account username, password, and user type.

ERQueue:
- Manages the queue for patients that need to visit the ED.

TriageQueue: 
- Manages the queue for submitted triages to be reviewed by a nurse.

PhysicianNotes:
- Stores notes added by physician when patient visits the ER.

ERData:
- Stores name, location, capacity, and current occupancy of EDs.

##### Context Diagram
This context diagram is a high level representation of how the MisterED system interacts with external actors. 
![image](https://github.com/user-attachments/assets/1b37742a-1ac0-40fe-add9-46c43c3b327c)

#### <u> 3.2.2 Data Flow View </u>
##### Primary Presentation
![Data Flow Diagram](https://github.com/user-attachments/assets/ecaff028-1e18-4e74-929e-01d781ea64bb)

##### Element Catalog

Login Process:
- The Login Process details the run time process of how the system will handle user logins. Involves steps Enter Account Credentials, and Verify Account Authorization.

Triage Process:
- The Triage Process details the run time process of how the system will handle Patients being triaged. Involves steps Answer Questionnaire, Diagnose Patient, Validate Virtual Triage, and Update Patient History.

Queue Process:
- The Queue Process details the run time process of how the system will handle enqueueing Patient Triage Forms. Involves steps Enter Queue, and Notify Patient.

In-Person Triage:
- The In-Person Triage Process details the run time process of how the system will be set up to handle patients being treated by Doctors. Involves steps Check Patient History, and Update Patient History.

### 3.3 Allocation Views
The Allocation View describes the resource distribution of the MisterEd system. Specifically, this section details the deployment view. It shows how the software components are assigned to hardware and/or execution environments in MisterEd.

#### <u> 3.3.1 Deployment View </u>
##### Primary Representation
<p align="center">
  <img src="https://github.com/user-attachments/assets/3a3c9dec-37c2-4ab6-90d2-fab257d753bd" />
</p>

##### Element Catalog

**\<\<device\>\><ins>:User Device</ins>**  
The client devices used to access the web application, including the patients, nurses, doctors, and admins.  

**\<\<device\>\><ins>:Web Server</ins>**  
The MisterEd web server.  

**\<\<execution environment\>\><ins>:Web Application</ins>**  
The MisterEd web application. The microservices are built using Python and the Flask framework. The frontend is built using HTML and CSS.  

**\<\<device\>\><ins>:Database Server</ins>**  
The MisterEd application database server.  

**\<\<execution environment\>\><ins>:RDBMS</ins>**  
The relational database (SQLAlchemy) that stores user accounts (patient, nurse, doctor, and patient), triage forms and triage queue data, and ED and ED queue data.  

**<ins>:User Schema</ins>**  
The table that stores the user account information.  

**<ins>:ED Schema</ins>**  
The table that stores the emergency department information.  

**<ins>:Triage Entry Schema</ins>**  
The table that stores the triage information.

#### <u> 3.3.2 Implementation View </u>
##### Primary Presentation
<p align="center">
  <img src="https://github.com/user-attachments/assets/56432e5a-b590-48b0-a13a-725316ba2a18" />
</p>

##### Element Catalog
**\<\<artifact\>\> app.py**  
This includes all the classes and back-end code required for the Mister Ed system functionality.

**\<\<folder\>\> static**  
This folder contains all the necessary CSS templates that style the front-end.

**\<\<files\>\> allCSSFiles.css**  
This file represents all the CSS stylesheets used for the front-end. A general stylesheet is used when possible, otherwise separate stylesheets are used for the associated template.

**\<\<folder\>\> templates**  
This folder contains all the necessary HTML templates that the Mister Ed system renders.

**\<\<files\>\> allHTMLTemplate.html**  
This file represents all the HTML templates used for the front-end. The pages included in this scope are the: login, registration, patient, nurse, doctor, and admin dashboard, emergency departments, and the triage form.

**\<\<folder\>\> instance**  
This folder creates a single instance of the relational database that the Mister Ed system uses.

**\<\<file\>\> heartbeat_log.txt>>**  
The file containing the heartbeat of the system, used to track the availability of the Mister Ed.

## 4.0 Referenced Materials  
Software Engineering Institute. "Software Architecture Documentation." Carnegie Mellon University. Available: https://wiki.sei.cmu.edu/confluence/display/SAD/Views

L. Bass, P. Clements, R. Kazman. "9.4 Documenting a View." Software Architecture in Practice, Second Edition. Available: https://people.ece.ubc.ca/matei/EECE417/BASS/ch09lev1sec4.html

## 5.0 Glossary and Acronyms
| Term  | Definition |
| ------------- | ------------- |
| Allocation View | A view describing how software components are mapped to hardware and execution environments. |
| Availability Tactic | Strategy that ensures an application is operational. |
| C&C View | Component and Connector View: a view that describes the runtime behavior and interactions of components. |
| Deployment View | A type of allocation view that describes how software components are distributed across physical devices or execution environments. |
| ED | Emergency Department. |
| ER | Emergency Room. |
| Heartbeat | A method to check the availability of a system by sending periodic signals. |
| MisterEd | A medical services application that allows patients to see the load of an ED and undergo a virtual triage to determine if they should go to the ED |
| Module View | A view describing the system's components and their relationships. |
| PatientERQueue | Queue of patients who have been assessed as needing to go to the ED. |
| Ping/Echo | A method to check the availability of a system by sending a signal and waiting for a response. |
| RDBMS | Relational Database Management System. |
| SAD | Software Architecture Document: a document outlining the structure and design of a system. |
| Schema | The structure of a database. |
| TriageQueue | Queue of completed triage forms to be reviewed by a nurse. |
| View | Representation of specific aspects of the software architecture. |
| Virtual Triage | An online assessment to determine the urgency of a patient's condition. |
| Virtual Triage Form | A form filled out by patients to provide symptoms, medical history, and medications being taken. |