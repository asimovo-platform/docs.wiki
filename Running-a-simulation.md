The first step of this tutoril is to create a new simulation configuration [Create new simulation configuration](https://github.com/asimovo-platform/docs/wiki/Create-new-simulation-configuration). 

In this simulation configuration we are choosing the next configuration:

1. Name: "First simulation in Asimovo"

2. Platform configuration: ROS 2 Humble | Gazebo Fortress

Then click on **Continue**

3. Assets:
 * Robots: Simple red rover
 * Environments: Maze
 * Components: 
   * Navigation stack for the simple red rover
   * Convert Foxglove goal pose messages

Then you have to click on **Generate launch file** where you can visualize the Launchfile created by Asimovo to start the simulation.

The next step is to click on Save & Start simulation where a new screen will appear in front of you saying: Loading simulation workstation.

Please wait until is finished and your simulation workstation will be ready.

After the workstation has loaded the layout will appear:

It starts with the a terminal window below, Foxglove on the left and Gazebo web on the right.

For starting the simulation:

Please execute the next command on the terminal:
   $./run.sh

This will build the environment and start the Ignition server with the maze environment, it will also launch the red robot inside of the maze and will init the Navigation stack and Foxglove bridge nodes.

Then you can configure Foxglove to start visualizing the simulation data:
1. Add a new 3D panel and press the Settings icon, on the left it will appear a configuration panel. 
On the Frame option select Display frame:  map
On the Topics option: 
-Select the map option and press the eye
-go to the bottom and in robot_description press the eye on the right to the name




