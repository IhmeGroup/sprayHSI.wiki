# Command-line outputs
`verbose = BOOL`: `true` gives highly verbose command-line outputs of all intermediate quantities evaluated by the solver. Useful for debugging purposes. Otherwise, set to `false`.

# File outputs
`output_interval = INT`: Output to command-line and to file every `output_interval` outer time steps (`dt`).

`output_path = STRING`: Output path for file outputs. 
*  If `mode = "standard"` is specified in `[Run_mode]`, fluid-phase output files will have the name `NAME_iter_ITER.dat` and solid-phase output files `NAME_solid_iter_ITER.dat`, where `NAME` is the name of the input file, e.g. `input.in`, and `ITER` is the iteration number of the solution output. 
*  If `mode = "ignition"` is instead specified, prior to ignition fluid and solid-phase output files will have the names `NAME_iter_ITER_notign.dat` and `NAME_solid_iter_ITER_notign.dat`, output at each `output_interval`. If the ignition condition is met at a particular time step, then at that time step the files `NAME_iter_ITER_ign.dat` and `NAME_solid_iter_ITER_ign.dat` are output prior to the simulation stopping.

`output_species = [STRING1,...]`: List of chemical species to be outputted to command-line. Note that all species are always outputted to file, in order to allow for restart from file capability.