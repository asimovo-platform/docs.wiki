This tutorial will teach you how to manage your assets. You will learn how to upload your own assets to the Asimovo platform, how to modify them, and how to combine them.

&nbsp;
### Upload new asset
To upload a new asset to the Asimovo platform, follow these steps:

  1. Navigate to the corresponding asset page, as described in the [Workstation](https://github.com/asimovo-platform/docs/wiki/Workstation), which includes Robots, Environments, and Components.

  2. On the asset page, click on "Add Robot/Environment/Component."

  3. Choose the "Upload" option.

  4. This action will open a window that will guide you through the process of uploading your asset. You need to provide a name for your new asset and select the file or folder that comprises your asset.

  5. When you upload a new asset, a new Manifest file is automatically created. It is recommended to edit this Manifest file to configure your asset further. You can learn how to use a Manifest file in this [tutorial](https://github.com/asimovo-platform/docs/wiki/Manifest-file). 

Now that you have successfully uploaded your asset, you can proceed to create a Simulation configuration, add this asset to it, and start a simulation.

### Video Demonstration

For a visual walkthrough of how to upload an asset, watch our video here: [How to upload your own assets to Asimovo](https://www.youtube.com/watch?v=pBoZC8mUq6g).

&nbsp;
### Save asset to the Asset library (This feature is not available yet)

The assets that you upload are only available in your Workstation by default. However, you have the option to make them available in the Asset Library as well. To do so, click on the details menu of an asset and select Save to Library.


After clicking on Save to Library a window opens where you can select to which asset type you want to upload your asset and set the asset version. Optionally, you can add a description about your asset as well.


&nbsp;
### Modify asset
You can modify assets that are downloaded to your Workstation by navigating to the location of the file you want to change. You can do this by going to the page detailing your asset, once there click on *Open file location* and you will be navigated to the location of your asset in a file browser.

<img src="https://github.com/asimovo-platform/docs/blob/main/images/edit_asset.png"  width="830">

&nbsp;
You have multiple options for editing the file. You can either use a simple file editor, or you can also access a well functional code editor.


Once you've finished with editing a file, make sure to save it.
If you would like to apply your changes to the asset located in the Asset library you have to apply your modifications there too by uploading the modified asset.

Another way of modifying an asset is instead of modifying the files in the platform you can modify them locally and upload the new version to your Workstation.

If you have modified an asset inside a running simulator instance make sure to migrate changes to the asset located in your Workstation. The reason for this, is that the assets made available in your simulation instance are copies of the assets available in your Workstation and the changes you apply in one place won't be directly applied in the other

&nbsp;
### Combine assets
It is possible that you want to combine parts from two assets. For example you have a robot to which you would like to add a camera sensor you've found on another robot in the asset library.

In order to do this, first, make sure to have both assets available in your Workstation. Then, you can open the files of the two different assets from which you would like to merge parts. The modular view of the file/code editor makes it possible to open multiple windows next to each other. Then, you can simply copy-paste code from one file to another.
After finishing with the modifications don't forget to save your modified asset.

&nbsp;
### Share assets (This feature is not available yet)

The Asimovo RoboDevOps Cloud Platform allows you to share your assets with specific people, with designated groups of people (e.g. with your company), or be made publicly available.

Sharing means that the asset is made available in Asset Libraries accessible only by the designated people associated with the Library. For example, there is an Asset Library associated with your Workstation, to which you can invite other users. Similarly, there is a public Asset Library, for any assets you choose to share publicly.


&nbsp;
---

We hope you enjoyed this tutorial and learned useful information about the Asimovo RoboDevOps Cloud Platform. To get started using the platform please go to [https://asimovo.com/getting-started](https://asimovo.com/getting-started/). For more information please visit our website [https://asimovo.com](https://asimovo.com) or contact us by email on [info@asimovo.com](info@asimovo.com).