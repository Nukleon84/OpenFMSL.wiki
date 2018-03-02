
In this example, you will learn the basics of setting up a simulation using OpenFMSL. We will use the Benzene/Toluene/Xylene property data provided in the example project. 

>**Problem Description:** An equimolar feed of Benzene/Toluene/Xylene should be separated in a distillation column. The column is modelled with 20 equilibrium trays, a total condenser and a partial reboiler (kettle-type). The feed enters the column at the 10th tray. The column should be operated in such a way that Benzene is drawn from the top at 99 w-% and the concentration of Benzene in the bottom product is 1 w-%. The column is has no pressure drop and is operated at 1 bar and is assumed to be adiabatic (no heat loss to the environment).

The example will address the following topics:
1. Loading an existing ThermodynamicSystem
2. Creation of the streams and unit models
3. Developing a startup routine to faciliate robust solution of the equation system
4. Viewing column profiles in tabular and graphical form

## Create a ThermodynamicSystem object
Before you can model a flowsheet, you need at least one Thermodynamic System. You can create a system from a Thermodynamics object in the tree with the help of the Global function **CreateThermo**(<path>).
The global object **Items** allows the python script to reference other nodes in the project tree. The tree is traversed with the pipe operator |, which is used to separate the names of the nodes. The Data property of the node produces the actual content of the node, which is then used by the CreateThermo global function.
Copy the following code to the script and execute it.

```python
sys= CreateThermo(Items["Projects|Thermodynamics|BTX"].Data)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.MassFlow, SI.kg/SI.h)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.MolarFlow, SI.kmol/SI.h)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.VolumeFlow, SI.cum/SI.h)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.Temperature, METRIC.C)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.Pressure, METRIC.mbar)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.SpecificMolarEnthalpy, SI.kJ/SI.mol)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.HeatFlow, SI.kW)
report(sys)
```

## Creating Streams and basic flowsheet layout
