# `[BCs]`

## `[BCs.Inlet]`

### `[BCs.Inlet.Gas]`
`T = DOUBLE`: [K] gas-phase inlet temperature

`X = STRING`: gas-phase inlet composition, specified as `"SPECIES1:MOLEFRAC1,SPECIES2:MOLEFRAC2"`

`u = DOUBLE`: [m/s] inlet velocity

### `[BCs.Inlet.Spray]`
`Z_l = DOUBLE`: [-] inlet liquid-gas mass ratio, Z_l

`D_d = DOUBLE`: [m] inlet droplet diameter

`T_d = DOUBLE`: [K] inlet droplet temperature

## `[BCs.Wall_Interior]`

### `[BCs.Wall_Interior.Gas]`
**If `conjugate = false` in `[Physics.Solid]`:**
> `type = STRING`: the type of boundary condition applied at the fluid-solid interface. Supported options are `"adiabatic"` and `"isothermal"`.

> `T = DOUBLE`: [K] the isothermal wall temperature if `type = "isothermal"`

**If `conjugate = true` in `[Physics.Solid]`:**
> `match_T = true`: gas phase matching criterion at the fluid-solid interface using temperature.

### `[BCs.Wall_Interior.Spray]`
**If `spray = true` in `[Physics.Spray]`:**
> `filming = false`: No filming model supported; hot surface ignition of practical fuels occurs at temperatures above Leidenfrost condition.

### [BCs.Wall_Interior.Solid]
**If `conjugate = true` in `[Physics.Solid]`:**
> `match_q = true`: solid phase matching criterion at the fluid-solid interface using wall heat flux.

## `[BCs.Wall_Exterior]`
**If `conjugate = true` in `[Physics.Solid]`:**
> `T = DOUBLE`: [K] the isothermal condition on the solid exterior