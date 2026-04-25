Portfolio Reflection: Draw It or Lose It Software Design

The Gaming Room wanted to expand their Android game, Draw It or Lose It, into a web-based application that supports multiple platforms and real-time multiplayer gameplay. The system needed to allow multiple teams and players, ensure unique names for all entities, and maintain a single instance of the game service for consistency and performance.

I did well in organizing the system using object-oriented design principles and clearly applying design patterns like Singleton for managing a single game service instance and Iterator for handling collections. The domain model was structured clearly, showing relationships between games, teams, and players.

Working through the design document before coding helped me plan the system more effectively and identify requirements like scalability, concurrency, and security early. This made the development process more structured and reduced uncertainty.

If I could revise one part, I would improve the System Architecture View by adding more detail or a diagram to better explain how the system components interact in a distributed environment.

I interpreted user needs by focusing on accessibility, scalability, and consistent gameplay across devices. Designing with the user in mind is important because it ensures the system is reliable, usable, and meets real-world expectations.

My design approach involved breaking the system into components, using UML modeling, and applying design patterns to keep the structure organized. In the future, I would continue using these strategies while also incorporating more cloud-based and microservices design practices for scalability and flexibility.


# CS-230
SNHU
 

Draw It/Lose It
CS 230 Project Software Design Template
Version 1.0
 
Table of Contents

CS 230 Project Software Design Template	1
Table of Contents	2
Document Revision History	2
Executive Summary	3
Requirements	3
Design Constraints	3
System Architecture View	3
Domain Model	3
Evaluation	4
Recommendations	5


Document Revision History

Version	Date	Author	Comments
1.0	03/21/26	Kelsey Jones	Project One

Instructions 
Fill in all bracketed information on page one (the cover page), in the Document Revision History table, and below each header. Under each header, remove the bracketed prompt and write your own paragraph response covering the indicated information.  
Executive Summary

The Gaming Room wants to take their existing Android game, Draw It or Lose It, and turn it into a web-based application that can work across multiple platforms and support multiple users at the same time. Right now, the game is limited to Android devices, which makes it harder for more people to access and play. The goal of this project is to design a system where multiple teams and players can join and play together in real time from different devices, while still keeping everything running smoothly and consistently.
To make this happen, the system will be built as a distributed web application using object-oriented design and proven design patterns. The Singleton pattern will be used to make sure there’s only one instance of the game service running at a time, which helps keep all game data centralized and consistent. The Iterator pattern will also be used to manage collections of games, teams, and players, making it easier to loop through them and ensure that all names stay unique.
Overall, this approach creates a system that’s easier to maintain and scale in the future. Moving to a web-based platform will also allow The Gaming Room to reach more users and support gameplay across different devices.

Requirements

The system needs to support multiple games, with each game containing one or more teams, and each team having multiple players. All names (games, teams, and players) must be unique to avoid duplication. The system must also ensure that only one instance of the game service exists in memory.
Also, the application should be accessible across different platforms through a web-based interface and maintain consistent performance in a distributed environment.

Design Constraints

Building a web-based system like this comes with a few challenges. First, the application needs to support multiple users accessing it at the same time from different devices like desktops, tablets, and phones. Because of that, the system has to carefully manage things like concurrency to make sure the game data stays consistent for everyone.
Another key constraint is that there can only be one instance of the game service in memory. This is where the Singleton pattern comes in; it ensures everything runs through a single shared instance. If this isn’t handled correctly, it could lead to duplicate or inconsistent game data.
The system also needs to make sure that all game, team, and player names are unique. This affects how data is stored and checked, so tools like iterators will be used to search through collections before adding anything new.
Since this is a web-based application, network issues are another factor. Things like slow connections or server downtime could affect gameplay, so the system needs to be able to handle those situations without crashing.
Security is also important. User data and interactions need to be protected using secure connections and proper authentication.
Finally, the system should be built with growth in mind. As more users and features are added, the application should be able to scale without needing a complete redesign.

System Architecture View

Please note: There is nothing required here for these projects, but this section serves as a reminder that describing the system and subsystem architecture present in the application, including physical components or tiers, may be required for other projects. A logical topology of the communication and storage aspects is also necessary to understand the overall architecture and should be provided.

Domain Model

