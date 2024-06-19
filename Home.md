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
* **Azure**: Microsoft's cloud platform offering a range of services including computing, storage, and databases, enabling scalable application deployment.
* **Spring**: Comprehensive framework for building enterprise Java applications, offering features like dependency injection and modularity.
* **MySQL**: A widely-used open-source relational database management system, known for its reliability and ease of use in web applications.

### Used techniques

* **Factory method**: Creational design pattern that defines an interface for creating objects, allowing subclasses to alter the type of objects that will be created.
* **Abstract Factory**: Creational design pattern that provides an interface for creating families of related or dependent objects without specifying their concrete classes.
* **Builder**: Creational design pattern that allows constructing complex objects step-by-step, separating the construction process from the final representation.


### Class diagram

![image](https://github.com/Parralol/Proyecto-ARSW/assets/110953563/507b1354-4031-417b-aa88-dffc8d548e2c)


In the following class diagram we have as the main class the _Invader_ class, this class which holds all information about the game currently being played, the players List and monsters List and items that will be displayed.

As for the _Player_ class it holds four attributes: name, weapons, shield and score, this class is the only one to be able to interact with Weapon and Shield, since the power ups will be given at random and the items will be administered by the main class.

as for the _Monster_ abstract class it will hold the alive, cost and lifes of each type of monster and for now, there are 4 types of monsters which flight pattern will be unique for each.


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

### As an Admin

1. **Title**: Manage Game Sessions
   - **Description**: As an admin, I want to manage game sessions so that I can ensure fair play and a good gaming experience.
   - **Acceptance Criteria**:
     - The admin can terminate any game session if needed.

2. **Title**: Monitor Player Activity
   - **Description**: As an admin, I want to monitor player activity to ensure compliance with game rules and prevent cheating.
   - **Acceptance Criteria**:
     - The admin can view player loggin logs.
     - The admin can flag suspicious activities for further review.

3. **Title**: Configure Game Settings

   - **Description**: As an admin, I want to configure game settings so that I can adjust the game parameters for different gameplay experiences.
   - **Acceptance Criteria**:
     - The admin can adjust game difficulty settings.
     - The admin can set the number of players required to start a game.
     - The admin can customize game rules and power-ups available.



