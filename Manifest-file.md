In this tutorial you will understand how to use Manifest Files in Asimovo

### Introduction

A manifest file in Asimovo is a metadata file that provides essential information about an asset used in a simulation environment. In Asimovo an asset can be a robot, an environment, or a component. The manifest file helps Asimovo to understand the properties, compatibility, and other details of the asset.

Here's an example of a manifest file in YAML format:

![](https://github.com/asimovo-platform/docs/blob/main/images/manifest_file_panda_arm.png)

### Explanation of Fields

   **name:** A unique identifier for the asset.

   **displayName:** A human-readable name for the asset.

   **description:** A brief description of the asset.

   **version:** The version number of the asset.

   **license:** The license under which the asset is distributed.

   **tags:** Keywords associated with the asset.

   **created, lastEdited, repackaged:** Timestamps indicating when the asset was created, last edited, and repackaged.

   **size:** The physical dimensions of the asset.

   **asset-type:** The type of asset (e.g., Robot, Environment, Component).

   **ROS-compatibility:** A list of ROS (Robot Operating System) versions compatible with the asset.

   **simulator-compatibility:** A list of Gazebo versions compatible with the asset.

   **source:** The source of the asset (e.g., Public, Private).

   **creator:** The creator or organization that developed the asset.

   **image_filenames:** A list of filenames for images representing the asset.

### How to Use a Manifest File

 **Create a Manifest File:** When creating a new asset, define its properties in a YAML file following the structure above.

 **Read a Manifest File:** To understand an asset's properties, open its manifest file and review the details.

 **Edit a Manifest File:** To update an asset's properties, edit the corresponding fields in the manifest file and update the lastEdited timestamp.

 **Compatibility Check:** Before using an asset in your simulation, check the ROS-compatibility and simulator-compatibility fields to ensure it works with your setup. This is only an indicator, actually 

 **Asset Visualization:** Use the image_filenames field to find and display images of the asset in the Asimovo UI. 
This images should be stored in a folder named asset_images. It can include screenshots from simulations showcasing the robot, environment or component, or any kind of image that represents the asset.
