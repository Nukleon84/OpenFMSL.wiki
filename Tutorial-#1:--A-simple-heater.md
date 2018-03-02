In this example, you will learn the basics of setting up a simulation using OpenFMSL. We will use the Benzene/Toluene/Xylene property data provided in the example project.
[[https://github.com/Nukleon84/OpenFMSL/blob/master/doc/Example%231.PNG]]

1. Open the BasicExamples.project file in Open FMSL Simple IDE (SIDE)
2. Right-click the folder "Projects".
3. Select "Add new Folder"
4. Right click the new folder, select rename
5. Click the text box and type in the name "WIKI"
6. Right click the folder "WIKI", select "Add new script"
7. Right-click the script and rename it to "#1 Heater"
8. Double-click the script to edit the code. 

> Remark: In SIDE, changes are only stored in the project when you press the SAVE button before closing the editor. At the moment there is no "dirty/unsaved changes" indicator yet that tells you that you must save your changes.

## Create a ThermodynamicSystem object

9. Before you can model a flowsheet, you need at least one Thermodynamic System. You can create a system from a Thermodynamics object in the tree with the help of the Global function **CreateThermo**(<path>).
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
The report(<object>) function has many overloads for the different objects in the library. For a thermodynamic system, it will write a summary of the pure component property data to the console. 
```
Report for thermodynamic system DATA
================================================

Equilibrium

VLEQ Method      : GammaPhi
Activity Method  : Ideal
Fugacity Method  : Ideal

Unit of Measure

Dimension                 Input           Output         
Dimensionless                                            
Temperature               K               °C             
Pressure                  Pa              mbar           
Mass                      kg              kg             
Mole                      mol             mol            
Length                    m               m              
Area                      sqm             sqm            
Volume                    cum             cum            
MassFlow                  kg/s            kg/h           
MolarFlow                 mol/s           kmol/h         
HeatFlow                  J/s             kW             
Enthalpy                  J/s             J/s            
VolumeFlow                cum/s           cum/h          
MolarVolume               cum/mol         cum/mol        
MassDensity               kg/cum          kg/cum         
MolarDensity              mol/cum         mol/cum        
SpecificMolarEnthalpy     J/mol           kJ/mol         
SpecificMassEnthalpy      J/kg            J/kg           
HeatCapacity              J/mol/K         J/mol/K        
HeatTransferCoefficient   W/sqm/K         W/sqm/K        
MolarFraction             mol/mol         mol/mol        
MassFraction              kg/kg           kg/kg          

Components

Name                      ID              CAS-No          MOLW            TC              PC             
BENZENE                   BENZOL          71-43-2         78.1147         562.16          4.898E+06      
TOLUENE                   TOLUOL          108-88-3        92.1418         591.8           4.1086E+06     
P-XYLENE                  XYLOL           106-42-3        106.169         616.23          3.51081E+06    

Enthalpy Functions

Comp            Phase      Href         Tref     TPc      Fixed Phase Change
BENZOL          Vapour     0            273.15   273.15   False
TOLUOL          Vapour     0            273.15   273.15   False
XYLOL           Vapour     0            273.15   273.15   False

Property Functions

Comp            Property                  Form            Min T    Max T    Coeff Equation                 
BENZOL          VaporPressure             ExtendedAntoine 250      600      7     Y = exp(83.107 + -6486.2 / (0 + T) + 0 * T + -9.2194 * ln(T) + 6.9844E-06 * T ^ 2)
BENZOL          IdealGasHeatCapacity      AlyLee          250      600      5     Y = 55238 + 173380 * (764.25 / T / sinh(764.25 / T)) ^ 2 + 72545 * (2445.7 / T / cosh(2445.7 / T)) ^ 2
BENZOL          LiquidHeatCapacity        Polynomial      280      500      3     Y = 142421.048 + -244.567802 * T ^ 1 + 0.734782802 * T ^ 2
BENZOL          LiquidDensity             Watson          278.68   553.15   4     Y = 0.767892188 * 562.15997 - T ^ 0.401053449 + 3.86100401
BENZOL          HeatOfVaporization        Dippr106        250      600      6     Y = 50007000 * (1 - (T / TC)) ^ 0.65393 + -0.27698 * (T / TC) + 0.029569 * (T / TC) ^ 2 + 0 * (T / TC) ^ 3
BENZOL          SurfaceTension            Polynomial      1        1000     1     Y = C1                   
BENZOL          LiquidHeatConductivity    Polynomial      1        1000     1     Y = C1                   
BENZOL          VaporHeatConductivity     Polynomial      1        1000     1     Y = C1                   
BENZOL          LiquidViscosity           Polynomial      1        1000     1     Y = C1                   
BENZOL          VaporViscosity            Polynomial      1        1000     1     Y = C1                   
TOLUOL          VaporPressure             ExtendedAntoine 250      600      7     Y = exp(76.945 + -6729.8 / (0 + T) + 0 * T + -8.179 * ln(T) + 5.3017E-06 * T ^ 2)
TOLUOL          IdealGasHeatCapacity      AlyLee          250      600      5     Y = 58140 + 286300 * (1440.6 / T / sinh(1440.6 / T)) ^ 2 + 189800 * (650.43 / T / cosh(650.43 / T)) ^ 2
TOLUOL          LiquidHeatCapacity        Polynomial      273.15   523.15   3     Y = 374916.274 + -1541.1613 * T ^ 1 + 2.70199531 * T ^ 2
TOLUOL          LiquidDensity             Watson          263.15   591.8    4     Y = 0.569308891 * 591.79999 - T ^ 0.419037639 + 3.16455669
TOLUOL          HeatOfVaporization        Dippr106        250      600      6     Y = 54643000 * (1 - (T / TC)) ^ 0.76764 + -0.62056 * (T / TC) + 0.25935 * (T / TC) ^ 2 + 0 * (T / TC) ^ 3
TOLUOL          SurfaceTension            Polynomial      1        1000     1     Y = C1                   
TOLUOL          LiquidHeatConductivity    Polynomial      1        1000     1     Y = C1                   
TOLUOL          VaporHeatConductivity     Polynomial      1        1000     1     Y = C1                   
TOLUOL          LiquidViscosity           Polynomial      1        1000     1     Y = C1                   
TOLUOL          VaporViscosity            Polynomial      1        1000     1     Y = C1                   
XYLOL           VaporPressure             ExtendedAntoine 250      600      7     Y = exp(90.405 + -7955.2 / (0 + T) + 0 * T + -10.086 * ln(T) + 5.9594E-06 * T ^ 2)
XYLOL           IdealGasHeatCapacity      AlyLee          250      600      5     Y = 85210 + 329540 * (1494.4 / T / sinh(1494.4 / T)) ^ 2 + 211500 * (675.8 / T / cosh(675.8 / T)) ^ 2
XYLOL           LiquidHeatCapacity        Polynomial      293.15   573.15   3     Y = 152587.424 + -79.1887052 * T ^ 1 + 0.601081062 * T ^ 2
XYLOL           LiquidDensity             Watson          286.41   583.15   4     Y = 0.492976355 * 616.22998 - T ^ 0.414466743 + 2.63852249
XYLOL           HeatOfVaporization        Dippr106        250      600      6     Y = 65393000 * (1 - (T / TC)) ^ 0.98813 + -0.91617 * (T / TC) + 0.35023 * (T / TC) ^ 2 + 0 * (T / TC) ^ 3
XYLOL           SurfaceTension            Polynomial      1        1000     1     Y = C1                   
XYLOL           LiquidHeatConductivity    Polynomial      1        1000     1     Y = C1                   
XYLOL           VaporHeatConductivity     Polynomial      1        1000     1     Y = C1                   
XYLOL           LiquidViscosity           Polynomial      1        1000     1     Y = C1                   
XYLOL           VaporViscosity            Polynomial      1        1000     1     Y = C1                   
```
## Create a MaterialStream object 
10. The MaterialStream is one major building block of flowsheet. It serves as a container for state information (pressure, temperature and composition/flow) and also includes the equations for vapor/liquid equilibrium.
You can use the fluent interface to quickly parametrize a stream object.The **Specify**(...) method allows you to fix the variables and assign values at the same time. If you just want to initialize the value without fixing it (essentially making it a constant), use the **Init**(...) method instead. In this example, we will heat up an equimolar feed from 25°C to 90°C. The FlashPT() method initializes the stream and solves the flash equations. This step is very important as it will greatly increase the robustness of the solver if good initial values are available.

```python
S01 = MaterialStream("S01", sys)\
	.Specify("T",25, METRIC.C)\
	.Specify("p",1.013, METRIC.bar)\
	.Specify("n[BENZOL]",1, SI.kmol/SI.h)\
	.Specify("n[TOLUOL]",1, SI.kmol/SI.h)\
	.Specify("n[XYLOL]",1, SI.kmol/SI.h)\
	.FlashPT()
S02 = MaterialStream("S02", sys)
```

## Create the process unit
11. The Heater is a class that represents a simple heat/pressure changing unit in a flowsheet. Is has a single inlet and a single outlet. Using the **Connect**(...) method, you can bind MaterialStreams to the process unit. Note that a MaterialStream can be an outlet for one unit and and inlet for another unit. OpenFMSL does not use the concept of Ports and Connections (which would just add linear equations or require variable aliasing), but instead reuses the variables of the streams between different process units.
The Initialize() member will perform a simple algorithm to get a good initial guess for the state of the process unit and will also update the outlet stream. In this example the heater will heat up to 90°C and has a pressure drop of 5 mbar.
```python
HEAT01 = Heater("HEAT01",sys)\
	.Connect("In", S01)\
	.Connect("Out", S02)\
	.Specify("DP",5, METRIC.mbar)\
	.Specify("T",90, METRIC.C)\
	.Initialize()
```
## Build up the flowsheet connectivity
12. A flowsheet is a container for process units and streams. Use the AddMaterialStreams(...) method and the AddUnit(...) method to add both streams and the heater unit to the flowsheet.

```python
flowsheet= Flowsheet("Flow")\
	.AddMaterialStreams(S01,S02)\
	.AddUnit(HEAT01)
```

## Prepare the flowsheet
13. You can now solve the flowsheet. Use the check(flowsheet) function, to perform a simple degree-of-freedom analysis on the model. OpenFMSL can only solve simulation (e.g. square) models.

```python
check(flowsheet)
```
The number in the lower right must be zero for a system to be square. If this is not the case, you can refer to the upper rows of the table to find a possible cause for the imbalance. Maybe you need to Specify more variables, or remove Specifications to make the system solvable.

```
Equation system summary for flowsheet Flow
================================================

Name            Model             Vars    Eqs  Fixed    Sum

S01             MaterialStream      25     20      5      0
S02             MaterialStream      25     20      0      5
HEAT01          Heater               5      8      2     -5

Flow            Flowsheet           55     48      7      0
```

## Solve the flowsheet and view results
14. You can now use one of the two solvers in OpenFMSL. Most of the times, the decomp(...) solver will be able to solve the process model. It uses Dulmage-Mendelsohn decomposition to find minimum subsets of the equation system and will solve them sequentially. 
You can use the report(...) function to print summaries for the process units or the entire flowsheet to the console.

```python
decomp(flowsheet)

report(HEAT01)
report(flowsheet)
```
The simulation converges very fast, and the required heat duty is calculated to be 9.46829 kW.
```
--- Setting up problem...
--- Variables       : 55
--- Equations       : 55
--- Performing Dulmage-Mendelsohn decomposition...
--- Blocks          : 25
--- Singletons      : 23
--- Solving decomposed sub-problems...
+++ Problem Flow was successfully solved (0,00 seconds)

Report for unit HEAT01[Heater]
================================================
Material Ports

Name            Direction  Multi Num   Streams                  
In              In         1     1     S01                      
Out             Out        1     1     S02                      

Heat Ports

Name            Direction  Multi Num   Streams                  
Duty            In         1     0                              

Variables

Name            Model           Class           Group                     Value Unit            Min             Max             Dimension                 Description    
DP              HEAT01          Heater                                        5 mbar            0               1E+07           Pressure                  Pressure Drop  
P               HEAT01          Heater                                     1008 mbar            1               1E+07           Pressure                  Pressure in heater outlet
T               HEAT01          Heater                                       90 °C              -173.15         726.85          Temperature               Temperature in heater outlet
VF              HEAT01          Heater                                        0 mol/mol         0               1               MolarFraction             Vapor fraction in heater outlet
Q               HEAT01          Heater                                  9.46829 kW              -1E+17          1E+17           HeatFlow                  Heat Duty      


Report for flowsheet Flow
================================================

Material Streams

System                    DATA       

Property                  Unit                S01          S02

Temperature               °C              25.0000      90.0000
Pressure                  mbar          1013.0000    1008.0000
Vapor Fraction            mol/mol          0.0000       0.0000
Specific Enthalpy         kJ/mol         -35.7847     -24.4228
Density                   kg/cum         856.7684     801.1741
Volume Flow               cum/h            0.3226       0.3450

Total Molar Flow          kmol/h           3.0000       3.0000
                   BENZOL kmol/h           1.0000       1.0000
                   TOLUOL kmol/h           1.0000       1.0000
                    XYLOL kmol/h           1.0000       1.0000
Molar Composition                    
                   BENZOL mol/mol          0.3333       0.3333
                   TOLUOL mol/mol          0.3333       0.3333
                    XYLOL mol/mol          0.3333       0.3333

Total Mass Flow           kg/h           276.4254     276.4254
                   BENZOL kg/h            78.1147      78.1147
                   TOLUOL kg/h            92.1418      92.1418
                    XYLOL kg/h           106.1689     106.1689
Mass Composition                     
                   BENZOL kg/kg            0.2826       0.2826
                   TOLUOL kg/kg            0.3333       0.3333
                    XYLOL kg/kg            0.3841       0.3841
```

15. You are now finished with the tutorial. You have learned the following:
* How to load a ThermodynamicSystem
* How to create a MaterialStream and parametrize it
* How to create a Heater Unit
* How to build up a flowsheet
* How to analyze and solve a flowsheet
* How to report simulation results

From now on, feel free to explore the API. The models are located in the OpenFMSL.Core.ModelLibrary namespace.[[https://github.com/Nukleon84/OpenFMSL/tree/master/source.contracts/OpenFMSL.Contracts/OpenFMSL.Core/ModelLibrary]].
There you can find the equations and variables used by the models. Alternatively, you can use report(<Unit>) in the console, to see the variables exposed by the model.