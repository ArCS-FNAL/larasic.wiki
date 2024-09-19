The beamline simulation uses G4Beamline [G4beamline website](https://www.muonsinc.com/Website1/G4beamline) and is based on the [LArIAT beamline](https://cdcvs.fnal.gov/redmine/projects/lardbt/repository/revisions/master/show/BeamlineSim/jobdir_SurveyedGeom) implementation. 

# Develop and Test the Simulation

On your local computer, follow the instructions on the [G4beamline website](https://www.muonsinc.com/Website1/G4beamline) to download and install G4beamline on your computer. On macOS Sonoma, the 3.08 build works.

Clone the beamline repository:
```
git clone https://github.com/ArCS-FNAL/beamline.git
```

Open G4beamline and select the input file to be `beamline/Simulation/inputs/arcs_beamline_config08.in`. Click "Run".

You should be able to see a visualization of the beamline.

![image](https://github.com/user-attachments/assets/62d4623d-cf00-40c2-b0c7-44fbe8b1e92e)




# Run the Simulation

- `kinit USERNAME@FNAL.GOV`, then use your Kerberos password
- Log in to the lariat machines: `ssh USERNAME@lariatgpvm01.fnal.gov` (or 02, or 03)
- You will land in an area called `nashome`, from there you have four main other areas available (if these directories don’t exist, you can create them):
    - `/exp/lariat/app/users/$USER/`: Here you should store your software
    - `/exp/lariat/data/users/$USER/`: Here you should store your files (but space is also limited)
    - `/pnfs/lariat/persistent/users/$USER/`: Here you should store your files (we use this area to store files).
    - `/pnfs/lariat/scratch/users/$USER/`: To store temporary output files. Files are automatically deleted after some days.
    - `/pnfs/lariat/resilient/users/$USER/`: For grid submissions only.
- Go to the `app` area. This is the area where you keep your code and run software. Remember that the `app` area has limited disk space, so please do not store any data files there, but only the code you need.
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

## Submit jobs to the grid

To submit grid jobs, use the `Jobsubmit.sh` script. **Make sure to update the username on the path in lines 1 and 2**. The file should be located in `l/$USER/beamline/Simulation/`.
Submit only a couple of jobs with 100 events each to test that the jobs can finish properly, before submitting a full production. For a full production, we run 10000 jobs with 30000 events each. 

To check the status of your jobs, go to [https://fifemon.fnal.gov](https://fifemon.fnal.gov), then `User Batch Details`, then select your username from the top-left dropdown menu.

## Simulation Output

The simulation produces the following output files (one per job submitted to the grid):
- `sim_arcs_beamline_*.root`: Output of G4Beamline
- `sim_arcs_beamline_simple_*.root`: Output of G4Beamline containing only some of the detectors to reduce file size. See [`make_g4bl_simple_trees.py`](https://github.com/ArCS-FNAL/beamline/blob/main/Simulation/make_g4bl_simple_trees.py#L23)
- `MergedAtStartLinesim_arcs_beamline_*.root`: The main G4Beamline output is run through the [MergeTrees.py](https://github.com/ArCS-FNAL/beamline/blob/main/Simulation/MergeTrees.py) script which only keeps particles that cross the StartLine detector, and merges all detectors in a single TTree. This is what LArIAT used.
- `MergedAtStartLinesim_arcs_beamline_skimmed_*.root`: Since the previous file is incredibly large, script [make_skimmed_trees.py](https://github.com/ArCS-FNAL/beamline/blob/main/Simulation/make_skimmed_trees.py) it's run over it to split it again in different TTrees based on the detector name. The result is a file with one TTree per detector, each TTree only contains particles that also cross StartLine.

Currently, we are using the `simple` files to look at all particles that arrive at the JGG, and the `skimmed` files to look at the distributions at LArIAT.

Merge all the `simple` files using `hadd` (needs a more recent version of ROOT). For example, from a fresh terminal session:

```
# Always start the SL7 container
sh /exp/lariat/data/users/wforeman/SL7/start_SL7dev_jsl.sh

# Set up larsoft products
source /cvmfs/larsoft.opensciencegrid.org/setup_larsoft.sh

# Setup a newer version of ROOT
setup root v6_28_12 -q e20:p3915:prof

# Merge the files
cd /pnfs/lariat/persistent/users/$USER/simulation_output.../
hadd merged_sim_arcs_beamline_simple_????of30k_config????.root files/sim_arcs_beamline_simple*.root
```


# How to Analyze the Simulation Output

Analysis notebooks are in the `Analysis/` directory of this repo. There are two ways to run them:
1. If looking at `simple` files, they are small enough to be copied to your local machine, and you can then run the notebook from there in the way you prefer (jupyter-lab, VSCode, ...).
2. If looking at `skimmed` files, they are usually too large to be copied. You can run the notebook on the lariat machine and then SSH-tunnel it to your machine (see instructions below).

* To analyze `simple` files, use `BeamlineAna-G4BLSimple.ipynb`.
* To analyze `skimmed` files, use `BeamlineAna.ipynb`.


## How to run Jupyter-lab via SSH

On your machine: 
```
# ssh to lariat machine forwarding port 8080, from **your computer's terminal**, run
ssh -L 8080:localhost:8080 USER@lariatgpvm01.fnal.gov

# start the container
sh /exp/lariat/data/users/wforeman/SL7/start_SL7dev_jsl.sh

# go to the Analysis folder
cd /exp/lariat/app/.../Analysis/

# set up a new python virtual environment
# -> do this the first-time only <-
source create_environment.py

# start the environment
source setup_ana.sh

# Run jupyter without browser
jupyter-lab --no-browser --port=8080
```

This will print a link on the terminal (something like http://localhost:8080/?token=8d186032bbbe095b294789e863b065a546fcc15b68683c99). The correct address is suggested by the terminal anyway.

You can go to this link on your web browser.

### Common problems:
1. Be careful that the port you use in the last step is the same one of the first.
2. Sometimes, maybe because somebody is using your same port or because your last connection was not properly closed, the port results in being busy. The software, in this case **automatically switches to another port**, during the last step. In this case is suggested to type the exit command, until you get back to your computer's terminal, change the port there to the one that was switched to automatically, and hence, in the last step, put the new port. 



