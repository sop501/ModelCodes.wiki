a trainbench mark metamodel. generates both valid and invalid sets of models
A train route can be defined by a set of sensors. Sensors are composed of track elements which can be either track segments (with a specific length) or switches. A route can also be associated with switch positions which describe
the required state of a switch belonging to the route. Different route definitions can specify different
states for a specific switch.
model elements are
Route, sensors, semaphores,track elements, segments, switches, position

constraints
1) ConnectedSegments: Each sensor should have at most 5 segments++ connected to it
2) PosLength: the length of a segment should be positive
3) RouteSensor: All sensors associated to a switch that belongs to a route must also be directly associated to the same route
4) SemaphoreNeighbour: routes connected through sensor and track elements have to belong to the same semaphores
5) SwitchSensor: every switch must have at least one sensor connected to it
6) SwitchSet: the entry semaphore of a route should only show GO if all the switches associated with the route are in the position prescribed by the route
7) 
