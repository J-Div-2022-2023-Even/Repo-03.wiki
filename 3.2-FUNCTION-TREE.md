```mermaid
graph LR
A[Semi-autonomous bot] -- Functions for success ----> B[1. Travel from A to B];
A --Functions for success --> C[2. Stay at B];
A --Functions for success---> D[3. Travel back to A];
B --necessary conditions--> E[1.1 Wheels need to move slowly ahead];
B --> F[1.2 Direction of the bot should be towards B];
B ---> G[1.3 The bot should not tilt];
B --->H[1.4 Has to have a switch to start moving];
C--->I[2.1 Stop at point B];
C--->J[2.2 unload the weight];
C--->K[2.3 set the bot ready to go to A];
D--->L


