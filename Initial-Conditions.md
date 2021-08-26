# `[ICs]`

For user-defined initial conditions, specify the following:

**Gas and Solid phase temperature profiles:**

`type = STRING`: type of initial condition to be applied. Supported are `"constant_T"` and `"linear_T"`.

`T = DOUBLE`: [K] if `type = "constant_T"`, the constant temperature value to be applied to interior grid points.

**If `type = "linear_T"` is specified:**
> If `conjugate = false`, then an isothermal wall must be used. A linear profile will be assigned to the gas phase between the inlet temperature and the wall temperature.
> If `conjugate = true`, then a no-flow steady-state profile will be applied to both solid and gas phases between the gas-phase inlet temperature and the exterior wall temperature, taking into account the varying thermal properties between the phases.

## `[ICs.Gas]`
`X = STRING`: constant initial gas-phase species profile, e.g. `"SPECIES1:MOLEFRACTION1,SPECIES2:MOLEFRACTION2"`

## `[ICs.Spray]`
**If `spray = true` is specified in `[Physics.Spray]`:**
>`Z_l = DOUBLE`: [-] constant initial value of Z_l. If no spray is initially desired, use `Z_l = 0.0`.

>`m_d = DOUBLE`: [kg] constant initial value of m_d. **If no spray is initially desired, use `m_d = 1.0e-300`** to avoid singularity in governing equations.

>`T_d = DOUBLE`: [K] constant initial value of T_d. If no spray is initially desired, use a value less than the saturation temperature of the liquid fuel.

# Restart from File
Simply include the following lines, with no other instructions specified for the initial conditions. File outputs from the simulations can be used as restart files. Both gas and solid files are needed in the same directory if `conjugate = true`, but only the gas phase file should be specified here; the solid phase file is found in the same directory based on the output file naming convention. Interpolation is supported so long as domain lengths remain unchanged.

```
[ICs]
restart = /path/to/file.dat
```