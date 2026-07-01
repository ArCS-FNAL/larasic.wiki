We are using the LArIAT simulation: https://github.com/ArCS-FNAL/lariatsoft.

## Kerberos and SSH

In order to run this simulation, you need to log in to the lariat gpvm machines. To do this, you need a valid Kerberos authentication. Instructions to "kerberize" you Mac are [here](https://fermi.servicenowservices.com/kb_view.do?sysparm_article=KB0011294). You need to follow the "Client Configuration", "Authenticate to Kerberos", and "SSH Client Configuration". You only need to follow these instructions once, or every time you update your Mac OS.

Authentication lasts for about 24h, every day you will need to run the `kinit` command (or via Mac's Keychain Access GUI) to renew your authentication.

One you are authenticated, you can log in via
```bash
ssh $USER@lariatgpvm01.fnal.gov
```
where `$USER` is your Fermilab username.

## GPVM Machines

When you log in, you will land in an area called `nashome`, from there you have two main other areas available:

* `/exp/lariat/app/users/$USER/`: Here you should store your software (if this directory doesn’t exist, you can create it with `mkdir /exp/lariat/app/users/$USER`).
* `/exp/lariat/data/users/$USER/`: Here you should store your files (if this directory doesn’t exist, you can create it with `mkdir /exp/lariat/data/users/$USER`). Remember that the `app` area has limited disk space, so please do not store any data file there, but only the code you need.


## Installing LArSoft

Instructions are on the [repo's README file](https://github.com/ArCS-FNAL/lariatsoft).


## Single Particle Production

FHiCL files are in https://github.com/ArCS-FNAL/lariatsoft/tree/develop/ArCS/JobConfigurations/standard.

`prodsingle_100MeV_electrons_arcs.fcl`: Produces single electrons with 100 MeV momentum, starting at 5 cm from the start of TPC. 

Run with 
```bash
lar -c prodsingle_100MeV_electrons_arcs.fcl -n 10 -o single_electrons_100MeV.root
```
This will produce an output file called `single_electrons_100MeV.root`. Now you can run Geant4 (without Magnetic Field) on this file:
```bash
lar -c standard_g4_arcs.fcl -s single_electrons_100MeV.root -n -1
```
Detector simulation:
```bash
lar -c standard_detsim_arcs.fcl -s single_electrons_100MeV_*_g4.root -n -1
```
And finally, running the analyser module to grab human-readable information: 
```bash
lar -c run_analyzer_arcs.fcl -s single_electrons_100MeV_*_g4_*_detsim.root -n -1
```

## Visualizing Events

### LArSoft Event Display
```
lar -c evd_lariat_5mm.fcl -s single_gen_xxxxxxxxxx_g4_xxxxxxxxxx_detsim.root
```

### Python-based Event Display
Install the [repository](https://github.com/ArCS-FNAL/event-display) and follow instructions. 

## Magnetic Field

To add a magnetic field in a certain volume, you need to use a geant4 fcl file that includes the field. modify the geant4 fcl file.
Fcl files are here: https://github.com/ArCS-FNAL/lariatsoft/tree/develop/ArCS/JobConfigurations/standard

For example, running
```bash
lar -c standard_g4_mag0.7T_arcs.fcl -s single_gen.root
```
will use a 0.7T magnetic field.


## ArCS Detector Geometry

Description needed.

## Cosmogenic Simulation

Description needed.
