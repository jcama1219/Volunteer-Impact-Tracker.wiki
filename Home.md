Welcome to the Volunteer-Impact-Tracker wiki!

# Volunteer Impact Tracker

Scenario: A Day in the Life of Maria

Morning

Maria starts her Saturday byhelping outat the local animal shelter. After cleaning the kennels and walking the dogs, she heads home feeling accomplished but wonders, “How many hours have I volunteered this month?”

She remembers filling out a form last week for another project butdidn’tkeep a copy.


Late Morning

While having coffee, Maria gets a message from a friend about joining a tree-planting initiative next weekend. “That sounds amazing,” Maria replies. Butshe’sunsure if it willoverlap withher shift at the food bank.

Maria pulls out her phone, flipping through notes and calendar entries, trying to piece together her commitments.


Lunch

Over lunch, Maria overhears someone at a nearby table talking about their impressive volunteer milestones. “They said they’ve planted over 1,000 trees and helped feed 500 families,” Maria thinks, feeling inspired. “I wish I had a way to track the impact of my work like that.”


Afternoon

Mariaspends the afternoon sorting donated clothes at a community center. On her way home, she thinks about how many hours she’sspent volunteering this year and what differenceshe’smade.

“Maybe I could motivate myself more if I kept track of my hours and the outcomes,” she muses.


Evening

Back home, Maria tries to list all the organizationsshe’svolunteered for recently. Between scribbled notes and scattered emails, the details are hard to piece together. “I want to see the bigger picture of what I’ve done,” she sighs,resolvingto get more organized.


---

## Business Requirements

The goal of this system is to help volunteers like Maria track their volunteer hours, organizations, events, and measurable impact in a simple and organized way. The system shall provide volunteers with a simple console-based tool to log hours, track measurable impact, manage events, and view summaries so they can stay organized and motivated.

Simple list of what the system should do:
- Allow users to log volunteer hours
- Allow users to manage volunteer organizations
- Allow users to record impact metrics (trees planted, families helped, etc.)
- Allow users to add upcoming events
- Help users avoid scheduling conflicts
- Provide summary views of hours and impact

---

## Use Cases

### Use Case-1: Log Volunteer Hours
Maria logs the number of hours she volunteered after completing a shift.

Related Requirements:
- [#1](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/1)
- [#8](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/8)
- [#13](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/13)
- [#14](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/14)

---

### Use Case-2: View Total Volunteer Hours
Maria views her total volunteer hours by month or year.

Related Requirements:
- [#2](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/2)
- [#8](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/8)
- [#14](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/14)

---

### Use Case-3: Track Volunteer Impact
Maria records and monitors measurable outcomes such as trees planted or families helped.

Related Requirements:
- [#4](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/4)
- [#5](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/5)
- [#8](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/8)
- [#15](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/15)


---

### Use Case-4: Manage Volunteer Events
Maria adds upcoming volunteer events and checks for schedule conflicts.

Related Requirements:
- [#6](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/6)
- [#7](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/7)
- [#8](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/8)

---

### Use Case-5: View Organization History
Maria views a list of organizations she has volunteered with.

Related Requirements:
- [#3](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/3)
- [#8](https://github.com/jcama1219/Volunteer-Impact-Tracker/issues/8)

## Prioritization

The prioritization of use cases and requirements is based on core system functionality and logical dependency between features. Features that enable the system’s main purpose—tracking volunteer hours and impact—are given higher priority.

### High Priority

1. **Use Case 1 – Log Volunteer Hours**  
   Related Requirements: #1, #13, #14  
   Logging volunteer hours is the foundation of the system. Editing and filtering hours support accurate tracking and reporting.

2. **Use Case 2 – View Total Volunteer Hours**  
   Related Requirements: #2, #14  
   Viewing totals depends on logged data and is essential for users to monitor progress over time.

3. **Use Case 3 – Track Volunteer Impact**  
   Related Requirements: #4, #5, #15  
   Recording measurable outcomes is central to the system’s purpose of tracking real-world impact beyond just hours.

4. **Non-Functional Requirement – Usability (#8)**  
   The system must remain simple and intuitive so users consistently use it.

5. **Non-Functional Requirement – Data Persistence (#9)**  
   Volunteer data must be reliably stored and retrieved; otherwise the system loses its core value.

6. **Non-Functional Requirement – Security (#11)**  
   User data must be protected to ensure privacy and integrity.

---

### Medium Priority

7. **Use Case 4 – Manage Volunteer Events**  
   Related Requirements: #6, #7  
   Event management enhances organization and prevents scheduling conflicts but depends on core logging functionality.

8. **Use Case 5 – View Organization History**  
   Related Requirements: #3  
   This feature supports organization and reflection but is not required for core tracking.

9. **Non-Functional Requirement – Performance (#10)**  
   The system should respond efficiently, but performance tuning is secondary to core functionality.

10. **Non-Functional Requirement – Availability (#12)**  
    Important for reliability, but not as critical as persistence and security.

## Constraints

The following constraints apply to the Volunteer Impact Tracker system:

1. The user interface will be console-based.
2. The system must be developed using the latest version of .NET.
3. The system will run as a standalone local application without requiring external services.
4. Data will be stored locally using file-based persistence.

## Prototype

This prototype represents a high-level console-based interface for the Volunteer Impact Tracker. Each screen corresponds to one primary use case and demonstrates how a user navigates through logging hours, tracking impact, managing events, and viewing summaries. The design reflects the system’s functional requirements and overall workflow.

Below is a simple console UI prototype showing the main menu and the screens that support each use case.




<img width="3095" height="1604" alt="668_ Volunteer Impact Tracker" src="https://github.com/user-attachments/assets/2ce2a2d0-b21c-4776-aa07-956b14603a64" />


All screens return to the Main Menu using the [Back] option.

## Design Documentation

This section contains the design artifacts for the Volunteer Impact Tracker system.

The system is a console-based volunteer management tool that allows users to:
- Log volunteer hours
- Track measurable impact
- Manage volunteer events
- Detect scheduling conflicts
- View organization history

The following design artifacts are included:

- [Domain Model](Domain-Model)
- [Activity Diagrams](Activity-Diagrams)
- [UI Design](UI-Design)
- [Architecture](Architecture)