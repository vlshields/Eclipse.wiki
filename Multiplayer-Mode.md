## Overview

In some ways, Eclipse was designed to be a digital board game (if you will) rather than a video game. The multiplayer feature was implemented in the hopes of recreating a board game feel as closely as possible. It is not a competitive online arena with remote servers and skill ranks, but it is a fun way to pass time with a friend. 

A player can be either the host or join a host's game. The host always plays as the Light army, which means they make the first move. When a player selects "Host Game", Eclipse will create a local server and player1 will automatically connect.
<img width="2560" height="1440" alt="hostgame" src="https://github.com/user-attachments/assets/e2d0d49f-8371-4fec-bb8f-2958a8832ba9" />

The UI will then display your local server IP and a game code.
<img width="2560" height="1440" alt="gamecode" src="https://github.com/user-attachments/assets/b2fff398-063a-4557-94f7-b92b857f0c95" />

Player1 can then share the server IP and game code with Player2, who is presumably in the same physical location as Player1. Player2, who has selected "Join Game" will then enter the given IP and code:
<img width="2560" height="1440" alt="enter_ip" src="https://github.com/user-attachments/assets/e168f62f-2f76-42aa-9d42-af53cc885136" />

Please give multiplayer a try and let me know if you run into any issues!

**Edit: The game code in the third screenshot should say 1502 not 1509. Also, apologies for the stretched images, I am not sure why that's happening**

## Troubleshooting

**What to do if there as a refused to connect error?**
1) Ensure you and your opponent are on the same network. Also, check if there are any firewall rules that me be preventing local discovery. 
2) The port defaults to 12345; there's no need to provide a port number when prompted to enter the host server's IP address.
3) Both Windows and MacOS may require explicit permission to allow Eclipse to access the local network. You can simply select "yes" and restart the server.

