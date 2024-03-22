# 1. Introduction and project description
MMORPG, or _massively multi player online role playing game_ is a game in which a large number of players can play simultaneously, in the same virtual environment where they can communicate and play together. This project is about developing such a game on the scale of a _minimum viable product_, this includes player communication, completing in-game tasks, svaing player states and basic gameplay functionalities.

For the implementation of this project, Python will be used, specifically the _Pygame_ module, a library used to create multimedia applications, mainly video games. Pygame does not provide any graphical interface, unlike more popular _game engines_ such as Unity, Godot and Unreal Engine, and as such is completely based in code.


The target users of this project are people who are interested in multiplayer experiences, people who are interested in roleplaying games, and people who are interested in the MMORPG genre. Target users are assumed to have a basic level of understanding of video games and systems that often appear in roleplaying video games.

# 2. Project goals and acceptance conditions
## 2.1 Project goals
- **The primary goal**: to make a functional multiplayer gaming experience
- Develop a level editor for creating ready-made levels for multiplayer
- Develop basic 3D parts for modular creation of NPC and Player characters
- Develop a database to store information about Players, NPCs, Armour, and other objects in the game
- Establish simultaneous and consistent communication and synchronization between the server and multiple Player clients, where players can see changes in other players and level changes in real time
- Ensure real-time flow of player actions, either among themselves or between NPCs
- Provide the experience of an online world based on scenes and rooms with the illusion of "seamless" transitions so as not to ruin the "immersion" of the player
- Allow players to communicate with each other in shared spaces


## 2.2 Outputs
- Game Design Document
- Functional MVP of Project
- Art Assets
- Audio Assets
- UI Assets
- Level Editor tools
- Character Editor tools
- Database of Players and/or Items
- any other additional tools that might get developed during the project

## 2.3 Acceptance conditions
**Software:**
- must be able to have simultaneous and consistent communication without excessive lag, long pauses, or other more difficult technical difficulties with the connection
- must at least have basic gameplay mechanics: attacking, interacting with items around the world, and interacting with NPCs
- it must have a basic gameplay loop: accepting quests, performing the actions given by the quests, and finishing the quests
- must have an inventory system: having the ability to store items in personal storage and equip gear and weapons
- must not have "game breaking" bugs, where players cannot achieve or perform the basic actions and mechanics of the game
- must have a suitable portion of original visual and music/audio assets, the style of which is aligned with and appropriate for the theme and style of the game
- must have in-game chat functionality
- must have a database that stores and remembers data about players and their inventories/items, positions and such

**Documentation:**
- must have described all functionalities within the game
- must contain a description of the architecture and systems that make up the game
- must contain a basic description of the story and "lore" of the game
- must contain a description of the software testing process and methodology and the results of that testing
- must contain a basic description of the gameplay and game loop
- must contain a description of the database and visual graphs (ER diagrams, etc.)

# 3. Work packages and timetable
## 3.1 Key work packages

1. **Documentation**
   
| Activity | Duration | Priority |
| - | - | - |
| Creating the GDD (Game Design Document) | 13 week | High |
| Documentation | 13 weeks | Medium |

1. **Software engineering**

| Activity | Duration | Priority |
| -------------------------------- | - | - |
| Server-side software development | 10 weeks | Very High |
| Communication channels | 2 weeks | Low |
| Database | 4 weeks | High |
| User Accounts | 3 weeks | Medium |
| Uitility software | 3 weeks | Medium |
| Client-side development | 10 weeks | Very High |
| System development | 9 weeks | Medium |

3. **Graphical design**
  
| Activity | Duration | Priority |
| - | - | - |
| Tilesets | 4 weeks | Very High |
| Sprites | 5 weeks | Very High |
| 3D models | 4 weeks | High |
| UI (User Interface) | 2 weeks | Low |
| Splash art | 2 weeks | Low |

4. **Sound design**

| Activity | Duration | Priority |
| - | - | - |
| Soundtrack | 4 weeks | Medium |
| SFX (Sound effects) | 7 weeks | High |

5. **Story direction**

| Activity | Duration | Priority |
| - | - | - |
| Quest writing | 3 weeks | Medium |
| Story writing | 4 weeks | High |
| World building | 6 weeks | Very High |

6. **System design**

| Activity | Duration | Priority |
| - | - | - |
| Enemy NPC design | 3 weeks | High |
| Itemisation | 8 weeks | Low |
| Class design | 3 weeks | Medium |
| Level design | 7 weeks | Very High |

7. **Playtesting**

