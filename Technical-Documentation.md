# The unity engine
Unity is a development environment that supports 2 major development assets, the unity editor and scripting. The editor is more focused on the design view of the project, while as the scripting is focused on the behavior of  the objects.

# The unity editor

Regarding the Remote_VR-Config project the editor has been mainly used to create gameobject prefabs, and insertion of static game objects, such as the NetworkManager. The editor also allows to associate components (such as scripts) to the gameobject or prefab. If a script is associated as a component to a gameobject, it is possible to link other component, gameobject or prefab references to a script’s input argument.

# Player prefab structure
Each type of player (defined by sensors) is required to have its own prefab in order to be instantiated correctly by the NetManager. The player prefab is required to have a script component associated to it (ObserverSensor Script) in order to manage input movement from the keyboard. This script will also be associated to a NetworkView component, meaning it is responsible for transmitting the transform data to the network.

The player prefab also must have the RiftController prefab associated as his first children. This is due to the user’s choice to use the occulus rift as a visualization method. The remaining children are the prefabs necessary for the sensor to function with unity.

![Figure 1 - Player prefab structure](_readmeassets_/diagram_1)

# Resource structure
The Resource folder is dedicated to hosting prefabs or materials to be used to instantiate game objects at runtime. At the current time it only hosts the necessary resources to instantiate the bullet gameobject.

# Scripting in unity
Scripting is vital to the Remote_VR-Config project and the language used in the project is c#. This is useful for instantiation of game objects (some represent players) at runtime and dictating the object’s behavior according to the current status.

# Instantiating gameobjects
Typically the script has a parameter associated by the editor which connects to a gameobject prefab with all the necessary childs and components associated to it. A new game object is then instantiated (the game object’s prefab children are also instantiated as children to the game object). This gameobject can represent a player controller.

# Controlling the objects behavior
The unity scripting API supports a set of routine calls. for example start() is useful to set initial instantiation values. This was proven very useful during the network integration of the project (multiplayer integration phase) , (ex. using the routine calls onServerConnect() ).

# Interacting with other game objects in the same client
The easiest way to interact with a different gameobject than the one that hosts the script is finding the gameobject in question through a tag, id or name, and calling a public function on it (this is the easiest way due to easy to use tags, a group of different game objects can have the same tag ex:’PLAYER_CONTROLLER’).

Interacting with game objects in a different client (RPCs)
This is a more delicate procedure. and involves remote procedure calls. This implies that the client is connected to a network, and that both the gameobject that hosts the script and the game object it is trying to communicate with have associated NetworkView type components. The RPC works by using the NetworkView of the receiving game object to call the function based on its name (parsed by string). Input arguments can be sent.

# Problems encountered using RPCs
* ## no return is supported:  
If a return value is necessary this can be achieved by implementing a secondary RPC in the initial sender gameobject, and calling it on the initial receiver RPC function

* ## NetworkView type objects cannot be parsed as arguments in the RPC.
This poses a problem,particularly on the scenario above because the initial sender cannot send its own NetworkView as the input, therefore the initial receiver must find a way to discover who sent him the RPC call. The easiest way is to send a NetworkViewID type object, and generate a NetworkView instance from there.

* ## RPC call is sent to wrong receivers.
	In some occasions we have verified that although the RPC call is associated with a particular NetworkView, which is unique for each game object (even if in different clients), sometimes the RPC call is sent to other instances of the same type object. The solution is a verification of the NetworkView receiver, if it belongs to the client it has arrived at the correct receiver.

# Other implementation problems encountered:
* ## excessive bandwidth used
	This was due to unnecessary RPC calls as well but mainly due to the sharing of the visualization of the leap motion hands throughout the players. The hands are created and destroyed dynamically several times a second, so this makes for a high traffic rate in the network. Therefore the client using the leap motion controller is the only one that visualize the hands.
* ## round timer synchronization.
	The method used for timer synchronization is not 100% accurate, since it is only synchronized once and relies on processor frequency for the countdown system. Since not all processors work at the same frequency, different execution environments can create a gap between player’s timers. This was implemented this way to reduce network traffic.
	
* ## bullet’s direction
	Several setbacks were encountered while developing the first person shooter system for the leap motion controller. The most significant one was the determination of the direction of the bullet. This was supposedly done by extracting the value of the tip of the index finger’s position, multiplying it by a constant (speed factor) and setting it as the velocity of the bullet.
However since the finger was the bottom child in a hierarchy of several game objects the extracted value was only a relative value, and not the fingertips’ actual position. The solution to this was not perfectly accurate, but relatively works. The scaled value is extracted in a vector and is multiplied by the gameobject’s parents scale constants.



