We are using the LArIAT simulation: https://github.com/ArCS-FNAL/lariatsoft.

Instructions are on the repo's README file.
Make sure to checkout the `arcs` branch for ArCS development.

## Single Particle Production

FHiCL files are in https://github.com/ArCS-FNAL/lariatsoft/tree/arcs/JobConfigurations/prodsingle/arcs.

`mc_gen_prodsingle_200to1000MeV_eMinus.fcl`: Produces single electrons with energy between 200 and 1000 MeV, starting at 5 cm from the start of TPC. 

Run with 
```bash
lar -c mc_gen_prodsingle_200to1000MeV_eMinus.fcl -n 10
```
This will produce an output file called `single_gen.root`. Now you can run Geant4 on this file:
```bash
lar -c standard_g4_lariat.fcl -s single_gen.root
```
And finally, detector simulation:
```bash
lar -c standard_detsim_lariat.fcl -s single_gen_xxxxxxxxxx_g4.root
```

## Visualizing Events

### LArSoft Event Display
```
lar -c evd_lariat_5mm.fcl -s single_gen_xxxxxxxxxx_g4_xxxxxxxxxx_detsim.root
```

## ArCS Detector Geometry

To be implemented

## Magnetic Field

[To be tested]. To add a magnetic field in a certain volume, need to modify the geant4 fcl file.
Create a new fcl called `g4_mag0.7_lariat.fcl`:
```python
#include "standard_g4_lariat.fcl"

services.MagneticField: {
    FieldDescriptions: [
         {
            ConstantField: [
               0, # T
               0.7,
               0
            ]
            MagnetizedVolume: "volDetEnclosure"
            UseField: 1
         }
    ]
    service_type: "MagneticField"
}
```
The above adds a constant 0.7 T field in the Y (vertical) direction in the `volDetEnclosure` volume.

## Cosmogenic Simulation

To be implemented 