# Selecting the Spatial Domain

The model exec workflow GUI menus begin with a map view displaying the hydrofabric and the individual catchments within it.  Users must select which catchments are to be included in the executed job.

<img width="715" alt="Initial GUI Map View" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/b29ccff4-579e-467a-847f-6c20ccd1872b">

# Configuring NextGen

The next view in the workflow GUI menus deals with the configuration of NextGen framework model formulations.  This begins with the _global_ formulation config, which is applied by default to any catchments in the selected domain that does not have its own specific formulation configuration.


## Formulation Type and Name

The first item required is a _name_ value for the formulation, for use within the framework.  Next, a selection from the available formulation _types_ must be made.

<img width="715" alt="Selecting formulation type" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/f2404571-177f-48e4-a50a-1f8bde411428">

For this walk-through, we select the **MultiBMI** formulation type.  This allows us to combine nested BMI modules to form a composite model formulation for the catchment(s) to which this **MultiBMI** formulation is applied.


