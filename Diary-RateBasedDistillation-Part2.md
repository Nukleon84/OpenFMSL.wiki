# Part 2: A working prototype and property data

It has been an exciting time since the last article. I had the opportunity to visit a marvelous GVT course on thermodynamics and thermal separation held in Oldenburg, Germany. Prof. Rarey is really a talented tutor and his positive spirit motivated me to implement many new things.

But first things first: I have worked on the rate-based distillation model and now we have a working unit operation model in OpenFMSL. Altough the Stefan-Maxwell equations are solved only with a simple film model, and only mass-transfer resistance in the vapor phase is supported right now, the model is able to match some reference flowsheet I found at work (which I cannot share, obviously).

For the rate-based model to work I needed to include many new physical properties. These include
* Liquid and vapor phase viscosity
* Liquid and vapor phase heat conductivity
* Surface tension
* Diffusion coefficients at 25°C and 1 bar

## New physical properties
And now the big news: I do not need to have a property set in the IK-CAPE neutral file format anymore. I looked around the net and found out that Daniel Wagner of DWSIM had a binding to the ChemSep Lite database implemented in VB.net.

As the XML structure is very easy to read, I downloaded ChemSep Lite and installed it right away. Much to my thrill, I found out that the pure component database is indeed released as Free Software and can be reused in other simulators. Finally I have found a pure component property database that I can use in OpenFMSL. Of course, the number of components is quite low, but it is more than enough to be fit for the purpose of OpenFMSL: to serve as an educational and scientific simulator prototype.

