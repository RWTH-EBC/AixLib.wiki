This is a copy of the IBPSA Project 1 naming convention table (Oct 2017).

## Naming conventions for all libraries

| BuildingSystems  | Annex60                                     | AixLib            | Buildings                                   | IDEAS      | Meaning                           | SI unit      | Modelica Type                                           | 
|------------------|---------------------------------------------|-------------------|---------------------------------------------|------------|-----------------------------------|--------------|---------------------------------------------------------| 
| A                | A                                           | "A, area"         | A                                           | A/Awall    | Area                              | m2           | Modelica.SIUnits.Area                                   | 
| abs              | absSol                                      | solar_absorptance | absSol                                      | SwAbs      | Short-wave absorptance            | 1            | BuildingSystems.Types.Absorptance                       | 
| alpha            |                                             | alpha             | h                                           | h          | Convective heat transfer coeff.   | W/(m2.K)     | Modelica.SIUnits.SurfaceCoefficientOfHeatTransfer       | 
| angle            | ang                                         |                   | ang                                         | ang        | Angle in radiant                  | rad          | Modelica.SIUnits.Angle                                  | 
| angleDeg         |                                             |                   | n/a                                         | /          | Angle in degree                   | deg          | BuildingSystems.Types.Angle_deg                         | 
| beta             |                                             |                   | n/a                                         | /          | Moisture transfer coefficient     | kg/(m2.Pa.s) | BuildingSystems.Types.MoistureTransferCoefficient       | 
| c                |                                             |                   | c                                           | c/cp       | Specific heat capacity            | J/(kg.K)     | Modelica.SIUnits.SpecificHeatCapacity                   | 
| cp               | cp                                          | cp                | cp                                          | cp         | Spec. heat capacity (const. p)    | J/(kg.K)     | Modelica.SIUnits.SpecificHeatCapacityAtConstantPressure | 
| cv               |                                             |                   | n/a                                         | /          | Spec. heat capacity (const. V)    | J/(kg.K)     | Modelica.SIUnits.SpecificHeatCapacityAtConstantVolume   | 
| C                | C                                           | C                 | C                                           | C          | Heat capacity                     | J/K          | Modelica.SIUnits.HeatCapacity                           | 
| CLt              |                                             |                   | n/a                                         | /          | Liquid transport conductance      | kg/(s.m)     | BuildingSystems.Types.CoefficientOfLiquidTransport      | 
| CMd              |                                             |                   | n/a                                         | /          | Moisture diffusion conductance    | kg/(s.Pa)    | BuildingSystems.Types.CoefficientOfMoistureDiffusion    | 
| CTh              |                                             |                   | UA                                          | /          | Thermal conductance               | W/K          | Modelica.SIUnits.ThermalConductance                     | 
| diameter         | diameter                                    | "diameter, d"     | diameter                                    | D          | Diameter                          | m            | Modelica.SIUnits.Diameter                               | 
| distance         |                                             |                   |                                             |            | Distance                          | m            | Modelica.SIUnits.Length                                 | 
| dp               | dp                                          | dp                | dp                                          | dp         | Pressure difference               | Pa           | Modelica.SIUnits.PressureDifference                     | 
| "dx,dy,dz"       |                                             |                   |                                             | /          | Differential length in 3D space   | m            | Modelica.SIUnits.Length                                 | 
| epsilson         |                                             | eps               | absIR                                       | epsLw      | Long-wave emittance               | 1            | Modelica.SIUnits.Emissivity                             | 
| eta              | eta                                         | eta               | eta                                         | eta        | Efficiency                        | 1            | Modelica.SIUnits.Efficiency                             | 
| ViewFac          | vieFac                                      |                   | vieFac                                      | vieFac     | View factor                       | 1            | BuildingSystems.Types.ViewFactor                        | 
| h                | h                                           | h                 | h                                           | h          | Specific enthalpy                 | J/kg         | Modelica.SIUnits.SpecificEnthalpy                       | 
| height           | h                                           | height            | h                                           | hZone / h  | Height                            | m            | Modelica.SIUnits.Length                                 | 
| I                |                                             |                   | I                                           | I          | Current                           | A            | Modelica.SIUnits.Current                                | 
| Irr              | H                                           |                   | H                                           | irr        | Solar irradiation                 | W/m2         | Modelica.SIUnits.RadiantEnergyFluenceRate               | 
| k                | k                                           |                   | n/a                                         | /          | Air path flow coefficient         | m3/(s.Pa)    | BuildingSystems.Types.FlowCoefficient                   | 
| lambda           |                                             | lambda            | k                                           | k          | Heat conductivity                 | W/(m.K)      | Modelica.SIUnits.ThermalConductivity                    | 
| latitudeDeg      | lat                                         | Latitude          | lat                                         | lat        | Latitude of the location          | deg          | BuildingSystems.Types.Angle_deg                         | 
| length           | length                                      | length            | length                                      | /          | Length                            | m            | Modelica.SIUnits.Length                                 | 
| longitudeDeg     | lon                                         | Longitude         | lon                                         | lon        | Longitude of the location         | deg          | BuildingSystems.Types.Angle_deg                         | 
| n                | n                                           | n                 |                                             | n          | "Number of something (1,2,3,...)" | 1            | Real                                                    | 
| m                | m                                           | m                 | m                                           | /          | Air path flow exponent            | 1            | Real                                                    | 
| m                | m                                           | m                 | m                                           | m          | Mass                              | kg           | Modelica.SIUnits.Mass                                   | 
| m_flow           | m_flow                                      | m_flow            | m_flow                                      | m_flow     | Mass flow rate                    | kg/s         | Modelica.SIUnits.MassFlowRate                           | 
| ny               |                                             |                   | nu                                          | /          | Kinematic viscosity               | m2/s         | Modelica.SIUnits.KinematicViscosity                     | 
| p                | p                                           | p                 | p                                           | p          | Pressure                          | Pa           | Modelica.SIUnits.Pressure                               | 
| P                | P                                           | P                 | P                                           | P / Q      | Power                             | W            | Modelica.SIUnits.Power                                  | 
| "posX,posY,PosZ" |                                             |                   | n/a                                         | /          | "Space coordinates (x,y,z dim.)"  | m            | Modelica.SIUnits.Length                                 | 
| posVec[3]        |                                             |                   | n/a                                         | /          | "position vector (x,y,z coord.)"  | m            | Modelica.SIUnits.Length                                 | 
| phi              | phi                                         |                   | phi                                         | /          | Relative humidity                 | 1            | BuildingSystems.Types.RelativeHumidity                  | 
| Pr               | Pr                                          |                   | Pr                                          | /          | Prandtl number                    | 1            | Modelica.SIUnits.PrandtlNumber                          | 
| Q                | Q                                           | Q                 | Q                                           | /          | Heat                              | J            | Modelica.SIUnits.Heat                                   | 
| Q_flow           | Q_flow                                      | Q_flow            | Q_flow                                      | Q / Q_flow | Heat flow rate                    | J/s          | Modelica.SIUnits.HeatFlowRate                           | 
| R                |                                             |                   | R                                           |            | Electrical resistance             | Ohm          | Modelica.SIUnits.Resistance                             | 
| rho              | rho in .Movers but d in .Sensors and .Media |                   | rho in .Movers but d in .Sensors and .Media |            | Density                           | kg/m3        | Modelica.SIUnits.Density                                | 
| Re               | Re                                          | Re                | Re                                          | Re         | Reynolds number                   | 1            | Modelica.SIUnits.ReynoldsNumber                         | 
| T                | T                                           | T                 | T                                           | T          | Thermodynamic temperature         | K            | Modelica.SIUnits.Temp_K                                 | 
| tau              |                                             | g                 | tau                                         | /          | Transmittance                     | 1            | Real                                                    | 
| time             | time                                        | time              | time                                        | time       | Time                              | s            | Modelica.SIUnits.Time                                   | 
| thickness        |                                             | "thickness, d"    | x                                           | /          | Thickness                         | m            | Modelica.SIUnits.Thickness                              | 
| U                | U                                           | U                 | U                                           | /          | Internal energy                   | J            | Modelica.SIUnits.Energy                                 | 
| U                |                                             |                   | V                                           |            | Voltage                           | V            | Modelica.SIUnits.Voltage                                | 
| v                | v                                           | "v, velocity"     | v                                           | v          | Velocity                          | m/s          | Modelica.SIUnits.Velocity                               | 
| vVec[3]          |                                             |                   | n/a                                         | /          | "Velocity vector (x,y,z comp.)"   | m/s          | Modelica.SIUnits.Velocity                               | 
| "vX, vY, vZ"     |                                             |                   | n/a                                         | /          | "Velocity magnitude (x,y,z dim.)" | m/s          | Modelica.SIUnits.Velocity                               | 
| V                | V                                           | V                 | V                                           | V          | Volume                            | m3           | Modelica.SIUnits.Volume                                 | 
| w                |                                             |                   | n/a                                         | /          | Water content                     | kg/m3        | Modelica.SIUnits.MassConcentration                      | 
| width            |                                             | width             | w                                           | /          | Width                             | m            | Modelica.SIUnits.Length                                 | 
| x                | X_w                                         | X                 | X_w                                         | /          | Absolute humidity                 | kg/kg        | Modelica.SIUnits.MassFraction                           | 
| Xi               | Xi                                          |                   | Xi                                          | /          | Mass fraction of substance i      | kg/kg        | Modelica.SIUnits.MassFraction                           | 


