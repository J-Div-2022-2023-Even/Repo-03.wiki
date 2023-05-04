## Functions of Semi-Autonomous bot ##

| Sl.No | Functions form user perspective | Functions from designer perspective |
| ------------- | ------------- | ------------- |
| 1  | Bot should move steadily on the rope | Bot travels from A to B |
| 2  | Bot should not tilt | Bot stops at the midway |
| 3  | Bot should unload the load smoothly |   Bot drops a load when the command is given|
| 4  | The sensors need to identify if it is stopping for an object or endpoint of the rope |  Bot stops when it nears an object|
| 5  | Bot should not slip off the rope | Travels to the endpoint of the rope in either direction|
| 3  |  | Bot comes back to its original position after work is done|
 ### 1. Travel from A to B ###
- Wheels need to move slowly.
- The direction of the bot should be towards B.
- The bot should not tilt.

### 2. Stay at B  and drop the load ###
- Stop at B.
- Unload the load.
-  Set the bot ready to go to A.
- Sensors need to detect the endpoint.

### 3. Travel back to A ###
- Reverse the wheel direction.
-  Move towards A.
- Should not slip while moving or tilt.