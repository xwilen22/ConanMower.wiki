# Our process
**Pre-planning**: A Git repository was created, decisions on what language was going to be used, also about code standards, how documentation was going to be written and the architecture of the system. 
We then went through the high level requirements and made low level requirements, time estimating them and made a definition of done. 

<img src="https://cdn.discordapp.com/attachments/829706271627935774/845243219059277834/unknown.png">

*Fig 1: First iteration of low-level requirements*

<img width="49%" alt="" src="https://cdn.discordapp.com/attachments/829706271627935774/829726234170228806/20210408_163502.jpg">

<img width="49%" alt="" src="https://media.discordapp.net/attachments/826739315286474762/829702511559835658/20210408_145321.jpg">

*Fig 2 (left): Second iteration of low-level requirements, these became the use cases seen in the project boards. Fig 2 (right): The first architectural overview*

Issues were created from the high level requirements to plan the work, some issues were added later after meetings with the supervisor. Two high level requirements were also added later. 
Supervisor meeting: Planned a meeting with the supervisor every Thursday 09:00 to report on the state of the project and to ask questions regarding requirements.

**Sprint meetings**: Every Thursday at 9:30, planning a sprint.

**Sprint standups**: In person or on discord to know what everybody is doing.
Sprint retrospective: Planned for Friday afternoons, the team evaluates what has been done this sprint and closes issues on the board. 

**GitHub**: All code, scrum boards and Software documentation is hosted on one repository in GitHub. Each component of the project (i.e. backend, application and mower) has its own branch. Larger tasks have their own branch related to which component they belong to.

**Scrum Board**: The board is a typical Kanban board with four columns. These are Backlog, To do, In progress and Done.
The Backlog is used to hold low-level requirements which are used as reference to create tasks for To do.
Each task is labeled by which component it belongs to. When a task is put in the In progress column, one or more developers is assigned to that task. When a task is finished it is put in the Done column. Along with being labeled as done, it is also “closed” and therefore marking it as done for future sprints. When a low-level requirement is fulfilled it is also closed.

**GitHub Wiki**: Used for documentation, each page explains the part and in that part each component in the project is documented.

## Lesson learned from our process
The group learned that the pre-planning phase is important to have a solid foundation on what the scope of the project is and also made it easy for all members with a decided code standard and written documentation. Sprint meetings and retrospectives each Thursday and Friday gave everyone a good idea of what needs to be done and how each task is going. However, when only working two days a week, a lot of time went into the meetings.
All technical aspects should have been outlined from the start with supporting research. Thereby, minimizing the amount technology switches in libraries, cables etc.

We calculated how many hours we were going to spend on the project and distributed every hour on our low level requirements, we should have estimated how long time we think it takes without worrying about spending every hour instead.

# Technical aspects
## Bugs
* MeBlock encoder library emptied the batteries, we created our own encoder library to use. 
* MeBlock Gyro would not function, used pulsed for the engines to get the angle.
* Backend: The firebase_admin library for Python is not compiled for ARM-processors making it unusable in the Raspberry PI Zero W model.
## Components
* RPI memory failed, had to switch memory card
* MeBlock build set
## Extras
* MeBlock documentation was poorly made for internal components and ports, extensive research was conducted to find promising results. 
## Lesson learned from technical aspects
MeBlock libraries were used at the beginning for simplicity, but quickly stacked problems. The MeBlock libraries were later used as inspiration for classes. We should have used the libraries just as inspiration from the beginning to create classes and object oriented code. The MeBlock documentation did make it more difficult to create code from scratch. 
The MeBlock set made it easy to build the robot and getting started, it came at the cost of flexibility. It would have been a more entertaining and better learning experience to build a robot from scratch. 

# Collaboration

* Our own discord server: All communication happen here with different channels of the four categories (Mower, backend, app, documentation) 
* Pair programming: Remote or in person pair programming.

## Lesson learned from collaboration
Discord server was a great tool to keep a good communication with the whole team and the team in each category of mower, backend and app. Also you could jump into one of the voice channels with others to quickly solve problems. This pair programming happened both remote and in person. By having meetings and using discord for communications, dividing the work has been easy and enabled the team to work on different parts and finish quickly. 


# Results
All of the high level requirements set by Husqvarna AB were fulfilled. 

<img width="49%" alt="" src="https://cdn.discordapp.com/attachments/829706271627935774/829726234170228806/20210408_163502.jpg">

TODO: Link video of demo to show that everything was fulfilled

