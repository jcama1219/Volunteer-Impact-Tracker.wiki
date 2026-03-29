**Architecture Overview:**

The application follows a modular layered architecture separating concerns across models, data access, services, and presentation.

**Layers**
1. Models
- VolunteerEvent
- VolunteerHourEntry
- ImpactRecord

2. Data Layer
- Repository.cs
Handles file-based storage and retrieval.

3. Services Layer
- VolunteerService: manages hours, totals, and organization history
- EventService: handles event scheduling and conflict detection
- ImpactService: manages volunteer impact tracking

4. Presentation Layer
- Program.cs
Console-based UI for user interaction

**Testing Strategy**
- Uses xUnit testing framework
- Includes:
  - VolunteerServiceTests
  - EventServiceTests
  - ImpactServiceTests
- Uses FakeRepository to isolate logic and avoid file dependencies
- Ensures repeatable and reliable tests
