# Part 1: Literature, infrastructure and a starting point

So it begins. I have started my journey on the long and stony road towards a rate-based (non-equilibrium, transport-controlled) distillation column model. Due to a project at work, I got interested in this approach. Since I never got to use something like it during my PhD time (it was the domain of the group of Fluid Separations while I did my work in the group of Process Dynamics and Control), I decided that I really need to implement this model from scratch to understand the underlying mechanics.

Like most implementations, I will refer mostly to the well-known Taylor-Krishna model, as described in the seminal book "Multi-component mass transfer". It is my desire to implement as many different mass-transfer models as I can in this OpenFMSL process unit, in order to better understand the different numerical properties of each approach.



In the following I would like to outline my roadmap and the next steps.
1. Setup a canvas and minimal model.
2. Implement property function for viscosities, surface tension and heat conductivities
3. Implement gas-phase mass-transfer.
4. Implement gas-phase heat-transfer.
5. Implement liquid-phase mass-transfer.
6. Implement liquid-phase heat-transfer.

The first step is more or less done. I have set up the class for model instantiation and included a simple icon in the FlowsheetEditorControl component. The code for the model can be found [here](https://github.com/Nukleon84/OpenFMSL/blob/ratebasedpacking/source.contracts/OpenFMSL.Contracts/OpenFMSL.Core/ModelLibrary/RateBasedSection.cs). I started a new development branch called "ratebasedpacking" for this endeavour.

Right now the model has no interaction between the vapor and liquid streams, which are just passing through the stages. As boring as this model sounds, it provides me with a stable starting point that is trivial to solve and provides reasonable initial guesses.

The flowsheet script is reproduced below. I cannot include this in the source-code as I still have to find a suitable, publicly available property data set that I can include in my examples.

```python
run(Items["Projects|Scripts|Hex Helper"].Data)	
sys= CreateThermo(Items["Projects|Thermodynamics|Cumol"].Data)
#report(sys)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.MassFlow, SI.kg/SI.h)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.MolarFlow, SI.kmol/SI.h)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.VolumeFlow, SI.cum/SI.h)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.Temperature, METRIC.C)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.Pressure, METRIC.mbar)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.SpecificMolarEnthalpy, SI.kJ/SI.mol)
sys.VariableFactory.SetOutputDimension(PhysicalDimension.HeatFlow, SI.kW)

VIN = MaterialStream("VIN", sys)
LIN = MaterialStream("LIN", sys)
VOUT = MaterialStream("VOUT", sys)
LOUT = MaterialStream("LOUT", sys)

VIN.Specify("T",60, METRIC.C)\
	.Specify("p",1, METRIC.bar)\
	.Specify("n[BENZENE]",1, SI.kmol/SI.h)\
	.Specify("n[PROPYLEN]",2, SI.kmol/SI.h)\
	.Specify("n[PROPANE]",1, SI.kmol/SI.h)\
	.Specify("n[CUMOL]",0, SI.kmol/SI.h)\
	.Specify("n[DIPB]",0, SI.kmol/SI.h)\
	.FlashPT()

LIN.Specify("T",10, METRIC.C)\
	.Specify("p",1, METRIC.bar)\
	.Specify("n[BENZENE]",15, SI.kmol/SI.h)\
	.Specify("n[PROPYLEN]",0, SI.kmol/SI.h)\
	.Specify("n[PROPANE]",0, SI.kmol/SI.h)\
	.Specify("n[CUMOL]",0.2, SI.kmol/SI.h)\
	.Specify("n[DIPB]",0, SI.kmol/SI.h)\
	.FlashPT()

SEC01 = RateBasedSection("SEC01",sys,5)\
	.Connect("VIn", VIN)\
	.Connect("LIn", LIN)\
	.Connect("VOut", VOUT)\
	.Connect("LOut", LOUT)\
	.MakeAdiabatic()\
	.MakeIsobaric()\
	.Initialize()

flowsheet= Flowsheet("Flow")\
	.AddMaterialStreams(VIN,LIN,VOUT, LOUT)\
	.AddUnit(SEC01)

check(flowsheet)
decomp(flowsheet)
printRateBasedSection(SEC01)
report(flowsheet)

SEC01.SetIcon(IconTypes.RateBasedSection, 430,270)
VIN.SetIcon(IconTypes.Stream, 100,590)
LIN.SetIcon(IconTypes.Stream, 100,130)
VOUT.SetIcon(IconTypes.Stream, 670,40)
LOUT.SetIcon(IconTypes.Stream, 670,590)

show(flowsheet)
```

You can see a screenshot of this model below. It can be seen that the vapor and liquid flows do not interact with each other and just pass through the process unit without any mass- or heat-transfer.
![Rate Based Model](https://github.com/Nukleon84/OpenFMSL/blob/ratebasedpacking/doc/RateBasedModel_Part1.PNG)

For the next step, I will implement a very simple mass-transfer relation found in the literature. Instead of using the real Stefan-Maxwell mass transfer equation for a two-film model, I will use a model in the vein of Waggoner, Ricker or Billingsley. That model calculates the effective mass transfer using lumped mass-transfer coefficients.
> N = kV*(y-yI) = kL*(xI-x)

Of course this model has several downsides and simplifications that make it unfit for practical use. Nonetheless I think this approach will help me in the understanding of mass-transfer and the derivation of the Maxwell-Stefan equations at a later stage of this project. Additonally, I can play around with the model without having the need to implement all the property functions yet.
