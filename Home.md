## Concurrent Invaders

<p align="center">
<img src="https://github.com/Parralol/Proyecto-ARSW/assets/110953563/1d8c6379-15aa-4f75-8d7e-41163b5de1ca" width=50% height=50%></p>

## Author

**Santiago Parra** - *Initial work* - [Parralol](https://github.com/Parralol)

## Resume

The main goal of this project is to develop a real-time Space Invaders game that allows for multiple users connected to a server to play remotely. Concurrent Invaders aims to deliver a engaging multiplayer experience, enabling players to join the game from different devices and collaborate in real-time. This project will use the necessary technologies to ensure a smooth and responsive gameplay experience, with features such as real-time synchronization and cooperative gameplay elements. The focus will be on creating an enjoyable and cooperative environment that brings a classic game into the modern era with multiplayer capabilities.

## Description

<p align="center">
<img src="https://github.com/Parralol/Proyecto-ARSW/assets/110953563/bce7c445-2914-419f-8404-aed778c8007b" width=50% height=50%></p>

Concurrent Invaders is a multiplayer version of the classic Space Invaders game. Players can join the game from different devices, collaborate in real-time, and enjoy an enhanced version of this timeless arcade classic.

### Used technologies

* **Java**: A versatile, object-oriented programming language known for its portability and used widely in enterprise applications.
* **Maven**: Build automation tool for Java projects, simplifying dependency management and project configuration.
* **AWS**: Amazon's cloud platform offering a range of services including computing, storage, and databases, enabling scalable application deployment.
* **Spring**: Comprehensive framework for building enterprise Java applications, offering features like dependency injection and modularity.
* **MongoDB**: A widely-used open-source relational database management system, known for its reliability and ease of use in web applications.

### Used Design Patterns

* **Factory method**: Creational design pattern that defines an interface for creating objects, allowing subclasses to alter the type of objects that will be created.

* **Abstract Factory**: Creational design pattern that provides an interface for creating families of related or dependent objects without specifying their concrete classes.

* **Builder**: Creational design pattern that allows constructing complex objects step-by-step, separating the construction process from the final representation.

* **Observer**:  Lets you define a subscription mechanism to notify multiple objects about any events that happen to the object they’re observing.

### Architectural design pattern used

* **Client-server**: Architecture that is comprised of a client, which requests a service, and a server, which provides the the service.

* **Event sourcing**: It sends a continuous stream of messages to a database, web server, log, or another target.

* **MVC (Model-view-controller)**: Divides an application into three components. The model contains the application's data and main functionality; the view displays data and interacts with the user; and the controller handles user input and acts as the mediator between the model and the view.



### Class diagram

![ClassDiagram-1](https://github.com/user-attachments/assets/7fbe2b21-aa5f-4347-8672-6a8a2f1a71cf)

In the following class diagram we have as the main class the _Invader_ class, this class which holds all information about the game currently being played, the players List and monsters List and items that will be displayed.

As for the _Player_ class it holds four attributes: name, weapons, shield and score, this class is the only one to be able to interact with Weapon and Shield, since the power ups will be given at random and the items will be administered by the main class.

as for the _Monster_ abstract class it will hold the alive, cost and lifes of each type of monster and for now, there are 3 types of monsters which flight pattern will be unique for each.


## User History

### As a Player

1. **Title**: Join a Multiplayer Game
   - **Description**: As a player, I want to join a multiplayer game so that I can play with other users in real-time.

   - **Acceptance Criteria**:
     - Players can join existing games or create new ones.
     - The game starts when the required number of players join (optional).

2. **Title**: Play the Game
   - **Description**: As a player, I want to control a spaceship and shoot at invaders so that I can defend the planet.
   - **Acceptance Criteria**:
     - The player can control the spaceship using keyboard/mouse.
     - The player can shoot projectiles to destroy invaders.
     - The game updates based on the number of invaders destroyed.

3. **Title**: Assist Other Players
   - **Description**: As a player, I want to assist other players by sharing power-ups and resources so that we can work together to defeat the invaders.
   - **Acceptance Criteria**:
     - Players can collect power-ups and resources during gameplay.
     - Players can share collected power-ups and resources with each other.
     - The game provides visual and audio feedback when assistance is given and received.

4. **Title**: Consult the leaderboards
   - **Description**: As a player, I want to consult the leaderboard so that i now how well am i doing in contrast to others.
   - **Acceptance criteria**:
   - Players can check the leaderboard at all times
   - A table must be displayed with the names of all players
   - The leaderboard must be realtime.

5. **Title**: Change Name
   - **Description**: As a player, I want to change my name so that i can differentiate my self from others.
   - **Acceptance criteria**:
   - Players can change their name at any time
   - The player must change it's name before dying in order to have their name on leaderboard
   - All other players must be able to see the changes in name


### As an Admin

1. **Title**: Monitor Player Activity
   - **Description**: As an admin, I want to monitor player activity to ensure compliance with game rules and prevent cheating.
   - **Acceptance Criteria**:
     - The admin can view player loggin logs.
     - The admin can flag suspicious activities for further review.





