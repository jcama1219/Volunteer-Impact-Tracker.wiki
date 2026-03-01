Architecture Overview

This application follows a layered structure:

* Program.cs - Entry point
* Services - Business logic
* Model - Data models
* Data (Repository) - File storage logic 

Data Storage 

* Volunteer hours stored in hours.txt
* Events stored in events.txt 

Key Classes 

VolunteerService 
* Handles user operations 

Repository 
* Reads and writes to files 

VolunteerHourEntry 
* Represents a volunteer hour record 

VolunteerEvent 
* Represents a volunteer event

