# Export your First Model

Preparing a Revit model for energy simulation can be a complex task. We designed this plugin to help you navigate that process one step at a time, breaking down the technical hurdles into manageable milestones. This hands on tutorial walks you through the process of exporting a simulation-ready model from your Revit model. If you are looking for a shorter demo, [see the demo page](../pollination-revit-plugin-demos.md).

## Getting Started Checklist <a href="#getting-started-checklist" id="getting-started-checklist"></a>

Here is a short checklist before getting started with this tutorial:

1. If you haven't already installed the Revit plugin, you need to [download and install the plugin](../../getting-started/free-trial-of-pollination-products.md#downloading-the-installers) on your computer.
2. If you have already used the 30-day trial period, you need to [buy a license](../../getting-started/buying-pollination-products/). See [this page](../core-concepts-and-best-practices/managing-pollination-revit-license.md) for managing the Pollination Revit license.
3. If you will be using a license from a Pollination organization, ensure you have been added to the correct license pool. [See this page for more information](../../getting-started/account-setup/managing-license-pools.md).
4. We will use the Revit Advanced Sample model for this tutorial. If you don't have the sample model, you can download it from [this page](https://drive.google.com/drive/folders/1sUdlhcai6RS7IMr-_WjC1orQqesrm6lT?usp=sharing) for different versions of Revit.

## Revit plugin components

The Pollination Revit Plugin consists of three main component. It starts with the **Pollination Tab** in Revit, which communicates through the **Revit Connector** to the **Model Editor**.

<figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

## Understanding the typical export process

Image below shows the typical workflow of exporting a model from Revit.

<figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

Once you open the Pollination Revit plugin by clicking on the **Export Model** button, you will follow these steps to build our model:

### Step 1: Load Rooms/Spaces

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

In the first step we will load Revit rooms, spaces, or areas into the Model Editor. This step includes reviewing the rooms in the Model Editor and fixing any visible or hidden issues in the model with the help of Model Editor commands. At the end of this step we will have a valid model that consists of all the extruded Pollination rooms.

### Step 2: Add Roofs

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

In the second step, we will load the roofs from Revit and add them to the Model Editor. You only want to export roofs if they are slanted roofs or have a different height than the default floor extrusion height. In most models, you will need to perform some clean up on the roofs in the Model Editor to ensure they align with the room boundaries and remove any unwanted holes or overlaps.

### Step 3: Add Windows & Doors

<figure><img src="../../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

In the third step, we will load the openings from Revit and add them to the model inside the Model Editor. We will see how to customize the frame thickness and the type of the curtain panel before adding them to your model. At the end of this step we will have a full valid model with the sloped roofs and all the windows and doors.

### Step 4: Add Shades

<figure><img src="../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

In the fourth step, we will load any the necessary Revit elements as shading objects.

### Step 5: Export Model

<figure><img src="../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

Finally, we will head to the Export panel to send your model to your simulation engine of choice. Pollination supports a growing list of software, and we are continually working on adding new ones. If you don't see your energy modeling software of choice here, feel free to reach out to us to discuss possibilities.
