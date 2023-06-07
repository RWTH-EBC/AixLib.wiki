This is a copy of the IBPSA Project 1 naming convention table (June 2019). # _afu: Einfach nur weg oder darauf verweisen, dass es eine Kopie der buildings Konvention ist?_

## Naming conventions

| Meaning                         | Buildings(desired convention)               | AixLib(current version) | SI unit      | Modelica Type                                            |
|---------------------------------|---------------------------------------------|-------------------------|--------------|----------------------------------------------------------|
| Area                            | A                                           | A, area                 | m2           | Modelica.Units.SI.Area                                   |
| Short-wave absorptance          | absSol                                      | solar_absorptance       | 1            | BuildingSystems.Types.Absorptance                        |
| Convective heat transfer coeff. | h                                           | hConv (former: alpha)   | W/(m2.K)     | Modelica.Units.SI.SurfaceCoefficientOfHeatTransfer       |
| Angle in radiant                | ang                                         |                         | rad          | Modelica.Units.SI.Angle                                  |
| Angle in degree                 | n/a                                         |                         | deg          | BuildingSystems.Types.Angle_deg                          |
| Moisture transfer coefficient   | n/a                                         |                         | kg/(m2.Pa.s) | BuildingSystems.Types.MoistureTransferCoefficient        |
| Specific heat capacity          | c                                           |                         | J/(kg.K)     | Modelica.Units.SI.SpecificHeatCapacity                   |
| Spec. heat capacity (const. p)  | cp                                          | cp                      | J/(kg.K)     | Modelica.Units.SI.SpecificHeatCapacityAtConstantPressure |
| Spec. heat capacity (const. V)  | n/a                                         |                         | J/(kg.K)     | Modelica.Units.SI.SpecificHeatCapacityAtConstantVolume   |
| Heat capacity                   | C                                           | C                       | J/K          | Modelica.Units.SI.HeatCapacity                           |
| Liquid transport conductance    | n/a                                         |                         | kg/(s.m)     | BuildingSystems.Types.CoefficientOfLiquidTransport       |
| Moisture diffusion conductance  | n/a                                         |                         | kg/(s.Pa)    | BuildingSystems.Types.CoefficientOfMoistureDiffusion     |
| Thermal conductance             | UA                                          |                         | W/K          | Modelica.Units.SI.ThermalConductance                     |
| Diameter                        | diameter                                    | diameter, d             | m            | Modelica.Units.SI.Diameter                               |
| Distance                        |                                             |                         | m            | Modelica.Units.SI.Length                                 |
| Pressure difference             | dp                                          | dp                      | Pa           | Modelica.Units.SI.PressureDifference                     |
| Differential length in 3D space |                                             |                         | m            | Modelica.Units.SI.Length                                 |
| Long-wave emittance             | absIR                                       | eps                     | 1            | Modelica.Units.SI.Emissivity                             |
| Efficiency                      | eta                                         | eta                     | 1            | Modelica.Units.SI.Efficiency                             |
| View factor                     | vieFac                                      |                         | 1            | BuildingSystems.Types.ViewFactor                         |
| Specific enthalpy               | h                                           | h                       | J/kg         | Modelica.Units.SI.SpecificEnthalpy                       |
| Height                          | h                                           | height                  | m            | Modelica.Units.SI.Length                                 |
| Current                         | I                                           |                         | A            | Modelica.Units.SI.Current                                |
| Solar irradiation               | H                                           |                         | W/m2         | Modelica.Units.SI.RadiantEnergyFluenceRate               |
| Air path flow coefficient       | n/a                                         |                         | m3/(s.Pa)    | BuildingSystems.Types.FlowCoefficient                    |
| Heat conductivity               | k                                           | lambda                  | W/(m.K)      | Modelica.Units.SI.ThermalConductivity                    |
| Latitude of the location        | lat                                         | Latitude                | deg          | BuildingSystems.Types.Angle_deg                          |
| Length                          | length                                      | length                  | m            | Modelica.Units.SI.Length                                 |
| Longitude of the location       | lon                                         | Longitude               | deg          | BuildingSystems.Types.Angle_deg                          |
| Number of something (1,2,3,...) |                                             | n                       | 1            | Real                                                     |
| Air path flow exponent          | m                                           | m                       | 1            | Real                                                     |
| Mass                            | m                                           | m                       | kg           | Modelica.Units.SI.Mass                                   |
| Mass flow rate                  | m_flow                                      | m_flow                  | kg/s         | Modelica.Units.SI.MassFlowRate                           |
| Kinematic viscosity             | nu                                          |                         | m2/s         | Modelica.Units.SI.KinematicViscosity                     |
| Pressure                        | p                                           | p                       | Pa           | Modelica.Units.SI.Pressure                               |
| Power                           | P                                           | P                       | W            | Modelica.Units.SI.Power                                  |
| Space coordinates (x,y,z dim.)  | n/a                                         |                         | m            | Modelica.Units.SI.Length                                 |
| position vector (x,y,z coord.)  | n/a                                         |                         | m            | Modelica.Units.SI.Length                                 |
| Relative humidity               | phi                                         |                         | 1            | BuildingSystems.Types.RelativeHumidity                   |
| Prandtl number                  | Pr                                          |                         | 1            | Modelica.Units.SI.PrandtlNumber                          |
| Heat                            | Q                                           | Q                       | J            | Modelica.Units.SI.Heat                                   |
| Heat flow rate                  | Q_flow                                      | Q_flow                  | J/s          | Modelica.Units.SI.HeatFlowRate                           |
| Electrical resistance           | R                                           |                         | Ohm          | Modelica.Units.SI.Resistance                             |
| Density                         | rho in .Movers but d in .Sensors and .Media |                         | kg/m3        | Modelica.Units.SI.Density                                |
| Reynolds number                 | Re                                          | Re                      | 1            | Modelica.Units.SI.ReynoldsNumber                         |
| Thermodynamic temperature       | T                                           | T                       | K            | Modelica.Units.SI.Temperature                            |
| Transmittance                   | tau                                         | g                       | 1            | Real                                                     |
| Time                            | time                                        | time                    | s            | Modelica.Units.SI.Time                                   |
| Thickness                       | x                                           | thickness, d            | m            | Modelica.Units.SI.Thickness                              |
| Internal energy                 | U                                           | U                       | J            | Modelica.Units.SI.Energy                                 |
| Voltage                         | V                                           |                         | V            | Modelica.Units.SI.Voltage                                |
| Velocity                        | v                                           | v, velocity             | m/s          | Modelica.Units.SI.Velocity                               |
| Velocity vector (x,y,z comp.)   | n/a                                         |                         | m/s          | Modelica.Units.SI.Velocity                               |
| Velocity magnitude (x,y,z dim.) | n/a                                         |                         | m/s          | Modelica.Units.SI.Velocity                               |
| Volume                          | V                                           | V                       | m3           | Modelica.Units.SI.Volume                                 |
| Water content                   | n/a                                         |                         | kg/m3        | Modelica.Units.SI.MassConcentration                      |
| Width                           | w                                           | width                   | m            | Modelica.Units.SI.Length                                 |
| Absolute humidity               | X_w                                         | X                       | kg/kg        | Modelica.Units.SI.MassFraction                           |
| Mass fraction of substance i    | Xi                                          |                         | kg/kg        | Modelica.Units.SI.MassFraction                           |