| Activity | Duration | Priority |
| - | - | - |
| Testing | 3 weeks | Medium |
| Feedback | 2 weeks | High |

## 3.2 Gantt chart
![gantt_chart](https://github.com/AILab-FOI/PRRI-MMORPG2024/assets/126473655/ba19814a-21de-448a-ac74-72316e51e494)

# 4. Responsibilites
## 4.1 Role division
The roles are divided into three main categories, Development, Art and System Design.
Art is further divided into Graphics, Sound and Story.
Each division has its own chosen leader.

*Due to the nature of the project, there may be interdisciplinary functions between different teams.*

- ##### Development team
  - Lead: Thomas Anić
    - Server-side
      - Thomas Anić, Tin Račić, Vili Vugrinec, Vinko Bohnec
    - Communication
      - Thomas Anić, Vili Vugrinec
    - Database
      - Ivan Šušnjara, Tin Račić
    - User accounts
      - Tin Račić
    - Utility
      - Tin Račić, Iris Stare, Vinko Bohnec
    - Client-side
      - Iris Stare, Ivan Šušnjara, Tin Račić, Vinko Bohnec
    - Systems
      - Iris Stare, Ivan Šušnjara, Tin Račić, Vinko Bohnec
- ##### Art team 
  - Graphics lead: Ariana Slaviček
    - Tileset
      - Ivan Šušnjara, Leon Lipovac, Lovro Banić
    - Sprite
      - Ariana Slaviček, Lara Rakić, Iris Stare
    - 3D model
      - Ariana Slaviček, Iris Stare, Leon Lipovac, Vinko Bohnec, Lovro Banić
    - UI
      - Ivan Šušnjara, Leon Lipovac, Vinko Bohnec
    - Splash art
      - Ariana Slaviček, Iris Stare
  - Sound lead: Viktor Mikulan
    - OST
      - Fran Garafolić, Viktor Mikulan
    - SFX
      - Fran Garafolić, Viktor Mikulan
  - Story lead: Lara Rakić
    - Quest writing
      - Ariana Slaviček, Lara Rakić, Sebastian Kanižaj, Lovro Banić
    - World building
      - Ariana Slaviček, Lara Rakić, Sebastian Kanižaj, Lovro Banić
    - Story
      - Ariana Slaviček, Lara Rakić, Sebastian Kanižaj, Lovro Banić
- ##### System Design team
  - Lead: Ivan Šušnjara
    - Quest design
      - Lara Rakić
    - Enemy design
      - Iris Stare
    - Itemisation
      - Ivan Šušnjara
    - Gear
      - Ivan Šušnjara
    - Class Design
      - Ivan Šušnjara, Iris Stare
    - Level design
      - Iris Stare, Leon Lipovac, Ivan Šušnjara, Lovro Banić
- ##### Miscellaneous
  - Creating the GDD
    - Odgovorni: Ivan Šušnjara, Iris Stare
  - Testing
    - Outsourced
  - Documentation
    - Odgovorni: Ivan Šušnjara, Iris Stare
## 4.2 Communication
Leads for different teams exist to organize themselves as smaller groups with internal communication.
## 4.3 Reporting
There are team meetings on a weekly basis.
When something is done, it is reported to that divisions team lead within which the work was done, the division team leads answer to the overall team leaders.
# 5. Risks
1. Technical challenges such as:
    - Ensuring seamless real-time interactions can lead to lag and performance issues
  
  To avoid such issues, we will have a minimum performance metrics certain components have to satisfy to ensure minimizing lag and performance problems.

2. Maintaining a stable server infrastructure to work with a player base of a certain size, which poses a risk of problems with:
    - Scalability,
    - Network delay and
    - Security vulnerabilities.
 
  To combat these, forward planning and future proofing key components like database infrastructure will help with dealing with these problems further when there is a higher playerbase.

3. Certain complexity of game design and game mechanics can lead to:
    - Imbalances ("broken mechanics"),
    - Lack of player interest
    - Difficulties in attracting and retaining the player's attention.
 
  This risk will be tackled with internal testing and careful scoping to always keep a check on the ease of playing and QoL features of the game to ensure the complexity of the game is low enough to not confuse players but high enough to keep their interest.

4. Time risks:
    - Sufficient "buffer" time is left between the submission of the project and the final version of the game so that major or minor problems can be ironed out with enough time considering the end of the semester

Essentially, navigating these challenges requires precise planning, strong technical expertise, and constant adaptation in order to minimize risks and achieve success in the development and successful creation of MMORPGs.

