Welcome to the ocelot-wars wiki!


# Skateboard

### Server
* holds game state (resources and coordinates of ships and base)
* sends player states (ships see with radius 1)
* executes rounds
* client can register at server

### Client
can send low-level commands (per ship):
* move north/south/east/west
* mine/harvest
* unload