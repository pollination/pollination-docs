# Validate model

<img src="../../.gitbook/assets/validate-model (1).svg" alt="" height="50" width="50">

Check whether the selected rooms are valid/simulate-able. Valid models should export to any of the supported BEM engines without errors. Invalid models will have their errors presented in a table with the option to select the part of the model where the error originates so that it can be fixed.

## Options

*   **Destination engine**

    The destination engine for which validation will be performed. Selecting an option here will ignore checks that are not relevant for the engine. It is recommended to use the 'Generic' option if the intention is to make a model for multiple engines.
*   **Include Warnings**

    Select to have validation run checks for cases that are not true errors but are likely still indicative of poor modeling that should be fixed. For example, small gaps between rooms, which does not make the model invalid but will result in interior boundary conditions not being assigned in cases where they are expected.
*   **Gap Distance**

    The minimum distance of a gap between rooms that is considered an intentional separation. This is only used when 'include warnings' is selected.
