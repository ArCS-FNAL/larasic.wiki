# Under Construction

## Develop the Beamline and Test the Simulation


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

To check the status of your jobs, go to [https://fifemon.fnal.gov](https://fifemon.fnal.gov), then `User Batch Details`, then select your username from the top-left dropdown menu,





