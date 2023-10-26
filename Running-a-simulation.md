The first step of this tutorial is to create a new simulation configuration. We recommend to read first about it: [Create new simulation configuration](https://github.com/asimovo-platform/docs/wiki/Create-new-simulation-configuration). 

**Step 1: Create a New Simulation Configuration**
1. Navigate to Simulation Configurations (you can find it on the left panel).

2. Click on [Create new simulation configuration](https://github.com/asimovo-platform/docs/wiki/Create-new-simulation-configuration).

3. In the simulation configuration, set the following parameters:

  * Name: "First simulation in Asimovo"

  * Platform configuration: ROS 2 Humble | Gazebo Fortress

4. Click on Continue.


**Step 2:  Select Assets.**

In this step, select the assets for your simulation configuration:

 * Robots: Simple red rover
 * Environments: Maze
 * Components: 
   * Navigation stack for the simple red rover
   * Convert Foxglove goal pose messages

Click on **Generate launch file** to create the launch file for your simulation.

**Step 3:  Start the Simulation**

1. Click on **Save & Start Simulation **
2. Wait for the simulation workstation to load.
3. Once the workstation is ready, you'll see the following layout:

* A terminal window at the bottom

* Foxglove on the left

* Gazebo web on the right

**Step 4: Launch the Simulation**
In the terminal, execute the following command:
`./run.sh`

This command will:

*Build the environment
*Start the Ignition server with the maze environment
*Launch the red robot inside the maze
*Initialize the Navigation stack and Foxglove bridge nodes

**Step 5: Configure Foxglove for Visualization**

1. In Foxglove, add a new 3D panel.

2. Click the Settings icon, and a configuration panel will appear on the left.

3. Under the Frame option, select "Display frame: map".

4. Under the Topics option:

 * Select the "map" option and enable it by clicking the eye icon.
 * Scroll to the bottom and enable the "robot_description" option by clicking the eye icon on the right.

That's it! You've successfully configured and started your simulation in Asimovo. Enjoy visualizing the simulation data in Foxglove.



