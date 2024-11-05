# Updated System Description
The Mister Ed system will help address overloaded and overcrowded Emergency Departments (EDs). The system will display the availability and load of an ED and assist patients in determining whether they need to visit based on a "virtual triage." If it is determined that a patient needs to visit an ED, they can wait at home until notified about availability. The system has four primary actors: Nurse, Patient, System Administrator, and ER Physician, each interacting with the system differently to enhance the efficiency of Emergency Departments.

A Patient is expected to create an account and enter details such as their name, location, health card number, etc.—information that can be used to identify and track the patient’s records. The patient will then have the opportunity to see the capacities of nearby EDs by setting their location and radius preferences in their account. The patient will then complete the virtual triage, which will determine if they need to go to the ER. If they do need to go to the ER, they can enter a queue for their desired ER, which they searched for earlier. Once it’s their time to go to the ER (top of the queue), they will be notified.

The Nurse also has unique capabilities within the Mister Ed system. Nurses have their own accounts, which allow them to update the availability of the ED, assess registered patients through virtual triage, and if necessary, conduct an in-person triage. Nurses determine whether a patient needs to visit the ER and can add them to the ER's queue accordingly. If time permits, the system may also support nurses in providing alternative solutions for patients who do not need to visit the ER.

The Administrator uses Mister Ed to coordinate and communicate with healthcare providers to ensure patients receive the highest quality of care and service. Administrators are responsible for managing patient health information and visit history, modifying content, monitoring key performance indicators, troubleshooting system issues, and addressing or opening support tickets.

The ER Physician actor has access to their own version of Mister Ed, where they can view the Patient Queue, which lists patients who have completed virtual triage. From here, they can review each patient’s triage information and health history to prepare for their arrival at the ER. Additional features like creating Visit Notes for a patient's visit and providing Follow-Up Instructions will be developed if time allows.

# Contribution Summary
Ryan:
 - Implemented transactions and rollback availability tactics for user databases
 - updated Incremental Construction goals

Nahir:
 - Updated System Description
 - Added ping/echo and heartbeat availability tactics

Josephine:
 - Design Patterns
 - Patient Triage Form
 - Updated Class Diagram

# Design Patterns
## State Pattern
The states and their corresponding behaviours can be modelled using conditional statements (if or switch). However, the code becomes difficult to maintain and bloated if more states and state-dependent behaviours are added to an object. To resolve this problem, the State pattern creates new classes for all possible states of an object and their state-specific behaviours.
In our design, we will use the State pattern twice. We will use it for the Patient Triage Form and the Patient ED Queue because they are objects that will be queued. They share the same three states: OutQueue, InQueue, and FrontQueue. Respectively, these states observed when the objects are out of a queue, when they are in a queue, and when they are at the front of the queue.

The Patient Triage Form state-specific behaviours are: Submit, to transition between OutQueue and InQueue; GetStatus, to return the current queue position and transition between InQueue and FrontQueue; Notify, to relay triage result and transition between InQueue to OutQueue.

The Patient ED Queue state-specific behaviours are: EnterQueue, to transition between OutQueue and InQueue; LeaveQueue to transition between InQueue to OutQueue or FrontQueue to OutQueue; GetStatus, to return current queue position and transition between InQueue and FrontQueue; Notify, to inform patient they’re in front of the queue.

<p align="center">
  <img src="https://github.com/user-attachments/assets/54b6e882-cdee-4d06-bc02-cf95709926a8"><br><br>
  Figure 1. State Pattern for the Patient Triage Form
</p>

<p align="center">
  <br><br><img src="https://github.com/user-attachments/assets/fffeea50-af87-45d0-8d7e-c6bcb295a1b1"><br><br>
  Figure 2. State Pattern for the Patient ED Queue
</p>

## Chain of Responsibility Pattern
The Chain of Responsibility (CoR) pattern provides a maintainable way to process requests. A request and its content is passed from the client to a handler, and the handler may process or pass it to the next handler. There are two scenarios a CoR operates. The first is that if a handler can process a request, it does so and doesn’t pass the request further down a chain. The second is that a request must pass all handlers in order to be processed.

In our design, we can implement the first operation in the user interface such as dropdown-menus and side-menus. We will design the HTML template in a way we can target specific elements to style with CSS or adopt JavaScript functionality. The second operation can be used for the login process and the triage process. The login process requires both the username and password to be correct to log into a given account.

## Factory Method Pattern
The Factory Method pattern provides the superclass with an interface to create objects, but the task of creating these objects are delegated to the subclasses. The encapsulation of the object creation logic helps maintain app integrity, scalability, and maintainability.

In our design, the Factory Method pattern will be used for the different dashboards. We have a total of four user types: patient, nurse, doctor, and administrator. The dashboard interface will alter depending on the user type. Our main priority will be the patient and nurse dashboard. Employing the Factory Method pattern will let us easily add additional dashboards, like the doctor and administrator dashboards, in the future with ease.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c1573d20-570d-44a2-8cf5-fe47453539ae"><br><br>
  Figure 3. Dashboard Factory
</p>

## Singleton Pattern
The Singleton pattern restricts a class to one instance and provides a global access point to this instance. This lets us control access to shared resources like databases or files. The two common steps to implement a Singleton pattern is privatising the default constructor, and creating a static method to call the constructor. A private constructor prevents other objects from creating a new object. The static method only creates a new object if none exists and otherwise returns the cached object.

In our design, the singleton pattern will be used for our database. We only need one database for all our tables and can fetch data from the tables as needed through a global access point.

# Architecture Tactics - Availability
## Checklist:
 - Can our system detect faults?
 - Can our system recover from faults?
 - Can our system prevent faults?

## Heartbeat - Detect Faults
### Code Implementation:
The system shall routinely send a heartbeat signal, that shall be logged for inspection/monitoring <br>
### Testing:
The outputs of the heartbeat functionality shall be logged to a text file and compared against expected results<br>

## Ping/Echo - Detect Faults
### Code Implementation:
The system shall provide functionality for the admin user class to manually ping the system to determine the availability status of the system. This is intended to act as a backup in case the Heartbeat fails. Once pinged by an Admin, the system shall return an echo if it is up and running.
### Testing:
When logged in as an Admin, The system should correctly respond to a ping request and echo back.

## Exception Handling - Recover From Faults
### Code Implementation:
The system shall detect erroneous inputs for passwords, incorrect registration data, as well as failed insertions into databases and<br> 
1.) Alert the user of the error <br>
2.) Ensure the system is restored to a correct previous state
### Testing:
Test that the system correctly recovers from incorrect inputs for login passwords, and user registration data.

## Rollback - Recover From Faults
### Code Implementation:
The system shall be able to roll back failed transactions when insertions to databases fail
### Testing:
Test inserting bad data, ensure the data is not inserted and the database is kept in a correct state

## Transactions - Prevent Faults
### Code Implementation:
The system shall use transactions when attempting to insert to our databases, to ensure that only acceptable data is inserted into the databases.
### Testing:
Test that the system correctly aborts transactions when incorrectly formatted data is attempted to be inserted into the databases.

# Updated UML Diagrams

## Class Diagram
<p align="center">
  <img src="https://github.com/user-attachments/assets/ac599f58-2aa2-47a5-be0d-3f8adf855421">
</p>

The class diagram now includes the State patterns and the Factory Method patterns.