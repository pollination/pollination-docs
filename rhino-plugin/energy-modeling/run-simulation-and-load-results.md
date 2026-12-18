---
description: Run a new energy simulation from Grasshopper and review the HTML report
---

# Run Simulation and Load Results

{% hint style="info" %}
Starting with the 2027 release, Pollination cloud simulations are no longer supported from the Pollination Rhino plugin. For models built with the Rhino plugin, setting up and running simulations through the Grasshopper interface is the only supported workflow.
{% endhint %}

{% hint style="warning" %}
The `PO_RunSimulation` command and the `PO_Panel` are deprecated. Use the Grasshopper workflow below to set up and run simulations.
{% endhint %}

## Before you start

* Make sure your Rhino model is ready for energy simulation, including program types, construction sets, HVAC systems, and energy settings.
* For daylight simulation, ensure the sensor grid is added to the model.

{% file src="Run_Energy_Simulation.gh" caption="Download the Grasshopper sample file for energy simulation" %}

## Step 1: Bring the rooms or model from Rhino into Grasshopper

Open a new Grasshopper definition and add one of the following components to get your model from Rhino:

* **PO Room** — gets the rooms from the Rhino model.
* **PO Model** — gets the whole model from Rhino.

Use **PO Model** for a full energy simulation, or **PO Room** when you only want to simulate specific rooms.

![Get Model from Rhino](20261217-2303-56.4709140.gif)

## Step 2: Set up the simulation run

1. Add the [Setup Runs](../../grasshopper-plugin/grasshopper-user-interface/components/Setup_Runs.md) component.

![Setup Runs](image.png)

2. Click the "Get a recipe" to open the recipe list, and select the energy simulation recipe you want to run.

![Get Energy Simulation Recipe](20261217-2255-22.8146288.gif)

3. Connect the output of **PO Model** to the model input of **Setup Runs**.
4. Fill in any other required inputs, which are the inputs that start with an underscore (`_`).

![Setup Runs](20261217-2300-04.4362178.gif)

## Step 3: Run the simulation

Connect the **run** output of Setup Runs to the **runs** input of the [Pollinate](../../grasshopper-plugin/grasshopper-user-interface/components/Pollinate.md) component. This creates a new study for the run and starts the simulation. Connect the **study** output of Pollinate to the [Check Study Status](../../grasshopper-plugin/grasshopper-user-interface/components/Check_Study_Status.md) component to monitor and load the completed study.

![Run local simulations](20261217-2310-17.6519444.gif)

## Step 4: Load and review the results

Connect the **finished_run** output of Check Study Status to the [Check Run Results](../../grasshopper-plugin/grasshopper-user-interface/components/Check_Run_Results.md) component, and connect the resulting assets to the [Load Assets](../../grasshopper-plugin/grasshopper-user-interface/components/Load_Assets.md) component to load them. The energy simulation results include an HTML report that you can open in your browser to review the simulation.

![Load results](20261217-2313-45.9288167.gif)

# Setup a daylight simulation

![Daylight Simulation Example](image-1.png)
{% file src="Run_Daylight_Simulation.gh" caption="Download the Grasshopper sample file for energy simulation" %}
