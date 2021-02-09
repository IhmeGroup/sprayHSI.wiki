# Command-line outputs
`verbose = BOOL`: `true` gives highly verbose command-line outputs of all intermediate quantities evaluated by the solver. Useful for debugging purposes. Otherwise, set to `false`.

# File outputs
`output_interval = INT`: Output to command-line and to file every `output_interval` outer time steps (`dt`).

`output_path = STRING`: Output path for file outputs.

`output_species = [STRING1,...]`: List of chemical species to be outputted to command-line. Note that all species are always outputted to file, in order to allow for restart from file capability.