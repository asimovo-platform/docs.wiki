The first step of this tutorial is to create a new simulation configuration [Create new simulation configuration](https://github.com/asimovo-platform/docs/wiki/Create-new-simulation-configuration). 

**Step 1: Create a New Simulation Configuration**
1. Navigate to Simulation Configurations (you can find on the left panel).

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

1. Click on **Save & Start Simulation**
2. Wait for the simulation workstation to load.
3. Once the workstation is ready, you'll see the following layout:

   * A terminal window at the bottom

   * Foxglove on the left

   * Gazebo web on the right

**Step 4: Launch the Simulation**
In the terminal, execute the following command:
`./run.sh`

This command will:

 * Build the environment
 * Start the Ignition server with the maze environment
 * Launch the red robot inside the maze
 * Initialize the Navigation stack and Foxglove bridge nodes

**Step 5: Configure Foxglove for Visualization**

1. In  Foxglove, add a new 3D panel.

2. Click the cog icon on the top right corner of the panel, the panel settings tab will appear on the left:

3. Under the Frame option, select "Display frame: map".

4. Under the Topics option:

   * Navigate to the map topic and enable the visualization of the map by clicking the eye icon.

   * Scroll to the bottom and enable the "robot_description" option by clicking the eye icon on the right. This will allow to visualizer the URDF model of the red rover.

5. Under the Publish option, change the topic to "/goal_pose_foxglove"

**Step 5: Open Gazebo viewer**
Right now for Gazebo web viewer to work properly on the Asimovo platform it is necessary to close the initial layout tab gz-web and open it again. After you close the gz-web tab you can open it by pressing Tools on the top panel and selecting Gazebo.

**Step 6: Control your red rover**




This feature is until development and will be fixed soon! 



That's it! You've successfully configured and started your simulation in Asimovo.



