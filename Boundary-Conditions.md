# `[BCs]`

## `[BCs.Inlet]`

### `[BCs.Inlet.Gas]`
`T = DOUBLE`: [K] gas-phase inlet temperature
`X = STRING`: gas-phase inlet composition, specified as `"SPECIES1:MOLEFRAC1,SPECIES2:MOLEFRAC2"`
        u = 0.1

        [BCs.Inlet.Spray]
         Z_l = 0.07
         D_d = 100.0e-6
         T_d = 400.0

    [BCs.Wall_Interior]

        [BCs.Wall_Interior.Gas]
        match_T = true

        [BCs.Wall_Interior.Spray]
        filming = false

        [BCs.Wall_Interior.Solid]
        match_q = true

    [BCs.Wall_Exterior]
    T = 1200.0