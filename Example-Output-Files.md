Fluid and solid-phase output files are in Tecplot ASCII format. They can be read directly with Tecplot, or with Matlab/Excel/Pandas data importing for CSV data. Columns are different variables, rows are grid points (including end points), and individual files are time snapshots. Header information is in the first three lines, and auxiliary data is in the last three lines.

# Fluid-phase output file
The name of the input file used:
> `TITLE = "post_ignition"`

The variables in the file, i.e. column names. These are abridged here with an ellipsis (`...`) for clarity. **Note:** Here, `X` refers to the grid point position, with the origin at the fluid-solid interface.
> `VARIABLES = "X", "u", "ZBilger", "RHO", "V", "T", "Zl", "md", "Td", "Y_AR", "Y_H", "Y_O", "Y_OH", ... , "Y_N2"`

Number of grid points (including end points) and Tecplot-specific formatting information:
> `ZONE I=112, F=POINT`

Data in SI units:
> `0            0    0.0200365     0.271303            0      1299.91   0.00133039  5.23661e-12      426.475            0  2.24723e-08  1.38544e-05  8.40135e-05  ...     0.766992`

> `...`

Strain rate [1/s] used in this simulation:
> `DATASETAUXDATA a = "7.12"`

Wall heat flux [W/m2] at this snapshot (at fluid-solid interface):
> `DATASETAUXDATA qwall = "8892.39"`

Simulation time [s]:
> `DATASETAUXDATA time = "0.382"`

# Solid-phase output file
Identical format as fluid-phase output. Only two columns are output in the solid phase: the solid grid point position `X_S` [m] with the origin at the fluid-solid interface, and the solid temperature `T_S` [K].

# Ignition summary file
For simulations with `mode = "ignition"` specified `[Run_mode]` that achieve the ignition condition before the maximum simulation time, this is always in a file named `ignition_data.csv` in the same directory as the solution outputs.

Column names are self-explanitory. The chemical species output here are the same as those specified as `output_species` in `[IO]`.
> `row_index,iteration,time,x,dx_avg,u,ZBilger,rho,V,T,Zl,md,Td,Y_NC12H26,Y_CO,Y_OH`
> `221,26606,0.26606,0.00247192,0.000153421,-0.0172737,0.0144842,0.233895,5.90711,1500.18,0.0016322,6.42459e-12,419.186,7.31162e-13,0.00548088,0.000613176`
