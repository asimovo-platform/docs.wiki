It is recommended to read first this tutorial, that will guide you on the asset management: [Asset management](https://github.com/asimovo-platform/docs/wiki/Asset-management)

For running a simulation with your own assets, you must first upload them.
Asimovo platform uses Gazebo viewer to visualize the underlying Gazebo simulation that is running on the server part. This means that is not including a the moment the Gazebo GUI capabilities. 
For this reason is necessary to include the following part to the launch file of your world:
`gazebo_launch_node = launch.actions.IncludeLaunchDescription(`
                `launch.launch_description_sources.AnyLaunchDescriptionSource([`
                    `os.path.join(get_package_share_directory('ros_ign_gazebo'), 'launch', 'ign_gazebo.launch.py')`
                `]),`
                `launch_arguments = {'ign_args': ['-r -v1 -s --headless-rendering ' + pkg_share_dir + 'worlds/house.sdf']}.items()`
            `)`

Where the important part is the: -s --headless-rendering. Which allows to run Ignition Gazebo as a server. 

This how the full code would look:

`import launch`
`import launch_ros`
`import os`
`from ament_index_python.packages import get_package_share_directory`

`def generate_launch_description():`
    `pkg_share_dir = launch_ros.substitutions.FindPackageShare(package='house_world').find('house_world') + '/'`
  
    `gazebo_launch_node = launch.actions.IncludeLaunchDescription(`
                `launch.launch_description_sources.AnyLaunchDescriptionSource([`
                    `os.path.join(get_package_share_directory('ros_ign_gazebo'), 'launch', 'ign_gazebo.launch.py')`
                `]),`
                `launch_arguments = {'ign_args': ['-r -v1 -s --headless-rendering ' + pkg_share_dir + 'worlds/house.sdf']}.items()`
            `)`
            

    `return launch.LaunchDescription([`
        `launch_ros.actions.SetParameter(name='use_sim_time', value=True),`
        `gazebo_launch_node`
    `])`

References: [Headless rendering](https://gazebosim.org/api/gazebo/6.7/headless_rendering.html)