The project file for this demo can be found [here](https://github.com/Nukleon84/OpenFMSL/blob/master/doc/examples/ChemSepDemo.project)

Instead of requiring the CreateThermo helper function in scripts, the ThermodynamicSystem object can now be created directly from the script itself. First, a System is created with default property method and unit set. Currently only the NRTL, NRTLRP (Renon-Prausnitz form, with binary parameter a in cal/mol) and Ideal are supported. When the system object is created, new components must be added with the AddComponent(..) member. Components are retrieved from the database with the Database.FindComponent(name) method. To get the correct name, you can use the Database.ListComponent(pattern), to list all components in the database whose name contains the pattern.
Once all components are assembled, you can finalize the Thermodynamic System with DatabaseFillBIPs(sys), which will trigger the filling up of the required binary interaction parameter matrices from the database.

> Remark: The binary parameters databases are not part of the OpenFSML distribution. You will need an installation of ChemSep Lite and copy the nrtl.ipd file from the ChemSep Lite folder to <OpenFMSL Binary Directory>\\Data folder before you can use the NRTL parameters.

> Remark 2: I also created lots of new temperature dependent function correlations for pure component properties, as ChemSep is not really compatible with IK-CAPE. Small differences required these new correlations.

```python
sys= ThermodynamicSystem("Test1","NRTLRP", "default")\
	.AddComponent(Database.FindComponent("Methanol").RenameID("METHANOL"))\
	.AddComponent(Database.FindComponent("Isopropanol").RenameID("ISOPROPA"))\
	.AddComponent(Database.FindComponent("Water").RenameID("WASSER"))
Database.FillBIPs(sys)

#Manually add diffusion coefficients 
DVIJ0= DiffusionCoefficients(sys)\
	.SetParamSymmetric("A", sys.Components[0], sys.Components[1], 7.68300000E-06)\
	.SetParamSymmetric("A", sys.Components[0], sys.Components[2], 1.82900000E-05)\
	.SetParamSymmetric("A", sys.Components[1], sys.Components[2],  1.19300000E-05)
	
sys.BinaryParameters.Add(DVIJ0)   

sys.VariableFactory.SetOutputDimension(PhysicalDimension.MassFlow, SI.kg/SI.h)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.MolarFlow, SI.mol/SI.s)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.VolumeFlow, SI.cum/SI.h)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.Temperature, METRIC.C)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.Pressure, METRIC.mbar)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.SpecificMolarEnthalpy, SI.kJ/SI.mol)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.HeatFlow, SI.kW)

report(sys)
```

In the example above, I manually added the diffusion coefficients at 25°C and 1 bar by creating an instance of the DiffusionCoefficients class and calling SetParamSymmetric. This function fills up the symmetric matrix of diffusion coefficients.

As the rest of the rate-based distillation example is rather large, I will only gloss over the most relevant parts that have not been covered in earlier articles.

## The Ratebased Distillation unit operation model

The new ratebased model is contained in the class RatebasedSection. It is structured very similarly to the EquilibriumSection. As the ratebased model requires geometric data, helper functions were implemented to facilitate data entry of the packing height, the diameter and the specific area of the packing.

The RateBasedSection features a flexible model structure. It is possible to switch on or off all four transport phenomena. This is done with the SetModel() function. This function has four boolean parameters that correspond to the following phenomena when **True**.
1. Mass-transfer resistance on vapor side
2. Mass-transfer resistance on liquid side
3. Heat-transfer resistance on vapor side
4. Heat-transfer resistance on liquid side
In the example below, all phenomena are turned off for initialization purposes. The mass transfer resistance on vapor side is turned on at a later part in the initialization procedure.

```python
SEC01 = RateBasedSection("SEC01",sys,N1)\
	.Connect("VIn", S12)\
	.Connect("LIn", S05)\
	.Connect("VOut", S03)\
	.Connect("LOut", S07)\
	.MakeAdiabatic()\
	.MakeIsobaric()\
	.SetHeight(0.215*3, SI.m)\
	.SetDiameter(1.033, SI.m)\
	.SetSpecificArea(250, SI.sqm/SI.cum)\
	.SetModel(False,False,False,False)\
	.SetInitMode()\
	.Initialize()
```

After a bit of initialization, the mass-transfer correlations are added to the model. In a first step, the model is solved with constant Beta values on the vapor side. Once that model is converged, the actual calculation of the mass-transfer coefficient, according to the model of Fuller-Schettler-Giddings, is switched on, by the EnableBetaVCalculation() method.

```python
printTitle("Activate Mass Transfer Vapor (Beta=const.)")
SEC01.SetModel(True,False,False,False)
SEC02.SetModel(True,False,False,False)

for t in range(1,N1+1):		
	SEC01.GetVariable("BetaV["+str(t)+", METHANOL, ISOPROPA]").SetValue(1.368998E-02, SI.m/SI.s)
	SEC01.GetVariable("BetaV["+str(t)+", METHANOL, WASSER]").SetValue(2.440758E-02, SI.m/SI.s)
	SEC01.GetVariable("BetaV["+str(t)+", ISOPROPA, METHANOL]").SetValue(1.368998E-02, SI.m/SI.s)
	SEC01.GetVariable("BetaV["+str(t)+", ISOPROPA, WASSER]").SetValue( 1.835732E-02, SI.m/SI.s)
	SEC01.GetVariable("BetaV["+str(t)+", WASSER, METHANOL]").SetValue(2.440758E-02, SI.m/SI.s)
	SEC01.GetVariable("BetaV["+str(t)+", WASSER, ISOPROPA]").SetValue( 1.835732E-02, SI.m/SI.s)

for t in range(1,N2+1):	
	SEC02.GetVariable("BetaV["+str(t)+", METHANOL, ISOPROPA]").SetValue(1.380624E-02, SI.m/SI.s)
	SEC02.GetVariable("BetaV["+str(t)+", METHANOL, WASSER]").SetValue(2.461487E-02, SI.m/SI.s)
	SEC02.GetVariable("BetaV["+str(t)+", ISOPROPA, METHANOL]").SetValue(1.380624E-02, SI.m/SI.s)
	SEC02.GetVariable("BetaV["+str(t)+", ISOPROPA, WASSER]").SetValue(1.851322E-02, SI.m/SI.s)
	SEC02.GetVariable("BetaV["+str(t)+", WASSER, METHANOL]").SetValue(2.461487E-02, SI.m/SI.s)
	SEC02.GetVariable("BetaV["+str(t)+", WASSER, ISOPROPA]").SetValue(1.851322E-02, SI.m/SI.s)
decomp(flowsheet)	

[...]

printTitle("Enable Beta Calculation")
SEC01.EnableBetaVCalculation()
SEC02.EnableBetaVCalculation()
decomp(flowsheet)
```

I also included the flowsheet drawing information for this example and arranged the icons to be more pleasing. Now it is easy to see the mass-balance and the state of all the streams in the converged simulation. Also you can see the StreamTable shape in action. In addition to process units, flowsheets can now include documentation items like Textboxes and stream tables. In the future I plan to include even documentation icons like charts and images.

![Rate Based Model](https://github.com/Nukleon84/OpenFMSL/blob/master/doc/RateBasedModel_Part2.PNG)

This concludes todays article. I am very happy with how OpenFMSL moves along. I have implemented many things which I had no time to write about (most importantly: a prototype cubic equation of state implementation for the Soave-Redlich-Kwong EOS). Feel free to browse the code and build a new version. In the ChemSepDemo, you will find a few more projects that show off (or test) features of the ChemSep thermodynamic property database integration. For example, PXY and TXY plots can now be drawn directly from the console.