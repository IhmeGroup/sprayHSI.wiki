# `[Numerics]`
`openMP_threads = INT`: the number of openMP threads to be used during the simulation. If no vectorization is desired (or possible), specify `1`.

`time_scheme = STRING`: the time stepping scheme. The following schemes are supported: `"fwd_euler"`, a simple explicit Euler scheme; `"TVD_RK3"`, a TVD 3rd-order explicit Runge-Kutta scheme; and `"CVODE"`, a backward-differencing scheme from SUNDIALS. For realistic/stiff chemical mechanisms, `"CVODE"` is recommended.

## If `time_scheme = "CVODE"`
`cvode_abstol = DOUBLE`: absolute tolerance for the scheme. A reasonable choice: `1.0e-5`

`cvode_reltol = DOUBLE`: relative tolerance for the scheme. A reasonable choice: `1.0e-5`

`cvode_maxsteps = INT`: The maximum number of sub-steps within a time steps. For `dt = `.0e-5`, a reasonable choice is `1000`.

## If `spray = true` in `[Physics.Spray]`
`av_Zl = DOUBLE`: artificial viscosity for Z_l. A reasonable choice: `1.0e-6`

`av_md = DOUBLE`: artificial viscosity for m_d. A reasonable choice: `1.0e-6`

`av_Td = DOUBLE`: artificial viscosity for T_d. A reasonable choice: `1.0e-6`