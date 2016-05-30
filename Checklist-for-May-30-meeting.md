This contains some questions to clarify in the meeting tomorrow.

- How should the bootstrapping of the system happen? I.e. should there be one fixed root node, which is specifically flashed that way? How do the other nodes know this route?
- What is the general industry consensus on the way this should work: Is there one server that has a CoAP (post) endpoint to receive data or should each node function as a CoAP server and provide the data there via a GET API. The first one would require to create a RPL from each sensor node, whereas with the second approach there would only be one RPL tree.
- Is there just one server or do we have to cater for multiple data receivers like different actors that do switching and other control operations based on the sensor data.
- Which ways of visualization can we provide? One way would be to open the data up to the CoAP-HTTP-Gateway group. Another option would be to use a board with some 7-segment displays or a LED coding for a sensor value or an aggregate.

## Results of the meeting
- The system should be self contained (i.e. the core function should be independent of the gateway out of the network)
- It was recommended to use a push protocol, i.e. the sensor nodes push their sensor data to any node, that wants to receive these.
    * Therefore we do need some way of service discovery to find the actors, that want to display the sensor data somehow.
    * The sensor nodes should otherwise be unaware of any logic that is applied on the sensor data (actors act and sensors don't require to act)
- Service discovery is specified by CoAP by some multicast stuff, but in our software only implemented as an server endpoint
- RPL is not limited to routing towards a sink. It is not a problem to route from one subtree into another disjunct tree.
- Visualisation should at first happen by a traffic light like led structure. Another way to visualize can be to use a pc fan, that is turned on as soon as a certain temperature limit is passed.