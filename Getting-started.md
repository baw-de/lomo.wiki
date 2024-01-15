Here we will explain the necessary steps to setup a new simulation. When starting **LoMo** a default case is loaded. It is necessary to adjust all parameters to fit the own use case.

## Parameters
All parameters which are necessary for a **LoMo** case are devided in four different sections. A new simulation can be set up by going over the parameter sections from top to bottom. A tooltip with addtional information is shown if you move and hold the mouse cursor on a parameter name. A full list of all parameters and their discription can be found can be found in the `Help > Parameters` menu.

For simple data types, data can be entered directly into the form. For complex data types, click the `...` button to show a popup window with table data. The window will disapper when you click somewhere else on screen. The window can also be dettached from the **LoMo** main window by dragging it. A dettached window has to be closed manually by clicking the `x` button in the upper left corner. To edit a table value, double click on the value. You have to confirm your input by pressing the `Return` key. To cancel input, just click somewhere else in the pop window. Using the `Add` button, a new row is appended to the table. When a value is entered in the first column, the table is sorted automatically. This simplifies inserting a new row at any position in the table. With the `Delete` button, the highlighted row is deleted.

### Lock chamber & ship
In the first section the lock chamber and water levels are discribed. In addition the ship size and position is given by defining the cross section area displaced by the ship for different positions in the longitudinal direction of the chamber. In the simulation, the displaced cross section at each computational node is found by linear interpolation from the given data. Finally, bounds for the computation of the ship force can be defined. This is useful, if the chamber is occupied by multiple ships and only the forces acting on one ship should be computed. If `NaN` is given the bounds are set to zero and chamber length, respectively.

### Filling
**LoMo** supports filling via one or multiple filling elements. The filling elements can be added, copied or deleted in the `Edit` menu. To change the type of a filling element, first add the element with the correct type with `Edit > Add filling element`. Afterwards select the old filling element from the dropdown `Filling element` in the parameters list and select `Edit > Delete filling element`.

The following filling types are available:
* Rectangular sluice gate
* Segment gate (Opening velocity)
* Segment gate (Opening angle)
* Generic gate
* Saving basin
* [[Custom sources from file|Custom sources]]

Depending on the chosen filling type, different parameters have to be given. The two different `Segment gate` types are the same beside the definition of the `A*mue` values. With the type `Saving basin` a saving lock can be build. To support building a saving lock tuse the saving lock desinger from the `Help > Design saving lock...` menu. The `Custom sources from file` type allows to define time dependent mass and momentum sources anywhere in the lock chamber. Each filling element can get a custom name. Choose the filling element from the `Filling element` dropdown in the parameters list and just type in the new name in the dropdown field.

### Numeric parameters
In this section parameters can be defined which influence the numerical solution of the shallow water equations. 

### Miscellaneous
Here you can define an author name and a description of the **LoMo** case. The data is used when [[exporting images and results|Export data]].

## Simulation
The simulation is started by clicking the `Calc` button or by pressing the `Return` key when you are editing a simple data type. When the simulation is finished an ouput is shown in the console section of the **LoMo** GUI. The results can be [[compared with results from previous simulations or with imported data|Compare results]].

## Save and export
You should always remember to save your current case to an [[XML case file]]. Otherwise all data is lost when exiting **LoMo**. 

In addition the current chart can be exported to image file and the results can be exported to plain text files. See '[[Export data]]' for more details.