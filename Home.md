_Welcome to the dicegame-server wiki!_

To start the application, first download Server.exe and Client.exe, and then run the files in that order. When a client is run, it automatically connects to the server. The server allows for multiple clients to connect at once. The communication protocol used is Transmission Control Protocol (TCP). TCP is a connection-oriented protocol. As it checks for errors, it secures that all data sent arrives, and that it arrives in the same order in which it was sent.

**Features:**
Each client is assigned a unique ID number automatically; the ID number is an integer set to 1 plus the number of clients that have connected to the server before. This is used for the gameplay later.
Users can chat with each other using the terminal. Typing a string or character into the terminal and then pressing the return key, will send that string or character to the server, which then sends it back to all clients connected. This is called a broadcasting server.
To disconnect from the server, the user can type `!dc` (short for disconnect) in the terminal and then press the return key.
To be able to join a match, the user has to set his status to ready, which is done by typing `!ready` and then pressing the return key.
To roll the dice, when a match has started, the user has to type `!roll` and then press the return key.
If a player disconnects in the middle of a game, the match is ended and the remaining players will have to start a new game.

**Gameplay:**
A match consists of 3 rounds. Each round, every player has one roll with a dice (the player can type `!roll` once for each round). Upon rolling the dice, the turn goes to the next player. When the last player has rolled the dice thrice, the match is over, and the winner is found. The winner is the player with the highest sum of the three rolls. If two or more players end up with the same amount of points, no winner is found, and instead the match concludes in a draw.

![](https://raw.githubusercontent.com/Andrugles/dicegame-server/master/sequence-diagram.png)
_Sequence diagram showing the basics of how our server and client network works_

**Disclaimer**

The ticket system wasn't used, as all group members sat together in the same room while making this project, and as such just explained our problems to each other in person. The main problems were about which features needed to be added, and using the ticket system was deemed inefficient for this.