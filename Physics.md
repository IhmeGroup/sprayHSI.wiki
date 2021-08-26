# `[Physics]`

`p = DOUBLE`: [Pa] system pressure

## `[Physics.Gas]`
`mech_file = STRING`: path to the chemical mechanism, in Cantera ctml format (.xml). If IhmeGroup's Cantera is linked, this can be a reduced mechanism with QSS species specified in IhmeGroup Cantera format.

`phase_name = STRING`: (non-QSS) phase name in the mechanism file

`qss = BOOL`: whether or not the mechanism contains QSS species

`reacting = BOOL`: whether or not chemical source terms are included in the species and temperature equations 

`fuel = STRING`: the fuel species and their mole fractions for computing the Bilger mixture fraction, e.g. `"SPECIES1:MOLEFRAC1,SPECIES2,MOLEFRAC2"`

`oxidizer = STRING`: the oxidizer species and their mole fractions for computing the Bilger mixture fraction, same format as for fuel

## `[Physics.Spray]`
`spray = BOOL`: whether or not to include a spray phase

`species = STRING`: chemical composition of the spray. Currently, only `"NC12H26:1.0"` is supported (see `FitLiquid.cpp`).

`spray_gas_slip = BOOL`: whether spray-gas slip is included. Currently, only `false` is supported.

`properties = STRING`: how to evaluate liquid properties. Currently, only `"fit"` is supported, which uses algebraic fits to NIST data.

## `[Physics.Solid]`
`conjugate = BOOL`: whether or not to include 1D heat transfer in solid phase

`thermal_conductivity = DOUBLE`: [W/m.K] thermal conductivity of the solid

`density = DOUBLE`: [kg/m3] density of the solid

`heat_capacity = DOUBLE`: [J/kg.K] heat capacity of the solid