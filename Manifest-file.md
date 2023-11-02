Understanding and Using Manifest Files in Robotics Simulation
Introduction

A manifest file is a metadata file that provides essential information about an asset used in a simulation environment. In the context of robotics simulation, an asset can be a robot, an environment, or a component. The manifest file helps users and systems understand the properties, compatibility, and other details of the asset.
Example Manifest File

Here's an example of a manifest file in YAML format:

yaml

name: "robot_arm"
displayName: "Panda arm"
description: "This is a robot arm, the model is made by Open Robotics."
version: "1.0.1"
license: "CC BY 4.0"
tags:
  - "Robot"
created: "2023-05-23T14:05:00-02:00"
lastEdited: "2023-05-23T14:16:00-02:00"
repackaged: "2023-05-23T14:16:00-02:00"
size: "0.3m*0.3m*1.15m"
asset-type: "Robot"
ROS-compatibility: 
  - "ROS 2 Humble Hawksbill"
  - "ROS 2 Galactic Geochelone"
  - "ROS 2 Iron Irwini"
  - "ROS 2 Foxy Fitzroy"
simulator-compatibility:
  - "Gazebo Fortress"
  - "Gazebo Citadel"
source: "Public"
creator: "Asimovo"
image_filenames: 
 - "1.png"

Explanation of Fields

    name: A unique identifier for the asset.
    displayName: A human-readable name for the asset.
    description: A brief description of the asset.
    version: The version number of the asset.
    license: The license under which the asset is distributed.
    tags: Keywords associated with the asset.
    created, lastEdited, repackaged: Timestamps indicating when the asset was created, last edited, and repackaged.
    size: The physical dimensions of the asset.
    asset-type: The type of asset (e.g., Robot, Environment, Component).
    ROS-compatibility: A list of ROS (Robot Operating System) versions compatible with the asset.
    simulator-compatibility: A list of simulation environments compatible with the asset.
    source: The source of the asset (e.g., Public, Private).
    creator: The creator or organization that developed the asset.
    image_filenames: A list of filenames for images representing the asset.

How to Use a Manifest File

    Create a Manifest File: When creating a new asset, define its properties in a YAML file following the structure above.
    Read a Manifest File: To understand an asset's properties, open its manifest file and review the details.
    Edit a Manifest File: To update an asset's properties, edit the corresponding fields in the manifest file and update the lastEdited timestamp.
    Compatibility Check: Before using an asset in your simulation, check the ROS-compatibility and simulator-compatibility fields to ensure it works with your setup.
    Asset Visualization: Use the image_filenames field to find and display images of the asset.

Conclusion

Manifest files are crucial for managing and understanding assets in a robotics simulation platform. By creating and maintaining accurate manifest files, users can ensure seamless integration and compatibility between different assets and simulation environments.