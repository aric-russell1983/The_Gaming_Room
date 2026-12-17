# The_Gaming_Room
This is a software design document created for the company The Gaming Room for their Draw It or Lose It game.

Reflection:

Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?

The Gaming Room was a client that had an existing Android game called Draw It or Lose It and wanted to expand it to multiple operating platforms. The client wanted a web-based application that could support multiple games, teams, and players simultaneously. The software also needed to ensure that games, teams, and players had unique identifiers and that duplicate names were prevented. My responsibility was to design a software solution that met these requirements while considering compatibility, scalability, security, and development costs.

What did you do particularly well in developing this documentation?

I believe I did particularly well in evaluating the different operating platforms and determining which solution would best meet the client's needs. Rather than recommending that the client develop a separate application for each operating system, I recommended a single web-based application that could be accessed from multiple devices. I also explained how different design patterns, system architectures, and resource management techniques could benefit the application. I focused on providing reasoning behind my recommendations rather than simply identifying which technologies should be used.

What about the process of working through a design document did you find helpful when developing the code?

Working through the software design document helped me establish a better understanding of what the software needed to accomplish before writing the code. The UML class diagram was particularly helpful because it allowed me to visualize the relationships between classes and identify where inheritance could reduce redundant code. Understanding the software requirements also helped me determine where to implement the Singleton and Iterator design patterns. Having a plan in place made it easier to break the program into smaller tasks and develop and test individual methods.

If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

If I could revise one part of my software design document, I would improve the evaluation of the different operating platforms. I would conduct additional research into the long-term costs, performance, scalability, and security capabilities of each platform. I would also include more specific comparisons between cloud hosting and traditional server hosting. This would provide the client with a more detailed understanding of the advantages and disadvantages of each option and further support my final recommendation.

How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

I interpreted the user's needs by identifying the client's primary requirements and determining how they could be implemented through software design. For example, I implemented the Singleton design pattern to ensure that only one instance of the GameService class existed within the application’s JVM and utilized the Iterator design pattern to search existing games and prevent duplicate game names. I also utilized inheritance to reduce redundant code between the Game, Team, and Player classes.

Considering the user's needs is important because the purpose of developing software is to provide a solution to a problem. Even if an application functions correctly from a technical standpoint, it may not be successful if it does not meet the needs of the people using it. Understanding these needs throughout the development process can improve usability, reduce unnecessary development costs, and prevent major changes later.

How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

I approached designing the software by first reviewing the client's requirements and breaking them down into smaller, more manageable tasks. I then evaluated the available technologies and design patterns to determine which would best meet those requirements. I utilized object-oriented programming principles, including inheritance and encapsulation, to reduce redundant code, protect information, and make the application easier to understand and maintain.

In the future, I would continue to use software design documents and UML diagrams to establish a clear plan before developing an application. I would also research potential technologies, identify design constraints, evaluate security risks, and test individual components throughout development. One area I would like to improve is identifying potential scalability and performance issues earlier in the design process. Doing so would help me develop software that not only meets the client's current requirements but can also accommodate future growth.
