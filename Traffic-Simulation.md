CiThruS2 currently includes simulated cars, pedestrians, and cyclists. Trams are also partially supported, but they use an unfinished model. All traffic participants obey traffic lights and yield when appropriate.

## General

Traffic controls can be found under the Traffic Simulation tab in the main menu, which can be opened with ESC. You can adjust the number of different traffic participants there and select a traffic seed. Using a specific seed will generate the same traffic every time, but by default, the seed is randomized.

You can also lock the simulation frame rate in this menu. This is useful if you want to capture data at a constant frame rate, but the simulation is too slow or unstable to stay at that frame rate the whole time. With a locked frame rate, the simulation advances at a constant time interval, which ensures that the captured data can be played back at the exact desired frame rate no matter how long it actually took to run the simulation. 

If you build CiThruS2 from source, you can access the environment in the Unreal Editor, where you can make larger adjustments to the traffic. All the traffic is managed by an actor called TrafficController. You can find it in the editor and change its settings to control what kind of cars, pedestrians, cyclists and trams are included in the simulation. You can also create your own traffic participants and connect them to the simulation here.

Cars, cyclists and trams move along an invisible graph overlaid on top of the road network. They do not use physics simulation for optimization reasons, and instead follow the graph as if moving on a rail. Pedestrians also use a graph, but they are allowed to independently pathfind between graph nodes for more realistic movement. The graphs can be visualized and edited using the keypoint editor controls, which can be accessed by right clicking anywhere inside the environment in the Unreal Engine editor, and then selecting Scripted Actor Actions -> Load Keypoints followed by Scripted Actor Actions -> Draw Keypoints. After that, the keypoints can be moved in the editor and saved using the same Scripted Actor Actions menu.

The traffic lights of each intersection are controlled by an IntersectionController actor, which manages their timing and order. It also activates and deactivates TrafficStopArea actors accordingly, which tell the traffic participants to stop in a specific area when the lights are red.

## Scenarios

A basic traffic scenario editor can be accessed from the main menu, which can be opened with ESC. After that, select the Scenarios submenu and press Open Scenario Editor. Using the editor controls, you can add an ego vehicle and simulated cars and pedestrians onto the map and then save the scenario into a file. The saved scenario will then appear under the Scenarios submenu, and you can select it from there to recreate it. By default, scenarios are saved to ~/Documents/CiThruS2/Scenarios on your computer.

## Parking

Parked cars are similarly managed by an actor called ParkingController. Parked cars are completely separate from simulated cars, as they are just static models for optimization reasons. When a car parks, it is deleted and seamlessly replaced with a static model. Similarly, when a car leaves a parking space, the static model is deleted and replaced with a simulated car.