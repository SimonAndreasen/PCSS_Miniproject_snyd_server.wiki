Documentation of project structure. Server-side.
Because of the total group member size, one person was delegated to primarily work on the server program wile client program was worked on as well.

### Sprint 1. Goal; Create a server a dummy client program can connect to.
**Day 1;** All group member meet up to discuss on how the server should be set up, research was done base upon relevant chapter in the study book. Task were written down on the whiteboard for all members to see connections between client and server size.

**Day 5;** The team meet up once more to talk about what had been done, if any problems had been encounter or other issues. No issues were found. The first iteration of the multithreaded server was completed. Multiple dummy clients were able to join the server.

### Sprint 2. Improve server capabilities connect it with the client program.
**Day 1;** The person delegated for the server program had found out that further improvements were needed on to make it work together with the client. Most of the structure for the server was changed or removed. A new class "Users" was created to handle connection from client. It was decided to do such a thing because of the option to create an arrayList of the object Users. This allows for dynamic changes of players when one quits or joins.

**Day 3;** More work was made to the server creating two new classes. Users" and "Session" These two were created to make the serve multithreaded. The Users class handles when an users joins allowing multiple people to connect to the server. While the Session class was created to contain all components when the main game is in action.

### Sprint 3 Finish server application and make it connect with the client.
**Day 1;** Multiple stumble blocks were found with trying to finish up the server. Specifically when trying to make it connect and work together with the client program. As such the whole team had to work together in trying to solve these problems.

**Day 2;** The group met up once more to try and solve the many problems between the two programs. Some progress was made as it was now possible to send and revive messages between the two of them. But the main part of the game was still inaccessible.

**Day 3-5;** Debugging with both of the client and server continued over mutliple days but few amounts of progress happened. The biggest problems lied in how the code was structured and whether specific classes and function should be in the server or client.

**Day 6;** Progress was finally made as it was possible for the client to get into the beginning of the main part of the code and as such we were also able to get into the main part of the server, still to many problems were still left. So a hasty decision was made to start over from scratch. It was found out that the main problem with all of the bugs was the structure in both the client and server.

### Sprint 4; Finishing the game.

**Day 1;** The group stared over with the code on server now slowly making an more robust and more easily accessible program in term of how it was structured. As the group had already decided what should be included in the server from the previous weeks, progress went slowly but stable.

**Day 2;** The basic function of the server was created, two programs where able to connect to it, where as previous when one connected they could start the game solo. This was no longer possible as at least two where needed to start the game.

**Day 3-4;** Work continued on the server slowly creating the basic functionalists and metodes needed on it to make the game playable. The lifting method and how the game should end was still missing.

**Day 7;**  The final function and methods needed to complete the game was created, afterwards the group looked over the server program cleaning up the code and fixing minors details ti improve it. After these where fixed it was decided the game was done.