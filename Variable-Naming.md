This is an updated copy of the IBPSA Project 1 naming convention table (June 2019). It contains variable names that do not conform to the naming conventions in the [Buildings.UsersGuide](https://simulationresearch.lbl.gov/modelica/releases/latest/help/Buildings_UsersGuide.html#Buildings.UsersGuide.Conventions) or where the naming differs between the Building library and the AixLib library. It is not a complete list of all exceptions to the naming conventions.

## Naming conventions

Meaning | Buildings | AixLib | SI unit | Modelica Type
-- | -- | -- | -- | --
Absolute   humidity | X_w | X, hum | kg/kg | Modelica.Units.SI.MassFraction
Air path   flow exponent | m | m | 1 | Real
Angle in   radiant | ang |   | rad | Modelica.Units.SI.Angle
Area | A | A, area | m2 | Modelica.Units.SI.Area
Convective   heat transfer coeff. | hCon | hCon | W/(m2.K) | Modelica.Units.SI.SurfaceCoefficientOfHeatTransfer
Current | I, i | I | A | Modelica.Units.SI.Current
Density | rho in .Movers but d in .Sensors   and .Media | rho in .Movers but d in .Sensors   and .Media | kg/m3 | Modelica.Units.SI.Density
Diameter | diameter, d | diameter, d, D, diam | m | Modelica.Units.SI.Diameter
Efficiency | eta, eps | eta, eff | 1 | Modelica.Units.SI.Efficiency
Electrical   resistance | R | R | Ohm | Modelica.Units.SI.Resistance
Heat | Q | Q | J | Modelica.Units.SI.Heat
Heat   capacity | C | C | J/K | Modelica.Units.SI.HeatCapacity
Heat   conductivity | lambda, k | lambda, k | W/(m.K) | Modelica.Units.SI.ThermalConductivity
Height | h | height, h | m | Modelica.Units.SI.Length
Internal   energy | U | U | J | Modelica.Units.SI.Energy
Kinematic   viscosity | nu | nu | m2/s | Real
Latitude   of the location | lat, latitude | lat, Latitude, latitude | deg | Modelica.Units.SI.Angle
Length | length, len | length | m | Modelica.Units.SI.Length
Longitude   of the location | lon | Longitude | deg | BuildingSystems.Types.Angle_deg
Long-wave   emittance | absIR, eps, a | eps, a, emissivity | 1 | Modelica.Units.SI.Emissivity
Mass | m | m | kg | Modelica.Units.SI.Mass
Number of   something (1,2,3,...) | n, N | n, N | 1 | Real
Prandtl   number | Pr | Pr | 1 | Modelica.Units.SI.PrandtlNumber
Relative   humidity | phi | relHum, phi | 1 | Real
Reynolds   number | Re | Re | 1 | Modelica.Units.SI.ReynoldsNumber
Short-wave   absorptance | absSol | solar_absorptance | 1 | BuildingSystems.Types.Absorptance
Solar   irradiation | H | H, I | W/m2 | Modelica.Units.SI.RadiantEnergyFluenceRate
Spec.   heat capacity (const. p) | cp | cp | J/(kg.K) | Modelica.Units.SI.SpecificHeatCapacityAtConstantPressure
Specific   enthalpy | h | h | J/kg | Modelica.Units.SI.SpecificEnthalpy
Specific   heat capacity | c | c | J/(kg.K) | Modelica.Units.SI.SpecificHeatCapacity
Thermal   conductance | UA | UA, C | W/K | Modelica.Units.SI.ThermalConductance
Thickness | thickness, x, d | thickness, d, s | m | Modelica.Units.SI.Thickness
Time | time | time | s | Modelica.Units.SI.Time
Transmittance | g, tau, tra | tau | 1 | Real
Velocity | v | v, velocity | m/s | Modelica.Units.SI.Velocity
Voltage | V | V | V | Modelica.Units.SI.Voltage
Volume | V, vol | V, vol, volume | m3 | Modelica.Units.SI.Volume
Width | w | width | m | Modelica.Units.SI.Length

## Exceptions

**There are some exceptions for**
- Flow variables: e.g. Q_flow, m_flow, ...
- Start variables: e.g. T_start, p_start ...
- Indices of ports: e.g. port_a, port_b, heatPort_x1, heatPort_x2, radiationPort_in, radiationPort_out ...
- Nominal variables: e.g. T_nominal, m_flow_nominal ...
- Constant variables: e.g. x_const ...
- Bus connector: [here](https://github.com/RWTH-EBC/AixLib/wiki/Expandable-connector-(bus-connector)-in-systems-package)