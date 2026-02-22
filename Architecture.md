****Architecture Overview****

The Volunteer Impact Tracker follows a layered architecture pattern that separates the system into presentation, business logic, and data layers. Each layer depends only on the layer directly below it, improving maintainability and modularity.

* * ConsoleUI handles user interaction.

* * DataManager contains business rules and validation logic.

* * FileSaver manages data persistence using text files.

<img width="1056" height="1446" alt="668_ Volunteer Impact Tracker - Architecture Overview" src="https://github.com/user-attachments/assets/89d24676-7f30-4e8b-81c8-a4f724466f07" />
