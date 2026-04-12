D**evelopment Documentation – Version 3.0.0**

Architecture

The application follows a modular design:

**1. Models**
* VolunteerHourEntry
* VolunteerEvent
* ImpactRecord

**2. Services (Business Logic)**
* VolunteerService
* EventService
* ImpactService

Responsibilities:
* Validation
* Business rules
* Data processing

**3. Repository (Data Layer)**

Handles file storage:
* hours.txt
* events.txt
* impact.txt

**4. Program (UI Layer)**
* Console-based interface
* Handles user input and navigation

**Design Improvements in Version 3**

Dependency Injection added (Repository passed into services)
* Improved validation logic
* Modular service separation
* Added edit/delete functionality
* Improved testability


**Testing Strategy**

Framework: xUnit

Test files:
* VolunteerServiceTests
* EventServiceTests
* ImpactServiceTests

Test types:
* Input validation
* Business logic correctness
* Edge cases

FakeRepository used to isolate logic from file system.
