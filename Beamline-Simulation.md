# Under Construction

## Develop and Test the Simulation

On your local computer, follow the instructions on the [G4beamline website](https://www.muonsinc.com/Website1/G4beamline) to download and install G4beamline on your computer. On macOS Sonoma, the 3.08 build works.

Clone the beamline repository:
```
git clone https://github.com/ArCS-FNAL/beamline.git
```

Open G4beamline and select the input file to be `beamline/Simulation/inputs/arcs_beamline_config08.in`. Click "Run".



## Run the Simulation

- `kinit USERNAME@FNAL.GOV`, then use your Kerberos password
- Log in to the lariat machines: `ssh USERNAME@lariatgpvm01.fnal.gov` (or 02, oe 03)
- You will land in your home area. Don't use this area to run code or store data files
- Go to the `app` area. This is the area where you keep your code and run software.
```
cd /exp/lariat/app/users/$USER/
```

- Start the SL7 container:
```
sh /exp/lariat/data/users/wforeman/SL7/start_SL7dev_jsl.sh
```

- Clone the beamline repository:
```
git clone https://github.com/ArCS-FNAL/beamline.git
```

- Go to the `Simulation` folder and set up the G4Beamline software:
```
cd beamline/Simulation
source setup.sh
```

### Submit jobs to the grid

To submit grid jobs, use the `Jobsubmit.sh` script. Make sure to update the username on line 1 and 2.
Submit only a couple of jobs with 100 events each to test that the jobs can finish properly, before submitting a full production. For a full production, we run 10000 jobs with 30000 events each. 

To check the status of your jobs, go to [https://fifemon.fnal.gov](https://fifemon.fnal.gov), then `User Batch Details`, then select your username from the top-left dropdown menu,


## How to Analyze the Simulation Output

Output files:
- 


