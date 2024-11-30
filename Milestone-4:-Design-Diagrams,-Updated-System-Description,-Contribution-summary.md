### Class Diagram
The Admin class was removed because due to prioritization of patient, nurse, and doctor classes. We decided that the admin wasn't necessary for the system to address the problem challenge. However, the availability tactic ping/echo are still in tact for future revision.
<p align="center">
  <img src="https://github.com/user-attachments/assets/6489cb8b-4706-45b1-b9b1-7a3392997b5a"><br><br>
  Figure 1. Updated Class Diagram without the Admin class
</p>

### Updated System Description

The Mister Ed system will help address overloaded and overcrowded Emergency Departments (EDs). The system will display the availability and load of an ED and assist patients in determining whether they need to visit based on a "virtual triage." If it is determined that a patient needs to visit an ED, they can wait at home until notified about availability. The system has four primary actors: Nurse, Patient, and ER Physician, each interacting with the system differently to enhance the efficiency of Emergency Departments.

A Patient is expected to create an account and enter details such as their name, location, health card number, etc.—information that can be used to identify and track the patient’s records. The patient will then have the opportunity to see the capacities of nearby EDs by setting their location and radius preferences in their account. The patient will then complete the virtual triage, which will determine if they need to go to the ER. If they do need to go to the ER, they can enter a queue for their desired ER, which they searched for earlier. Once it’s their time to go to the ER (top of the queue), they will be notified.

The Nurse also has unique capabilities within the Mister Ed system. Nurses have their own accounts, which allow them to update the availability of the ED, assess registered patients through virtual triage, and if necessary, conduct an in-person triage. Nurses determine whether a patient needs to visit the ER and can add them to the ER's queue accordingly.

The ER Physician actor has access to their own version of Mister Ed, where they can view the Patient Queue, which lists patients who have completed virtual triage. From here, they can review each patient’s triage information and health history to prepare for their arrival at the ER. Additional features like creating Visit Notes for a patient's visit.

### Contribution Summary
Mateya: 
- Module view diagrams
- Module part of SAD
- Advice for the SAD question set
