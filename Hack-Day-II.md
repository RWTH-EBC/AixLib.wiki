Overview of models in HVAC:
- ActiveWalls: Panelheating_1d_Dis, Panel_Dis1D, Contributor
- BufferStorage: BufferStorageHeatingCoils
- Compressor
- Facade Ventilation Unit: FVU, Heat Exchangers, Recuperator (*Under Construction*)
- Geothermal Field: RadialGround, UPipe, CoaxialPipe, UPipeField
- Heat Exchanger: Radiator_ML
- Heat Exchanger: SubStation
- Heat Exchanger: Moving Boundary HE
- Heat Generators: BoilerWithController
- Heat Generators: BoilerChillerSimple
- Heat Generators: CHP
- Heat Generators: HeatPump
- HydraulicResistance
- HydraulicSepeartor
- Pipes: DynamicPipeEBC in variants
- Pumps: PumpTableComplex
- Pumps: Pump_Control_MFlow
- Solar: PVsystem
- Solar: SolarCollectorSystem
- Valves: ThermostaticRadiatorValve
- Valves: FloorheatingValve
- Valves: ValveIncompressible
- Valves: MixingValve



Workflow:

- Check for example files demonstrating the use of the chosen component
  - Assert that the example simulates successfully
  - Identify the important variables to prepare a verification of your transferred model
- Analyse component model and make sure all sub-components are available in AixLib
- 