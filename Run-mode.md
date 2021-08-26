# `[Run_mode]`
`mode = STRING`: the type of simulation to be performed. Currently, `"ignition"` and `"standard"` are supported.

## `mode = "ignition"`
The simulation with proceed until the ignition condition is met (checking every time step, irrespective of the `output_interval`), at which point a summary of ignition information will be written to `output_path`/ignition_data.csv and the simulation will stop.

`ignition_condition = STRING`: the condition used to determine if ignition has been achieved. Currently, only `"T_max"` is supported.

`T_max = DOUBLE`: [K] for `ignition_condition = "T_max"`, the temperature defined as the ignition criterion.