# Basic job submission
The settings for the simulation should be specified in an input file, e.g. `input.in`. Assuming the solver executable has been added to the `PATH` environment variable, the following command-line command can either be run interactively:
```
Hiemenz_solver -i ./input.in
```
To pipe the command-line outputs to a file `output.txt` for later viewing, issue the following command:
```
Hiemenz_solver -i ./input.in > output.txt
```

# Job submission with command-line modifications
Command-line modifications are useful if running multiple jobs for a parametric study, since it avoids needing to modify the input file for each job. Modifications are supported to number of fluid grid points `N`, fluid domain length `L`, gas-phase inlet temperature `T_in`, gas-phase inlet composition `X_in`, one of gas-phase inlet mass flux `mdot` or inflow velocity `u_in`, inflow liquid-to-gas mass ratio `Z_l_in`, one of inflow droplet mass `m_d_in` or droplet diameter `D_d_in`, wall temperature `T_wall` when `conjugate = false`, external solid temperature `T_s_ext` when `conjugate = true`, system pressure `p_sys`. The composition can be reset to a constant profile via `X_0` using the format `"SPECIES1:MOLEFRAC1,SPECIES2:MOLEFRAC2"`. The `row_index` is useful for keeping track of ignition parameter studies and must be set when `mode = "ignition"` in `[Run_mode]`.
```
echo "Running solver"
Hiemenz_solver -i ./input.in -row_index 221 -u_in 0.1424 -T_s_ext 1300.0000 -D_d_in 0.000091 -Z_l_in 0.0670

echo "Done."
```