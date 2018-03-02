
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
run(Items["Projects|Scripts|Hex Helper"].Data)	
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
The figure below shows the column system layout that we want to model here. 

![Flowsheet of the column system](https://github.com/Nukleon84/OpenFMSL/blob/master/doc/Example%232_Flowsheet.PNG)

Begin by creating objects for all the streams in the flowsheet. You will need to provide reasonable initial guesses for the feed streams entering the column for the initialization process. In this case the stream S008 consists of only the low boiling components at an elevated temperature to ensure a vapor phase, while the stream S004 consists mainly of Benzene, as it has the same composition as the product.
>Remark: Please note that for the liquid reflux and the vapor boilup we used the **Init**(...) method instead of **Specify**(...). As these streams are internal streams, their variables are determined by another process unit. If those variables would be fixed, the resulting equation system would not be square.

```python
S001 = MaterialStream("S001", sys)\
		.Specify("T",25, METRIC.C)\
		.Specify("p",1, METRIC.bar)\
		.Specify("n[BENZOL]",30, SI.kmol/SI.h)\
		.Specify("n[TOLUOL]",30, SI.kmol/SI.h)\
		.Specify("n[XYLOL]",30, SI.kmol/SI.h)\
		.FlashPT()
		
S008 = MaterialStream("S008", sys)\
		.Init("T",170, METRIC.C)\
		.Init("p",1, METRIC.bar)\
		.Init("n[BENZOL]",1, SI.kmol/SI.h)\
		.Init("n[TOLUOL]",60, SI.kmol/SI.h)\
		.Init("n[XYLOL]",60, SI.kmol/SI.h)
		
S004 = MaterialStream("S004", sys)\
		.Init("T",60, METRIC.C)\
		.Init("p",1, METRIC.bar)\
		.Init("n[BENZOL]",60, SI.kmol/SI.h)\
		.Init("n[TOLUOL]",1, SI.kmol/SI.h)\
		.Init("n[XYLOL]",1, SI.kmol/SI.h)

S002 	= MaterialStream("S002", sys)
S006 	= MaterialStream("S006", sys)
S009 	= MaterialStream("S009", sys)
S007 	= MaterialStream("S007", sys)
S005 	= MaterialStream("S005", sys)
S003 	= MaterialStream("S003", sys)
```

## Creating the unit operations
Now we will create objects that represent the unit operation. In OpenFMSL, a distillation column is always modelled by it's constituent parts as distinc object. The condenser is modelled either as a Flash (in case of a dephlegmator, or partial condenser) or a Heater (in case of a total condenser). The evaporator can also be modelled as a Flash or Heater, depending on the actual piping and type of equipment. In this example we model a kettle-type reboiler, that can be represented by a simple Flash. The actual column section is modeled by the TraySection unit operation. In addition we need a Splitter to separate the reflux from the distillate.

>**Remark:** As we are using the Fluent interface of the unit operation class, we need to use the backslash operator in Python to join different lines of code. If the \ is omitted, the python interpreter will complain about inconsistent indentation.

```python
SEC01 = TraySection("SEC01",sys,20)\
		.Connect("VIn", S008)\
		.Connect("LIn", S004)\
		.Connect("VOut", S002)\
		.Connect("LOut", S006)\
		.ConnectFeed(S001,10)\
		.MakeAdiabatic()\
		.MakeIsobaric()\
		.FixStageEfficiency(1.0)\
		.Initialize()
		
REB = Flash("REB",sys)\
		.Connect("In", S006)\
		.Connect("Vap", S008)\
		.Connect("Liq", S007)\
		.Specify("P",1, METRIC.bar)\
		.Specify("VF",0.6)\
		.Initialize()
		
COND = Heater("COND",sys)\
		.Connect("In", S002)\
		.Connect("Out", S003)\
		.Specify("P",1, METRIC.bar)\
		.Specify("T",30, METRIC.C)\
		.Initialize()
		
REFSPLI = Splitter("REFSPLI",sys)\
		.Connect("In", S003)\
		.Connect("Out1", S004)\
		.Connect("Out2", S005)\
		.Specify("DP",0, METRIC.bar)\
		.Specify("K",0.4)\
		.Initialize()

```

## Create a startup calculation to provide a good initial guess for the Newton solver
In order to reliably converge distillation columns in an equation oriented solver environment, good initial guesses have to be provided. OpenFMSL provides several methods to pre-initialize units and flowsheets to increase robustness of the solution approach.

In this example we will use a three-staged initialization procedure. 
1. In the code above, each unit declaration was closed with a call to the Initialize() method. This method provides a very simple approximation for a unit, and is only used to push values into the downstream streams.
2. We create a sequence of units that is solved one by one using the Solve() method of the ProcessUnit class. This method builds a very small equation system consisting only of the unit and the outlets. Thus the inlets are assumed to be fixed. Of course, this only works if the unit is specified fully and no specifications are imposed on the outlets (or the specifications are counter-acted by unfixed variables in the unit).
3. We add all units to a flowsheet and then solve for the default specifications that were also used in the prior steps. Only then we add the design specifications to the flowsheet.

```python
printTitle('Solve units in sequential order with fixed inputs')

units=[SEC01,COND, REFSPLI, SEC01, REB]
for u in units:
 u.Solve()

printTitle('Solve initial guess')

flowsheet= Flowsheet("Flow")\
   .AddMaterialStreams(S001,S002, S003,S004, S005, S006,S007, S008)\
   .AddUnits(SEC01, COND, REFSPLI, REB)

solve(flowsheet)
```

## Enable design specifications
At last we will bring the flowsheet to the desired operating point by adding two specifications to the Flowsheet object. At the same time, we must provide two degrees of freedom which is done by unfixing the vapor fraction of the reboiler and the split factor of the reflux splitter.

To address unit variables in and equation we use the GetVariable(...) method that accepts a string that contains the full name of the variable (including subscripts, e.g. component IDs or stage numbers). We can use literals directly in the declaration of equations, as they are implicitly converted to LiteralExpression objects.

>**Remark:** To create a new equation in OpenFMSL in Python you need to use the **IsEqualTo**(...) method of the Expression class. It is not really feasible to overload the equality operator == for "nicer" equations, as this would confuse the Python interpreter too much.

```python
printTitle('Enable S005 and Bottom purity specifications')
flowsheet.AddDesignSpecification(S005.GetVariable("w[BENZOL]").IsEqualTo(0.99))
flowsheet.AddDesignSpecification(S008.GetVariable("w[BENZOL]").IsEqualTo(0.01))
REB.Unspecify("VF")
REFSPLI.Unspecify("K")
decomp(flowsheet)
```
## Inspect Results
We can now inspect the results of the simulation using the report(...) function. We print out the state of the condenser, the reboiler and the reflux splitter.

For the distillation section we use the helper function printSection, plotSection and plotSectionConcLiquid. These functions are declared as Python functions in the "Projects|Scripts|Hex Helper" script. They can be reused by all simulations as long as you refer to the script in the beginning of your file by executing it once with run(Items["Projects|Scripts|Hex Helper"].Data).	These helper function build very simple diagrams showing the column profiles using the ChartModel api. Right now, these charts are then rendered with OxyPlot in the SimpleIDE.

```python
printTitle('Print reports')

report(COND)
report(REB)
report(REFSPLI)
report(flowsheet)

printSection(SEC01)
plotSection(SEC01)
plotSectionConcLiquid(SEC01)
```
The material balance should resemble the following table. We can also see that both design specifications are fulfilled.
```
Report for flowsheet Flow
================================================

Material Streams

System                    DATA       

Property                  Unit               S001         S002         S003         S004         S005         S006         S007         S008

Temperature               °C              25.0000      80.1405      30.0000      30.0000      30.0000     118.6260     123.1810     123.1810
Pressure                  mbar          1000.0000    1000.0000    1000.0000    1000.0000    1000.0000    1000.0000    1000.0000    1000.0000
Vapor Fraction            mol/mol          0.0000       1.0000       0.0000       0.0000       0.0000       0.0000       0.0000       1.0000
Specific Enthalpy         kJ/mol         -35.7847       7.0040     -31.2358     -31.2358     -31.2358     -19.3656     -18.5845      15.5195
Density                   kg/cum         856.7684       2.6634     858.6239     858.6239     858.6239     774.2610     769.7250       2.9101
Volume Flow               cum/h            9.6791    2012.6923       6.2431       3.5072       2.7359      20.9598       7.7218    3534.2017

Total Molar Flow          kmol/h          90.0000      68.5190      68.5190      38.4920      30.0271     167.2234      59.9729     107.2505
                   BENZOL kmol/h          30.0000      67.9373      67.9373      38.1651      29.7721       1.5445       0.2279       1.3166
                   TOLUOL kmol/h          30.0000       0.5818       0.5818       0.3268       0.2549     105.6682      29.7451      75.9231
                    XYLOL kmol/h          30.0000       0.0000       0.0000       0.0000       0.0000      60.0107      30.0000      30.0107
Molar Composition                    
                   BENZOL mol/mol          0.3333       0.9915       0.9915       0.9915       0.9915       0.0092       0.0038       0.0123
                   TOLUOL mol/mol          0.3333       0.0085       0.0085       0.0085       0.0085       0.6319       0.4960       0.7079
                    XYLOL mol/mol          0.3333       0.0000       0.0000       0.0000       0.0000       0.3589       0.5002       0.2798

Total Mass Flow           kg/h          8292.7620    5360.5050    5360.5050    3011.3722    2349.1329   16228.3743    5943.6291   10284.7451
                   BENZOL kg/h          2343.4410    5306.9000    5306.9000    2981.2585    2325.6415     120.6469      17.7995     102.8475
                   TOLUOL kg/h          2764.2540      53.6039      53.6039      30.1131      23.4908    9736.4540    2740.7632    6995.6908
                    XYLOL kg/h          3185.0670       0.0011       0.0011       0.0006       0.0005    6371.2734    3185.0665    3186.2069
Mass Composition                     
                   BENZOL kg/kg            0.2826       0.9900       0.9900       0.9900       0.9900       0.0074       0.0030       0.0100
                   TOLUOL kg/kg            0.3333       0.0100       0.0100       0.0100       0.0100       0.6000       0.4611       0.6802
                    XYLOL kg/kg            0.3841       0.0000       0.0000       0.0000       0.0000       0.3926       0.5359       0.3098




Design Specifications

Name            Model                          Class           Group                       Residual Equation
EQ00672         Flow                           Flowsheet                                1.11022E-16 S005.w[BENZOL] == 0.99
EQ00673         Flow                           Flowsheet                               -1.27619E-11 S008.w[BENZOL] == 0.01
```

The operating point is defined by the vapor fraction of the reboiler (VF=0.64136 mol/mol) and the split fraction in the reflux splitter (K=0.56177 mol/mol).

```
Report for unit REB[Flash]
================================================
Material Ports

Name            Direction  Multi Num   Streams                  
In              In         1     1     S006                     
Vap             Out        1     1     S008                     
Liq             Out        1     1     S007                     

Variables

Name            Model           Class           Group                     Value Unit            Min             Max             Dimension                 Description    
DP              REB             Flash                                         0 mbar            -1E+08          1E+07           Pressure                  Pressure Drop  
K[BENZOL]       REB             Flash                                   3.23104                 -1E+20          1E+20           Dimensionless             Equilibrium partition coefficient
K[TOLUOL]       REB             Flash                                    1.4273                 -1E+20          1E+20           Dimensionless             Equilibrium partition coefficient
K[XYLOL]        REB             Flash                                  0.559386                 -1E+20          1E+20           Dimensionless             Equilibrium partition coefficient
P               REB             Flash                                      1000 mbar            1               1E+07           Pressure                  Pressure in flash
T               REB             Flash                                   123.181 °C              -173.15         726.85          Temperature               Temperature in flash
Q               REB             Flash                                    1052.3 kW              -1E+17          1E+17           HeatFlow                  Heat Duty      
VF              REB             Flash                                   0.64136 mol/mol         0               1               MolarFraction             Vapor Fraction 


Report for unit REFSPLI[Splitter]
================================================
Material Ports

Name            Direction  Multi Num   Streams                  
In              In         1     1     S003                     
Out1            Out        1     1     S004                     
Out2            Out        1     1     S005                     

Variables

Name            Model           Class           Group                     Value Unit            Min             Max             Dimension                 Description    
DP              REFSPLI         Splitter                                      0 mbar            0               1E+07           Pressure                  Pressure Drop  
K               REFSPLI         Splitter                                0.56177 mol/mol         0               1               MolarFraction             Split factor (molar)
P               REFSPLI         Splitter                                   1000 mbar  
```

The tutorial is now finished. You have learned how a distillation column can be set up and solved in OpenFMSL. In difference to most other simulators the modeler can control the solution process in a very fine grained way, and easily build up temporary equation systems on the fly. You learned how to add design specifications to a flowsheet and unspecify variables to create degrees of freedom. You also learned how to display simple plots.

>With this approach you can solve even complex flowsheet models in OpenFMSL, even though the solver is just a very simple Newton-type method. In this example we used the decompose(...) solver for the final step, the convergence on the true operating point. It is advisable to use the DecompositionSolver when a larger step in the operating point is performed. Just play around with solve(...) and decompose(...) to see what method performs better for your problem.