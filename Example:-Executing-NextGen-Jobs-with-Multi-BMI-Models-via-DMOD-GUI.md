# Selecting the Spatial Domain

The model exec workflow GUI menus begin with a map view displaying the hydrofabric and the individual catchments within it.  Users must select which catchments are to be included in the executed job.

<img width="715" alt="Initial GUI Map View" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/b29ccff4-579e-467a-847f-6c20ccd1872b">

# Configuring NextGen

The next view in the workflow GUI menus deals with the configuration of NextGen framework model formulations.  This begins with the _global_ formulation config, which is applied by default to any catchments in the selected domain that does not have its own specific formulation configuration.

## Formulation Type and Name

The first item required is a _name_ value for the formulation, for use within the framework.  Next, a selection from the available formulation _types_ must be made.

<img width="715" alt="Selecting formulation type" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/f2404571-177f-48e4-a50a-1f8bde411428">

For this walk-through, we select the **MultiBMI** formulation type.

## Adding 1st Nested BMI Module

Using **MultiBMI** allows us to combine nested BMI modules to form a composite model formulation for the catchment(s) to which this **MultiBMI** formulation is applied.  We add these individual modules in the *Modules* subsection.

<img width="715" alt="Clicking on the add module button" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/b3f62858-d257-45fb-9239-8020edb8d6ce">

This then gives us a nested config menu that essentially works the same way as the outer formulation config menu.  Here, for the first module, we will select *NoahOWP*.

<img width="715" alt="First nested BMI module selection: NoahOWP" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/80ef2613-7ad7-476a-9d27-d78fb9c5ea36">

### Mapping Variables with Different Names

As discussed [here](https://github.com/NOAA-OWP/ngen/wiki/Formulations-and-BMI#optional-parameters), NextGen formulation configs support a `variables_names_map` parameter.  This defines correspondences between different variables, in either the framework or the individual BMI modules, that represent the same value.  

<img width="715" alt="Expanding the Variable Names Map" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/b013fab3-2efc-4d28-9f91-3d6d8d8488f6">

The DMOD model exec GUI populates several of these automatically, though the config can also be manually adjusted if necessary.

<img width="715" alt="Prepopulated variable mappings for NoahOWP" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/1d3cbea0-b6ed-4e8e-b259-8d17c5e8a1b0">

#### Why Variable Mapping Matters
This mapping is important when configuring BMI formulations, especially multi BMI formulations. One BMI module may not refer to the same actual value (e.g., temperature) using *EXACTLY* the same name as the framework, or as another BMI module used in the same multi BMI formulation (e.g., **SFCTMP** versus **land_surface_air__temperature**).  

## Adding 2nd Nested BMI Module

With the first nested module added, we will now add a second.

<img width="715" alt="Adding the next nested BMI module" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/0c2911bb-e76d-42fa-9032-9cb517b88f6d">

For this formulation, we will build a composite formulation that combines the capabilities of NoahOWP with the CFE module.

<img width="715" alt="Selecting CFE as the 2nd nested Module" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/178667b2-4b5a-443e-a4e0-3fe7b4cad40b">

### Optional:  Configuring CFE Parameters

The BMI specification requires modules support an *initialization config* file, which the module uses to [initialize itself via the BMI function of the same name](https://bmi.readthedocs.io/en/stable/#initialize).

However, some OWP-developed modules also support setting these parameters via NextGen's realization config file directly.  As a result, supported module params can optionally be configured via the DMOD GUI (though we do not do so in this example).

<img width="715" alt="Configurable CFE Params" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/0e8f2773-109e-426d-9521-2734d84575c6">

## Adding N-th Nested BMI Module

This example only added these two BMI modules - NoahOWP and CFE - to create this multi BMI formulation.  However, there is not a strict limit on how many modules can be combined, except for what module types are available.

## Optional:  Adding Catchment-Specific Formulations

We now have a complete formulation config constructed for the *global* formulation.  But recall that this applies to catchments in the selected domain that do not have individual formulation configurations.  

If desired, we can now begin adding individual catchment formulation config entries.  The config components work the same way as for the *global* config, except that there is also a field to specify **catchment id**.

<img width="715" alt="Adding a catchment-specific formulation" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/0d3756d6-69fb-4d4a-98d6-f6b69e710c86">

# Select Time Parameters

The last items to configure are the time parameters for the simulation, including the begin and end of the simulation, as well as the time step size.

<img width="715" alt="Model exec time params" src="https://github.com/NOAA-OWP/DMOD/assets/37884615/2d34b694-7b4f-4892-8b16-c9130b0127fc">