The UML class diagram shows how the system is structured using object-oriented design principles. At the center of everything is the Entity class, which acts as a base class with common attributes like id and name. The Game, Team, and Player classes all inherit from this base class, which helps reduce repeated code and keeps things organized.
The GameService class acts as the main controller. It manages all the games, teams, and players, and handles creating and retrieving them. This class uses the Singleton pattern to make sure there’s only one instance running, which keeps all the game data consistent and in one place.
The relationships between the classes follow a composition structure. A Game can have multiple Teams, and each Team can have multiple Players. This creates a clear one-to-many relationship between them.
There are also a couple of helper classes. ProgramDriver contains the main method that runs the application, and SingletonTester is used to confirm that the Singleton pattern is working correctly.
The design uses encapsulation by keeping variables private and providing public methods to interact with them. Iterators are also used within the GameService, Game, and Team classes to efficiently search through collections and make sure names are unique.
The domain model does a good job of organizing everything into clear, reusable components while applying key concepts like inheritance, encapsulation, and abstraction.

 

Evaluation

Using your experience to evaluate the characteristics, advantages, and weaknesses of each operating platform (Linux, Mac, and Windows) as well as mobile devices, consider the requirements outlined below and articulate your findings for each. As you complete the table, keep in mind your client’s requirements and look at the situation holistically, as it all has to work together. 

In each cell, remove the bracketed prompt and write your own paragraph response covering the indicated information. 

Development Requirements	Mac	Linux	Windows	Mobile Devices
Server Side	macOS can host web applications, but it’s rare in production. It’s stable and Unix-based, which helps for development, but it lacks scalability and cost efficiency. Best for small deployments or testing.	Linux is ideal for server hosting: open-source, highly customizable, cost-effective, and scalable. Handles large-scale applications well and integrates with most web technologies. Requires some technical expertise for server management.	Windows Server supports IIS and .NET applications, with a friendly GUI. It integrates well with enterprise systems but has licensing costs and higher resource usage than Linux.	Mobile devices cannot act as servers for scalable web apps. They are client-focused and lack processing power, reliability, and scalability for hosting.
Client Side	Supporting Mac clients requires testing on Safari and macOS. Development costs are moderate; additional testing on Mac hardware may increase costs.	Linux clients are less common but generally use browsers like Chrome or Firefox. Platform-independent web apps reduce development costs; minor compatibility issues may occur between distributions.	Windows is the most widely used desktop platform. Development is straightforward; costs are low, and tools are widely available. Testing ensures consistent behavior.	Mobile clients need responsive design or mobile-specific features for iOS and Android. Development time increases, especially if native apps are built. Costs increase if separate apps are required.
Development Tools	Supports Java, JavaScript, Python, Swift; IDEs include Xcode, IntelliJ IDEA, and VS Code. Unix-based environment supports cross-platform development.	Supports almost all languages (Java, Python, JavaScript, C++). IDEs include VS Code, Eclipse, and command-line tools. Works well with Docker and containers.	Supports Java, Python, C#, and web technologies. Visual Studio is a powerful IDE. Beginner-friendly with enterprise support. Licensing costs for some tools.	Mobile development requires platform-specific tools: Xcode & Swift for iOS, Android Studio & Kotlin/Java for Android. Cross-platform frameworks (Flutter, React Native) can reduce duplicated effort but require expertise.

 
Recommendations

Analyze the characteristics of and techniques specific to various systems architectures and make a recommendation to The Gaming Room. Specifically, address the following:

1.	 Operating Platform:
The best choice for hosting the Draw It or Lose It web application is Linux. It is scalable, cost-efficient, and widely used for web applications. Linux servers integrate well with cloud platforms, which allows the system to grow as more players join. 
2.	 Operating Systems Architectures:
Linux supports a multi-tier architecture: presentation layer (clients), application layer (game logic), and data layer (database). This separation improves scalability, maintainability, and reliability. Virtualization and containerization (e.g., Docker) make deployment easier and consistent across environments. 
3.	 Storage Management:
Use an RDBMS like MySQL or PostgreSQL. These databases are reliable, widely supported on Linux, and allow structured storage for games, teams, and players while ensuring consistency and integrity. 
4.	 Memory Management:
Linux’s virtual memory and process isolation allow multiple users and processes to run without interference. This ensures smooth gameplay even when thousands of players are connected. 
5.	 Distributed Systems and Networks:
The system should use web servers and RESTful APIs for communication between clients and server. Features like load balancing, retry mechanisms, and cloud hosting improve availability and reliability. Dependencies should be minimized so failures in one component do not crash the whole system. 
6.	 Security:
Security is essential for protecting player data and gameplay. Implement HTTPS encryption, hashed passwords, proper session management, and input validation to prevent attacks like SQL injection. Linux’s built-in security features (permissions, firewalls) provide additional protection. Layering security with secure coding practices ensures multi-platform safety.
