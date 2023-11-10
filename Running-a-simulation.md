The first step of this tutorial is to create a new simulation configuration: [Create new simulation configuration](https://github.com/asimovo-platform/docs/wiki/Create-new-simulation-configuration). 

&nbsp;
### Step 1: Create a New Simulation Configuration
1. Navigate to Simulation Configurations (you can find on the left panel).

2. Click on [Create new simulation configuration](https://github.com/asimovo-platform/docs/wiki/Create-new-simulation-configuration).

3. In the simulation configuration, set the following parameters:

  * Name: "First simulation in Asimovo"

  * Platform configuration: ROS 2 Humble | Gazebo Fortress

4. Click on Continue.

<img src="https://github.com/asimovo-platform/docs/blob/main/simulation_images/name_simconfig.png"  width="830">


&nbsp;
### Step 2:  Select Assets.

In this step, select the assets for your simulation configuration:

 * Robots: Simple red rover
 * Environments: Maze
 * Components: 
   * Navigation stack for the simple red rover
   * Convert Foxglove goal pose messages

Click on **Generate launch file** to create the launch file for your simulation.


<img src="https://github.com/asimovo-platform/docs/blob/main/simulation_images/assets_selected.png"  width="830">

&nbsp;
### Step 3:  Start the Simulation

1. Click on **Save & Start Simulation**
2. Wait for the simulation workstation to load.
3. Once the workstation is ready, you'll see the following layout:
 * A terminal window at the bottom
 * Foxglove on the left
 * Gazebo web on the right

&nbsp;
### Step 4: Launch the Simulation
In the terminal, execute the following command:

`./run.sh`

This command will:

  * Build the environment
  * Start the Ignition server with the maze environment
  * Launch the red robot inside the maze
  * Initialize the Navigation stack and Foxglove bridge nodes

<img src="https://github.com/asimovo-platform/docs/blob/main/simulation_images/layout.png"  width="830">

&nbsp;
### Step 5: Configure Foxglove for Visualization

1. In  Foxglove, add a new 3D panel.

2. Click the cog icon (settings) in the top right corner of the panel. The panel settings tab will appear on the left.

3. Under the Frame option, select "Display frame: map".

4. Under the Topics option:

  * Navigate to the "map" topic and enable the visualization of the map by clicking the eye icon.

  * Scroll to the bottom and enable the "robot_description" option by clicking the eye icon on the right to to visualize the URDF model of the red rover.

5. Under the Publish option, change the topic to "/goal_pose_foxglove"

&nbsp;
### Step 6: Open Gazebo viewer
To ensure the Gazebo web viewer works correctly on the Asimovo platform, follow these steps:

   1. Close the "gz-web" tab.

   2. Reopen it by clicking "Tools" on the top panel and selecting Gazebo.

&nbsp;
### Step 7: Control your Red Rover
1. In Foxglove, select the arrow on the right, then drag and select the "Publish pose" option, as shown in the picture. 
2. Use the arrow to specify the direction and position where you want to move the robot.
3. Try to complete escape from the maze!
<img src="https://github.com/asimovo-platform/docs/blob/main/simulation_images/publishposeresized.png"  width="830">

&nbsp;

<img src="https://github.com/asimovo-platform/docs/blob/main/simulation_images/send_pose.png"  width="830">


&nbsp;
### Step 8: Finish simulation
1. On the top bar, select End simulation.
2. Choose whether you want to save the results or simply end the simulation.

<img src="https://github.com/asimovo-platform/docs/blob/main/simulation_images/saveresults.png"  width="830">

&nbsp;

That's it! You've successfully configured and started your simulation in Asimovo.

&nbsp;
### Video Demonstration

For a visual walkthrough of this tutorial, watch our video here: [How to start a simulation in Asimovo](https://www.youtube.com/watch?v=-qyBzdm1bbg).

### Next tutorial - [Results](https://github.com/asimovo-platform/docs/wiki/Results)
See our next tutorial about your Results. This tutorial will make you familiar with how to view, use and download the results in the Asimovo RoboDevOps Cloud Platform.

&nbsp;
---

We hope you enjoyed this tutorial and learned useful information about the Asimovo RoboDevOps Cloud Platform. To get started using the platform please go to [https://asimovo.com/getting-started](https://asimovo.com/getting-started/). For more information please visit our website [https://asimovo.com](https://asimovo.com) or contact us by email on [info@asimovo.com](info@asimovo.com).
