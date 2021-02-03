# User-Defined
## Gas and Solid phases
### Constant temperature profile
`type = 'constant_T'`

`T = 1000.0`

### Linear temperature profile
`type = 'linear_T'`

If `conjugate`, then a no-flow steady-state profile will be applied to both solid and gas phases between the gas-phase inlet temperature and the exterior wall temperature, taking into account the varying thermal properties between the phases.

## Spray phase
`Z_l = 0.01`

`m_d = 3.7e-10`

`T_d = 400.0`

# Restart from File
`restart = /path/to/file.dat`