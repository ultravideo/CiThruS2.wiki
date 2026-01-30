The main menu can be opened and closed by pressing ESC on the keyboard while the simulation is running. Different submenus can be opened from the sidebar to control different parts of the simulation.

## Adding new submenus

The menu can be extended through the Unreal Engine editor. You can do this to add controls for your own systems.

The main menu is dynamic and constructed by an actor called BP_MainMenuConstructor in the environment. New submenus can be added to the main menu after the simulation has started by calling the Add Submenu blueprint function on the BP_MainMenuConstructor actor. See Content/TrafficSystems/BP_TrafficControllerMenuAdder's EventGraph for an example of how to do this. Note that all submenus must have a unique name.