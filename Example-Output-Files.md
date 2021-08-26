Fluid and solid-phase output files are in Tecplot ASCII format. They can be read directly with Tecplot, or with Matlab/Excel/Pandas data importing for CSV data. Columns are different variables, rows are grid points (including end points), and individual files are time snapshots. Header information is in the first three lines, and auxiliary data is in the last three lines.

# Fluid-phase output file
The name of the input file used:
> `TITLE = "post_ignition"`

The variables in the file, i.e. column names. These are abridged here with an ellipsis (`...`) for clarity.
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

# Ignition summary file