## Subscripts of variable names

|           Meaning          | Buildings |    AixLib    |
|:--------------------------:|:---------:|:------------:|
| Air                        | Air       | air          |
| Ambient                    |           | amb          |
| Azimuth                    | Azi       |              |
| Constant value             |           | const        |
| Declination                | Dec       |              |
| Degree                     |           |              |
| Derivation                 |           |              |
| Direct                     | Dir       | dir          |
| Diffuse                    | Dif       | diff         |
| Flow of energy or mass     | flow      | flow         |
| Horizontal                 | Hor       | horizontal   |
| Hour                       | Hou       |              |
| Incident                   | Inc       |              |
| Layers of a construction   | Lay       |              |
| Mean value                 |           |              |
| Numerical nodes            |           |              |
| Nominal value              | nominal   | nominal, nom |
| Saturation                 | Sat       | sat          |
| Start value                | start     | start        |
| Tilted                     | Til       |              |
| Total                      | Tot       |              |
| Subscripts of the 3D space |           |              |
| Vertical                   |           |              |
| Zenith                     | Zen       |              |


## Exception

**There are some exceptions for**
- Flow variables: e.g. Q_flow, m_flow, ...
- Start variables: e.g. T_start, p_start ...
- Indices of ports: e.g. port_a, port_b, heatPort_x1, heatPort_x2, radiationPort_in, radiationPort_out ...
- Nominal variables: e.g. T_nominal, m_flow_nominal ...
- Constant variables: e.g. x_constant ...
- Bus connector: [here](https://github.com/RWTH-EBC/AixLib/wiki/Expandable-connector-(bus-connector)-in-systems-package)