## Subscripts of variable names

| BuildingsSystems | Annex60  | AixLib         | Buildings | IDEAS                   | Meaning                    |  |  | 
|------------------|----------|----------------|-----------|-------------------------|----------------------------|--|--| 
|                  |          |                |           | not always a subscript! |                            |  |  | 
| Air              |          | air            | Air       | /                       | Air                        |  |  | 
| Amb              |          | amb            |           | amb                     | Ambient                    |  |  | 
| Azi              |          |                | Azi       | azi                     | Azimuth                    |  |  | 
| constant         | constant | const          |           | /                       | Constant value             |  |  | 
| Dec              |          |                | Dec       | dec                     | Declination                |  |  | 
| Deg              |          |                |           | /                       | Degree                     |  |  | 
| Der              |          |                |           | /                       | Derivation                 |  |  | 
| Dir              | Dir      | dir            | Dir       | /                       | Direct                     |  |  | 
| Dif              | Dif      | diff           | Dif       | SolDif / Dif            | Diffuse                    |  |  | 
| flow             | flow     | flow           | flow      | flow                    | Flow of energy or mass     |  |  | 
| Hor              | Hor      | horizontal     | Hor       | horizontal              | Horizontal                 |  |  | 
| Hr               | Hou      |                | Hou       | /                       | Hour                       |  |  | 
| Inc              | Inc      |                | Inc       | /                       | Incident                   |  |  | 
| Layers           |          |                | Lay       | Lay                     | Layers of a construction   |  |  | 
| Mean             |          |                |           |                         | Mean value                 |  |  | 
| Nodes            |          |                |           |                         | Numerical nodes            |  |  | 
| nominal          | nominal  | "nominal, nom" | nominal   | nominal                 | Nominal value              |  |  | 
| Sat              | Sat      | sat            | Sat       | /                       | Saturation                 |  |  | 
| start            | start    | start          | start     | start                   | Start value                |  |  | 
| Til              | Til      |                | Til       | /                       | Tilted                     |  |  | 
| Tot              |          |                | Tot       | /                       | Total                      |  |  | 
| "X, Y, Z"        |          |                |           | /                       | Subscripts of the 3D space |  |  | 
| Ver              |          |                |           | vertical                | Vertical                   |  |  | 
| Zen              |          |                | Zen       | zen                     | Zenith                     |  |  | 


## Exception

**There are some exceptions for**
- Flow variables: e.g. Q_flow, m_flow, ...
- Start variables: e.g. T_start, p_start ...
- Indices of ports: e.g. port_a, port_b, heatPort_x1, heatPort_x2, radiationPort_in, radiationPort_out ...
- Nominal variables: e.g. T_nominal, m_flow_nominal ...
- Constant variables: e.g. x_constant ...