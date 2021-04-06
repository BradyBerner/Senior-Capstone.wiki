As I've mentioned before I approached this project going in with the intention to utilize a Microservice based architecture and all the advantages it brings with it. Below shows the basic structure of the application assuming that all the services had exactly one instance active.

![](https://i.imgur.com/AdzMjnJ.png)

Overall I attempted to keep the application's logical flow fairly simple for the time being in order to favor the implementation of many technologies over the implementation of complex functionality. By focusing on the following base application flow I was able to implement a sufficient amount to get a feel for the various technologies without devoting a huge amount of time to any single particular technology.

![](https://i.imgur.com/rNyuhqR.png)

Finally, in my backend code I attempted to take full advantage of Object Oriented design principals. This was primarily done using interfaces to force coding by contract and probably more advantageous, allows for dependency injection so that there are no concrete implementations to ease future development and refactoring as work on the project continues. Below is an example of the the type of code architecture employed throughout all of the application's services.

![](https://i.imgur.com/G4uLTT3.png)