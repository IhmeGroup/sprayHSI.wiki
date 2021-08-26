# `[Run_mode]`
`mode = STRING`: the type of simulation to be performed. Currently, `"ignition"` and `"standard"` are supported.

## `mode = "ignition"`
The simulation with proceed until the ignition condition is met (checking every time step, irrespective of the `output_interval`), at which point a summary of ignition information will be written to `output_path`/ignition_data.csv and the simulation will stop. **Note:** the command-line argument `row_index` must be provided. If it is unneeded, use a value of `0`. See Example Job Scripts for more information.

`ignition_condition = STRING`: the condition used to determine if ignition has been achieved. Currently, only `"T_max"` is supported.

`T_max = DOUBLE`: [K] for `ignition_condition = "T_max"`, the temperature defined as the ignition criterion.

## `mode = "standard"`
The simulation will proceed until either the iteration or maximum time condition is met. No other values need to be set in this section. See Mesh for more information.