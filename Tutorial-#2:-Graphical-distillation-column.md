In this example, you will learn the basics of setting up a simulation using OpenFMSL. We will use the Benzene/Toluene/Xylene property data provided in the example project. 

>**Problem Description:** An equimolar feed of Benzene/Toluene/Xylene should be separated in a distillation column. The column is modelled with 20 equilibrium trays, a total condenser and a partial reboiler (kettle-type). The feed enters the column at the 10th tray. The column should be operated in such a way that Benzene is drawn from the top at 99 w-% and the concentration of Benzene in the bottom product is 1 w-%. The column is has no pressure drop and is operated at 1 bar and is assumed to be adiabatic (no heat loss to the environment).

The example will address the following topics:
1. Using the FlowsheetEditorControl module to draw a graphical representation of the flowsheet

This tutorial models the same process as tutorial #2. But in addition, we will use the new .SetIcon(...) method of the FlowsheetObject class to enrich our flowsheet build in the Python script with additional information that is used by the FlowsheetEditorControl to draw a flowsheet diagram. The example project is located here: https://github.com/Nukleon84/OpenFMSL/blob/master/doc/examples/FlowsheetExample.project


## Using the SetIcon method
The SetIcon method allows the user to programmatically define the visual layout of the flowsheet. Each FlowsheetObject (e.g. MaterialStream and ProcessUnit instances) supports this method. The first parameter is an enum that denotes the shape to draw. The following Shapes are supported as of now:
* IconTypes.Feed
* IconTypes.Product
* IconTypes.Mixer
* IconTypes.Splitter
* IconTypes.TwoPhaseFlash
* IconTypes.Heater
* IconTypes.ColumnSection

The second and third parameter ar the X and Y coordinates on the flowsheet. Use these parameters to control where the shapes are drawn. In the FlowsheetEditorControl you can move the shapes to a more desirable position, but changes in the visual flowsheet are not reflected back into the Python code.

```python
S001 = MaterialStream("S001", sys)\
		.Specify("T",25, METRIC.C)\
		.Specify("p",1, METRIC.bar)\
		.Specify("n[BENZOL]",30, SI.kmol/SI.h)\
		.Specify("n[TOLUOL]",30, SI.kmol/SI.h)\
		.Specify("n[XYLOL]",30, SI.kmol/SI.h)\
		.SetIcon(IconTypes.Feed, 100,330)\
		.FlashPT()
...
SEC01 = TraySection("SEC01",sys,20)\
...
		.SetIcon(IconTypes.ColumnSection, 300,200)\
...

```

## Open the FlowsheetEditorControl
With the global helper function show(flowsheet) provided by the PythonEnvironment you can transform a logical Flowsheet into a visual representation that is even linked to the actual models and variables. The parameter of this function has to be of the **Flowsheet** class : https://github.com/Nukleon84/OpenFMSL/blob/master/source.contracts/OpenFMSL.Contracts/OpenFMSL.Core/Flowsheeting/Flowsheet.cs

```python
show(flowsheet)
```

The resulting flowsheet looks like this. You can double-click a unit to open up the variable browser. Right now it is not possible to re-solve the flowsheet after you have changed some variables. If you want to change the operating point, you will have to perform the changes in the script and re-run the entire Python Script and show the flowsheet again.
![Flowsheet of the column system](https://github.com/Nukleon84/OpenFMSL/blob/master/doc/Example%233.PNG)