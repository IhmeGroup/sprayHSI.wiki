# `[Mesh]`

## `[Mesh.Time]`
`time_max = DOUBLE`: [s] stopping time for the simulation, if an ignition criterion or iteration criterion is not met.

`iteration_max = INT`: [-] stopping iteration for the simulation, if an ignition criterion or maximum time criterion is not met.

`dt = DOUBLE`: [s] outer time step for time stepping scheme. The solid phase is always updated using an explicit scheme following the outer time step, but the fluid phases are updated according to `time_scheme` in `[Numerics]`.

## `[Mesh.Space]`
### `[Mesh.Space.Fluid]`
The gas and spray phases use the same mesh, hence 'fluid'.

`N = INT`: number of finite-difference grid points in fluid domain

`L = DOUBLE`: [m] length of fluid domain

`spacing = STRING`: type of grid spacing. Supported types are `"constant"`, resulting in constant grid spacing, and `"geometric"`, resulting in geometric spacing clustered at the fluid-solid interface.

`wall_spacing = DOUBLE`: [m] if `spacing = "geometric"` is specified, specifies the spacing of the first grid point away from the fluid-solid interface.

### `[Mesh.Space.Solid]`
Specified identically as in the fluid phase.