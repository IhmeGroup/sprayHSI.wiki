# Hot surface ignition of a wall-impinging fuel spray from user-defined initial conditions
```
[Run_mode]
mode = "ignition"
ignition_condition = "T_max"
T_max = 1500.0

[IO]
verbose = false
output_interval = 1000
output_path = "./SOLUT/"
output_species = ["NC12H26","CO","OH"]

[Physics]

  p = 101325.0

  [Physics.Gas]
  mech_file = "/global/homes/d/danmohad/toMyScratch/HotWall_Ignition/1D/chemistry/red33OH.xml"
  phase_name = "RED33"
  qss = true
  reacting = true
  fuel = "NC12H26:1.0"
  oxidizer = "O2:1.0,N2:3.76"

  [Physics.Spray]
  spray = true
  species = "NC12H26:1.0"
  spray_gas_slip = false
  properties = "fit"

  [Physics.Solid]
  conjugate = true
  thermal_conductivity = 15.0
  density = 8.0e3
  heat_capacity = 500.0

[Numerics]
openMP_threads = 16
time_scheme = "CVODE"
cvode_abstol = 1.0e-5
cvode_reltol = 1.0e-5
cvode_maxsteps = 1000
av_Zl = 1.0e-6
av_md = 1.0e-6
av_Td = 1.0e-6

[Mesh]
   
    [Mesh.Time]
    time_max = 3.0
    iteration_max = 1000000000
    dt = 1.0e-5

    [Mesh.Space]
    
      [Mesh.Space.Fluid]
      N = 70
      L = 0.02
      spacing = "geometric"
      wall_spacing = 0.00003
    
      [Mesh.Space.Solid]
      N = 19
      L = 3.175e-3
      spacing = "geometric"
      wall_spacing = 0.00001

[BCs]

    [BCs.Inlet]
        
        [BCs.Inlet.Gas]
        T = 400.0
        X = "O2:1.0,N2:3.76"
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

[ICs]

  type = "linear_T"

  [ICs.Gas]
  X = "O2:1.0,N2:3.76"

  [ICs.Spray]
  Z_l = 0.0
  m_d = 1.0e-300
  T_d = 400.0
```

# Simulation of a wall-impinging fuel spray restarting from file
```
[Run_mode]
mode = "standard"

[IO]
verbose = false
output_interval = 100
output_path = "./SOLUT/"
output_species = ["NC12H26","CO","OH"]

[Physics]

  p = 101325.0

  [Physics.Gas]
  mech_file = "/home/ihme/danmohad/HotSurfaceIgn/CHEMISTRY/red33OH.xml"
  phase_name = "RED33"
  qss = true
  reacting = true
  fuel = "NC12H26:1.0"
  oxidizer = "O2:1.0,N2:3.76"

  [Physics.Spray]
  spray = true
  species = "NC12H26:1.0"
  spray_gas_slip = false
  properties = "fit"

  [Physics.Solid]
  conjugate = true
  thermal_conductivity = 15.0
  density = 8.0e3
  heat_capacity = 500.0

[Numerics]
openMP_threads = 16
time_scheme = "CVODE"
cvode_abstol = 1.0e-5
cvode_reltol = 1.0e-5
cvode_maxsteps = 1000
av_Zl = 1.0e-6
av_md = 1.0e-6
av_Td = 1.0e-6

[Mesh]
   
    [Mesh.Time]
    time_max = 3.0
    iteration_max = 1000000000
    dt = 1.0e-5

    [Mesh.Space]
    
      [Mesh.Space.Fluid]
      N = 110
      L = 0.02
      spacing = "constant"
      #spacing = "geometric"
      #wall_spacing = 0.00015
    
      [Mesh.Space.Solid]
      N = 19
      L = 3.175e-3
      spacing = "geometric"
      wall_spacing = 0.00001

[BCs]

    [BCs.Inlet]
        
        [BCs.Inlet.Gas]
        T = 400.0
        X = "O2:1.0,N2:3.76"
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

[ICs]

restart = "./SOLUT/post_ignition_iter_49600.dat"
```