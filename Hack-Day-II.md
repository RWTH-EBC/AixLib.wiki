Reference:
The reference commit in development for this Hack Day is [https://github.com/RWTH-EBC/AixLib/tree/0fb49ed389d1180b14a1426172b5494d02aeafc9](https://github.com/RWTH-EBC/AixLib/tree/0fb49ed389d1180b14a1426172b5494d02aeafc9).

Main aims:

As agreed beforehand, the focus of Hack Day II is to transfer as many models as possible from the old HVAC library to AixLib. To this end, we should evaluate, which models are most useful, change them to use the Annex 60 base classes and add them to AixLib. To get ahead on this topic, we will postpone the addition of unit tests for the moment.

Overview of models in HVAC:
- ActiveWalls: Panelheating_1d_Dis, Panel_Dis1D, Contributor
- BufferStorage: BufferStorageHeatingCoils ([#189](https://github.com/RWTH-EBC/AixLib/issues/189))
- Compressor
- Facade Ventilation Unit: FVU, Heat Exchangers, Recuperator (*Under Construction*)
- Geothermal Field: RadialGround, UPipe, CoaxialPipe, UPipeField
- Heat Exchanger: Radiator_ML (needed for `FastHVAC`, [#183](https://github.com/RWTH-EBC/AixLib/issues/183), [#225](https://github.com/RWTH-EBC/AixLib/issues/225))
- Heat Exchanger: SubStation ([#274](https://github.com/RWTH-EBC/AixLib/issues/274))
- Heat Exchanger: Moving Boundary HE
- Heat Generators: BoilerWithController ([#186](https://github.com/RWTH-EBC/AixLib/issues/186))
- Heat Generators: BoilerChillerSimple ([#186](https://github.com/RWTH-EBC/AixLib/issues/186))
- Heat Generators: CHP ([#188](https://github.com/RWTH-EBC/AixLib/issues/188))
- Heat Generators: HeatPump ([#187](https://github.com/RWTH-EBC/AixLib/issues/187), [#264](https://github.com/RWTH-EBC/AixLib/issues/264))
- HydraulicResistance (This may not be necessary due to [#232](https://github.com/RWTH-EBC/AixLib/issues/232), see also [#206](https://github.com/RWTH-EBC/AixLib/issues/206))
- HydraulicSeparator (already in AixLib, [#197](https://github.com/RWTH-EBC/AixLib/issues/197))
- Pipes: DynamicPipeEBC in variants (related to [#134](https://github.com/RWTH-EBC/AixLib/issues/134))
- Pumps: PumpTableComplex ([#184](https://github.com/RWTH-EBC/AixLib/issues/184), [#268](https://github.com/RWTH-EBC/AixLib/issues/268))
- Pumps: Pump_Control_MFlow ([#184](https://github.com/RWTH-EBC/AixLib/issues/184), [#268](https://github.com/RWTH-EBC/AixLib/issues/268))
- Solar: PVsystem (No fluid)
- Solar: SolarCollectorSystem (Includes its own sun model)
- Valves: ThermostaticRadiatorValve ([#182](https://github.com/RWTH-EBC/AixLib/issues/182))
- Valves: FloorheatingValve ([#182](https://github.com/RWTH-EBC/AixLib/issues/182))
- Valves: ValveIncompressible ([#182](https://github.com/RWTH-EBC/AixLib/issues/182))
- Valves: MixingValve ([#182](https://github.com/RWTH-EBC/AixLib/issues/182))

Ranking by Priority (A suggestion):

1. Heat Generators: CHP ([#188](https://github.com/RWTH-EBC/AixLib/issues/188))
1. Heat Generators: HeatPump ([#187](https://github.com/RWTH-EBC/AixLib/issues/187), [#264](https://github.com/RWTH-EBC/AixLib/issues/264))
1. Pumps: PumpTableComplex ([#184](https://github.com/RWTH-EBC/AixLib/issues/184), [#268](https://github.com/RWTH-EBC/AixLib/issues/268))
1. Pumps: Pump_Control_MFlow ([#184](https://github.com/RWTH-EBC/AixLib/issues/184), [#268](https://github.com/RWTH-EBC/AixLib/issues/268))
1. Heat Exchanger: Radiator_ML (needed for `FastHVAC`, [#183](https://github.com/RWTH-EBC/AixLib/issues/183), [#225](https://github.com/RWTH-EBC/AixLib/issues/225))
1. Heat Generators: BoilerWithController ([#186](https://github.com/RWTH-EBC/AixLib/issues/186))
1. Heat Generators: BoilerChillerSimple ([#186](https://github.com/RWTH-EBC/AixLib/issues/186))


Workflow for today:

- Move bugfix from master to development
- Tag a release before accepting changes
- Then, solve [#272](https://github.com/RWTH-EBC/AixLib/issues/272), delete old `AixLib.HVAC`
- Update existing branches to reference `development`
- Solve many issues.
- Work to do after this but before next Hackday: Tag old SVN and create new branch where we delete all transferred models successively.


Encoutered html-errors today:
- Use of `&percnt;` is considered an error. Use `&#37;` instead.
- Add an alternative description to all images: `alt=\"MY DESCRIPTION HERE\"`
- Use of `&QUOT;` is considered an error. Use `&quot;` instead.
- Use of `&GT;` is considered an error. Use `&gt;` instead.

