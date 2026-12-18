---
description: Run a new daylight simulation from Grasshopper and visualize the results
---

# Run Simulation and Visualize Daylighting Results


{% hint style="info" %}
Starting with the 2027 release, Pollination cloud simulations are no longer supported from the Pollination Rhino plugin. For models built with the Rhino plugin, setting up and running simulations through the Grasshopper interface is the only supported workflow.
{% endhint %}

{% hint style="warning" %}
The `PO_RunSimulation` command and the `PO_Panel` are deprecated. Use the Grasshopper workflow below to set up and run simulations.
{% endhint %}

## Before you start

* Make sure your Rhino model is ready for daylight simulation, including [modifiers](assign-modifiers.md) and [modifier sets](assign-modifier-sets.md).
* Add at least one [sensor grid](add-sensor-grid.md) for grid-based simulations and/or a [view](add-view.md) for view-based simulations.

![Daylight Simulation Example](image-1.png)

{% file src="Run_Daylight_Simulation.gh" caption="Download the Grasshopper sample file for daylight simulation" %}

## Step 1: Bring the rooms or model from Rhino into Grasshopper

Open a new Grasshopper definition and add one of the following components to get your model from Rhino:

* **PO Room** — gets the rooms from the Rhino model.
* **PO Model** — gets the whole model from Rhino.

Use **PO Model** for a full daylight simulation, or **PO Room** when you only want to simulate specific rooms. The sensor grids and views added in Rhino are included with the model.

## Step 2: Set up the simulation run

1. Add the [Setup Runs](../../grasshopper-plugin/grasshopper-user-interface/components/Setup_Runs.md) component.
2. Click the "Get a recipe" to open the recipe list, and select the daylight simulation recipe you want to run, for example, annual-daylight.
3. Connect the output of **PO Model** to the model input of **Setup Runs**.
4. Fill in any other required inputs, which are the inputs that start with an underscore (`_`). For example, annual-daylight requires a weather file (`_wea`).

## Step 3: Run the simulation

Connect the **run** output of Setup Runs to the **runs** input of the [Pollinate](../../grasshopper-plugin/grasshopper-user-interface/components/Pollinate.md) component. This creates a new study for the run and starts the simulation. Connect the **study** output of Pollinate to the [Check Study Status](../../grasshopper-plugin/grasshopper-user-interface/components/Check_Study_Status.md) component to monitor and load the completed study.

## Step 4: Load and visualize the results

Connect the **finished_run** output of Check Study Status to the [Check Run Results](../../grasshopper-plugin/grasshopper-user-interface/components/Check_Run_Results.md) component, and connect the resulting assets to the [Load Assets](../../grasshopper-plugin/grasshopper-user-interface/components/Load_Assets.md) component to load them. Then connect the loaded results to a visualization component to visualize the daylight results in Rhino. Double-click the result mesh to adjust the legend parameters.
