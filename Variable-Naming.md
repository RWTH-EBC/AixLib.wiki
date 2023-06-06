This is a copy of the IBPSA Project 1 naming convention table (June 2019). # _afu: Einfach nur weg oder darauf verweisen, dass es eine Kopie der buildings Konvention ist?_

## Naming conventions

| Meaning                         | Buildings(desired convention)               | AixLib(current version) | SI unit      | Modelica Type                                           |
|---------------------------------|---------------------------------------------|-------------------------|--------------|---------------------------------------------------------|
| Area                            | A                                           | A, area                 | m2           | Modelica.SIUnits.Area                                   |
| Short-wave absorptance          | absSol                                      | solar_absorptance       | 1            | BuildingSystems.Types.Absorptance                       |
| Convective heat transfer coeff. | h                                           | hConv (former: alpha)   | W/(m2.K)     | Modelica.SIUnits.SurfaceCoefficientOfHeatTransfer       |
| Angle in radiant                | ang                                         |                         | rad          | Modelica.SIUnits.Angle                                  |
| Angle in degree                 | n/a                                         |                         | deg          | BuildingSystems.Types.Angle_deg                         |
| Moisture transfer coefficient   | n/a                                         |                         | kg/(m2.Pa.s) | BuildingSystems.Types.MoistureTransferCoefficient       |
| Specific heat capacity          | c                                           |                         | J/(kg.K)     | Modelica.SIUnits.SpecificHeatCapacity                   |
| Spec. heat capacity (const. p)  | cp                                          | cp                      | J/(kg.K)     | Modelica.SIUnits.SpecificHeatCapacityAtConstantPressure |
| Spec. heat capacity (const. V)  | n/a                                         |                         | J/(kg.K)     | Modelica.SIUnits.SpecificHeatCapacityAtConstantVolume   |
| Heat capacity                   | C                                           | C                       | J/K          | Modelica.SIUnits.HeatCapacity                           |
| Liquid transport conductance    | n/a                                         |                         | kg/(s.m)     | BuildingSystems.Types.CoefficientOfLiquidTransport      |
| Moisture diffusion conductance  | n/a                                         |                         | kg/(s.Pa)    | BuildingSystems.Types.CoefficientOfMoistureDiffusion    |
| Thermal conductance             | UA                                          |                         | W/K          | Modelica.SIUnits.ThermalConductance                     |
| Diameter                        | diameter                                    | diameter, d             | m            | Modelica.SIUnits.Diameter                               |
| Distance                        |                                             |                         | m            | Modelica.SIUnits.Length                                 |
| Pressure difference             | dp                                          | dp                      | Pa           | Modelica.SIUnits.PressureDifference                     |
| Differential length in 3D space |                                             |                         | m            | Modelica.SIUnits.Length                                 |
| Long-wave emittance             | absIR                                       | eps                     | 1            | Modelica.SIUnits.Emissivity                             |
| Efficiency                      | eta                                         | eta                     | 1            | Modelica.SIUnits.Efficiency                             |
| View factor                     | vieFac                                      |                         | 1            | BuildingSystems.Types.ViewFactor                        |
| Specific enthalpy               | h                                           | h                       | J/kg         | Modelica.SIUnits.SpecificEnthalpy                       |
| Height                          | h                                           | height                  | m            | Modelica.SIUnits.Length                                 |
| Current                         | I                                           |                         | A            | Modelica.SIUnits.Current                                |
| Solar irradiation               | H                                           |                         | W/m2         | Modelica.SIUnits.RadiantEnergyFluenceRate               |
| Air path flow coefficient       | n/a                                         |                         | m3/(s.Pa)    | BuildingSystems.Types.FlowCoefficient                   |
| Heat conductivity               | k                                           | lambda                  | W/(m.K)      | Modelica.SIUnits.ThermalConductivity                    |
| Latitude of the location        | lat                                         | Latitude                | deg          | BuildingSystems.Types.Angle_deg                         |
| Length                          | length                                      | length                  | m            | Modelica.SIUnits.Length                                 |
| Longitude of the location       | lon                                         | Longitude               | deg          | BuildingSystems.Types.Angle_deg                         |
| Number of something (1,2,3,...) |                                             | n                       | 1            | Real                                                    |
| Air path flow exponent          | m                                           | m                       | 1            | Real                                                    |
| Mass                            | m                                           | m                       | kg           | Modelica.SIUnits.Mass                                   |
| Mass flow rate                  | m_flow                                      | m_flow                  | kg/s         | Modelica.SIUnits.MassFlowRate                           |
| Kinematic viscosity             | nu                                          |                         | m2/s         | Modelica.SIUnits.KinematicViscosity                     |
| Pressure                        | p                                           | p                       | Pa           | Modelica.SIUnits.Pressure                               |
| Power                           | P                                           | P                       | W            | Modelica.SIUnits.Power                                  |
| Space coordinates (x,y,z dim.)  | n/a                                         |                         | m            | Modelica.SIUnits.Length                                 |
| position vector (x,y,z coord.)  | n/a                                         |                         | m            | Modelica.SIUnits.Length                                 |
| Relative humidity               | phi                                         |                         | 1            | BuildingSystems.Types.RelativeHumidity                  |
| Prandtl number                  | Pr                                          |                         | 1            | Modelica.SIUnits.PrandtlNumber                          |
| Heat                            | Q                                           | Q                       | J            | Modelica.SIUnits.Heat                                   |
| Heat flow rate                  | Q_flow                                      | Q_flow                  | J/s          | Modelica.SIUnits.HeatFlowRate                           |
| Electrical resistance           | R                                           |                         | Ohm          | Modelica.SIUnits.Resistance                             |
| Density                         | rho in .Movers but d in .Sensors and .Media |                         | kg/m3        | Modelica.SIUnits.Density                                |
| Reynolds number                 | Re                                          | Re                      | 1            | Modelica.SIUnits.ReynoldsNumber                         |
| Thermodynamic temperature       | T                                           | T                       | K            | Modelica.SIUnits.Temp_K                                 |
| Transmittance                   | tau                                         | g                       | 1            | Real                                                    |
| Time                            | time                                        | time                    | s            | Modelica.SIUnits.Time                                   |
| Thickness                       | x                                           | thickness, d            | m            | Modelica.SIUnits.Thickness                              |
| Internal energy                 | U                                           | U                       | J            | Modelica.SIUnits.Energy                                 |
| Voltage                         | V                                           |                         | V            | Modelica.SIUnits.Voltage                                |
| Velocity                        | v                                           | v, velocity             | m/s          | Modelica.SIUnits.Velocity                               |
| Velocity vector (x,y,z comp.)   | n/a                                         |                         | m/s          | Modelica.SIUnits.Velocity                               |
| Velocity magnitude (x,y,z dim.) | n/a                                         |                         | m/s          | Modelica.SIUnits.Velocity                               |
| Volume                          | V                                           | V                       | m3           | Modelica.SIUnits.Volume                                 |
| Water content                   | n/a                                         |                         | kg/m3        | Modelica.SIUnits.MassConcentration                      |
| Width                           | w                                           | width                   | m            | Modelica.SIUnits.Length                                 |
| Absolute humidity               | X_w                                         | X                       | kg/kg        | Modelica.SIUnits.MassFraction                           |
| Mass fraction of substance i    | Xi                                          |                         | kg/kg        | Modelica.SIUnits.MassFraction                           |

## Exception

**There are some exceptions for**
- Flow variables: e.g. Q_flow, m_flow, ...
- Start variables: e.g. T_start, p_start ...
- Indices of ports: e.g. port_a, port_b, heatPort_x1, heatPort_x2, radiationPort_in, radiationPort_out ...
- Nominal variables: e.g. T_nominal, m_flow_nominal ...
- Constant variables: e.g. x_constant ...
- Bus connector: [here](https://github.com/RWTH-EBC/AixLib/wiki/Expandable-connector-(bus-connector)-in-systems-package)