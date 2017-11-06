_Welcome to the dicegame-server wiki!_

To start the application, first download “Server.exe” and “Client.exe”, and then run the files in that order. When a client is run, it automatically connects to the server. The server allows for multiple clients to connect at once. The communication protocol used is Transmission Control Protocol (TCP). TCP is a connection-oriented protocol. As it checks for errors, it secures that all data sent arrives, and that it arrives in the same order in which it was sent.

**Features:**
Each client is assigned a unique ID automatically; the ID is an integer set to 1 plus the number of clients that have connected to the server before.
Clients can text-chat with each other using the terminal. Typing a string or character into the terminal and then pressing return key, will send that string or character to the server, which then sends it back to all clients connected.
To disconnect from the server, type “!dc” (short for disconnect) and then press the return key.
To set your status to ready for a match, type “!ready” and then press the return key.
To roll the dice, when a match has started type “!roll” and then press the return key.
If a player disconnects mid-game, the match is ended.

**Gameplay:**
A match consists of 3 rounds. Each round, every player has one roll with the dice (he/she can type “!roll” once each round). Upon rolling the dice, the turn goes to the next player. When the last player has rolled the dice thrice, the match is over and the winner is found. The winner is the player with the highest sum of the three rolls. If two or more players end up with the same amount of points, no winner is found, and instead the match is concluded a draw.
  
  

**Disclaimer**

The ticket system wasn't used, as all group members sat together in the same room while making this project, and as such just explained our problems to eachother in person. The main problems were about which features needed to be added, and using the ticket system was deemed inefficient for this.