Information about how to access DAQ servers can be found in [ArCS Online Computing](https://github.com/ArCS-FNAL/larasic/wiki/Online-Computing)

# DAQ Documentations from LArIAT
Some good presentations on the DAQ and rack layout:
- [LArIAT DocDB 1280](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=1280)
- [LArIAT DocDB 1155](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=1155)

The documentation on the LArIAT DAQ is on the [LArIAT Wiki](https://cdcvs.fnal.gov/redmine/projects/lariat-online/wiki).

Notes on recent (November-December 2025) DAQ tests are here: [LArIAT DAQ Notes](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=5659). 

# DAQ Test
**Current Status:** As of 2026/02/10, ArCS is doing the DAQ test:
- Software: SPACK with AL9 machine.
- Hardware: server + A3818 card + transceiver + VME Crate + CAEN V1740 board. 

# ArtDAQ setup with SPACK
**Link:** 
- ArtDAQ [Github](https://github.com/art-daq) repo. 
- ArtDAQ-CAEN [Github](https://github.com/art-daq/artdaq-caen) repo. 

## Procedure: 
- Currently, the DAQ environment is set up in `/data`. Please do **not** touch this area if you try to follow the instructions.
- To set up the **initial** DAQ environment with SPACK: one should run the [setup script](https://github.com/art-daq/artdaq-demo/blob/develop/tools/quick-spack-start.sh) which should call `quick-spack-start_v0.28.sh`. The most relevant lines for the setup script should be [these lines](https://github.com/art-daq/artdaq-demo/blob/a4af9428de48310c0d52349b49478417e87a1576/tools/quick-spack-start_v0.28.sh#L281-L289). 

- Once the initial env is setup, The build is in its last stages. If one wants, one should be able to remove the `artdaq` packages and add `artdaq-caen` by:
```
cd /data/artdaq-demo-spack
source setupARTDAQDEMO
cd srcs
git clone https://github.com/art-daq/artdaq-caen.git # Read-only, but you don't have to have a public key setup
rm -rf artdaq artdaq-core artdaq-demo artdaq-core-demo artdaq-database artdaq-mfextensions artdaq-utilities artdaq-daqinterface artdaq-epics-plugin trace
cd ..
spack env deactivate
spack mpd list # list the projects
spack mpd select <artdaq-develop> # confirm if artdaq-develop is the one you want to use. 
spack mpd refresh --force # It should ask about installing caen libraries
# Wait a while for build to complete...
spack env activate artdaq-develop
which artdaqDriver # Should now be coming from a Spack install directory
```

- Whenever you modify any code in the `srcs` folder, you only need to do `spack mpd refresh --force` or `space mod build`, both command are similar to UPS, which only build new additions. 

# CAEN Library Installation on a New Server. 
**Note:** This is still on-going test, which means not determined yet. Please do **not** exercise on these instructions now. 

![alt](url)


