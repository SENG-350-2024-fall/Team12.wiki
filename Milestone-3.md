# Design Patterns
## State Pattern
The states and their corresponding behaviours can be modelled using conditional statements (if or switch). However, the code becomes difficult to maintain and bloated if more states and state-dependent behaviours are added to an object. To resolve this problem, the State pattern creates new classes for all possible states of an object and their state-specific behaviours.
In our design, the State pattern will be used for objects that will be interacting with queues. This includes the Patient Triage Form and the Patient. The Patient Triage Form and Patient can be out of the queue, in the queue, and the front of the queue. Respectively, these states are called OutQueue, InQueue, and FrontQueue.

The Patient Triage Form state-specific behaviours are: Submit, to transition between OutQueue and InQueue; GetStatus, to return the current queue position and transition between InQueue and FrontQueue; Notify, to relay triage result and transition between InQueue to OutQueue.
The Patient state-specific behaviours are: EnterQueue, to transition between OutQueue and InQueue; LeaveQueue to transition between InQueue to Outqueue or FrontQueue to OutQueue; GetStatus, to return current queue position and transition between InQueue and FrontQueue; Notify, to inform patient they’re in front of the queue.

## Chain of Responsibility Pattern
The Chain of Responsibility (CoR) pattern provides a maintainable way to process requests. A request and its content is passed from the client to a handler, and the handler may process or pass it to the next handler. There are two scenarios a CoR operates. The first is that if a handler can process a request, it does so and doesn’t pass the request further down a chain. The second is that a request must pass all handlers in order to be processed.

In our design, we can implement the first operation in the user interface such as dropdown-menus and side-menus. We will design the HTML template in a way we can target specific elements to style with CSS or adopt JavaScript functionality. The second operation can be used for the login process and the triage process. The login process requires both the username and password to be correct to log into a given account.

## Strategy Pattern
The Strategy pattern allows a class to do something specific in a lot of different ways. It extracts the methods into separate classes, called strategies, and has the original class, called context, that delegates the work to the now removed strategies.

In our design, the Strategy pattern will be used to view the queue status. For context, the triage form, and subsequently its queue, is available to all patients. However, patients can only access the queue for the emergency department if the nurse triaging approved their eligibility. Additionally, the emergency department queue is only accessible after the triage form queue. The Strategy pattern will alter what the view function outputs.

## Decorator Pattern
In our design, the Decorator pattern will be used for the different user roles. We have a total of four roles: patient, nurse, doctor, and administrator. The pages the patient can view are home, login, dashboard, registration, emergency departments, and triage. The pages the nurse can view are home, login, dashboard, triage. The pages the doctor can see are home, login, dashboard, triage. The administrators can view all the pages.

## Singleton Pattern
The Singleton pattern restricts a class to one instance and provides a global access point to this instance. This lets us control access to shared resources like databases or files. The two common steps to implement a Singleton pattern is privatising the default constructor, and creating a static method to call the constructor. A private constructor prevents other objects from creating a new object. The static method only creates a new object if none exists and otherwise returns the cached object.

In our design, the singleton pattern can be used for a logger. Loggers are useful for the architectural tactic testability. Only one logger needs to be created, and the flow of information is unidirectional; information from the application flows into the logger. Note: this may not be feasible for this project's timeline.

# Architecture Tactics - Availability
## Checklist:
 - Can our system detect faults?
 - Can our system recover from faults?
 - Can our system prevent faults?

## Tactic Name - sample
Code Implementation - sample:
Testing - sample:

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
### Testing
Test that the system correctly recovers from incorrect inputs for login passwords, and user registration data.

## Rollback - Recover From Faults
### Code Implementation:
The system shall be able to roll back failed transactions when insertions to databases fail
### Testing:
Test inserting bad data, ensure the data is not inserted and the database is kept in a correct state

## Transactions - Prevent Faults
### Code Implementation:
The system shall use transactions when attempting to insert to our databases, to ensure that only acceptable data is inserted into the databases.
### Testing 
Test that the system correctly aborts transactions when incorrectly formatted data is attempted to be inserted into the databases.