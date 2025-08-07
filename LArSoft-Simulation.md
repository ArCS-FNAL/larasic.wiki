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

## ArCS Detector Geometry

To be implemented

## Cosmogenic Simulation

To be implemented 