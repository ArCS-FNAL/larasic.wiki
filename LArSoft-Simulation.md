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

## Magnetic Field

To add a magnetic field in a certain volume, you need to use a geant4 fcl file that includes the field. modify the geant4 fcl file.
Fcl files are here: https://github.com/ArCS-FNAL/lariatsoft/tree/develop/JobConfigurations/standard.

For example, running
```bash
lar -c g4_mag0.7_lariat.fcl -s single_gen.root
```
will use a 0.7T magnetic field.


## ArCS Detector Geometry

Description needed.

## Cosmogenic Simulation

Description needed.
