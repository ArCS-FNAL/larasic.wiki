This page documents the current steps to test the LArIAT electronics at the Edwards Warm lab.

## Overview
The LArIAT electronics is well described on [docdb 1953](https://lartpc-docdb.fnal.gov/cgi-bin/sso/RetrieveFile?docid=1953&filename=LArIAT-FE-documentation-v1-figs.pdf&version=1). 

There are three types of boards that need to be tested:
- Cold MotherBoard (**CMB**): reads signals from the wire planes. Each board can read 48 wires. This board contains 3 ASICs (16 channels each) to amplify the signals. This is the only board immersed in LAr.
- Warm Receiver and Driver (**WRD**): receives the signals from the CMB, and converts them to differential signals. 
- Differential To Single-ended (**D2S**): receives the differential signals from the WRD and converts them to single-ended.

The output signals of the D2S would go into the digitizer, but in our case, they go to a small oscilloscope connected to the computer. The oscilloscope being used is an [Analog Discovery Pro 3450](https://digilent.com/reference/test-and-measurement/analog-discovery-pro-3x50/start).

There are two +-5V power supplies, one for the crate that hosts the WRDs, and one for the crate that hosts the D2Ss.

Additionally, there is a [Teensy 2.0 Microcontroller](https://www.pjrc.com/teensy/) inside a small metal box, which is connected to the computer via a USB cable, and to the WRD crate (and eventually each WRD card) via a DB-25 cable.

## Testing
For testing the electronics, since we cannot read out the wire signals, we inject pulses into the ASICs. The WRD card also allows for the generation and injection of such pulses into the ASICs in the CMB.

To inject such pulses, two things are needed:
- The ASICs must be set to `test mode`. 
- A square signal must be injected into the WRD which activates the generation of the test pulses which are then sent to the CMB.
Both these items are taken care of by the Python script (see more info below).

The current board configuration, for testing, is as follows:
- One CMB (the one to be tested), is inside a Faraday Box.
- One WRD card is in the WRD crate.
- All of the D2S cards are in the D2S crate.

First, we want to keep a WRD and a D2S fixed, and test all the CMBs.
Then, we want to keep a CMB and a D2S fixed, and test all the WRDs.
Then, we want to keep a CMB and a WRD fixed, and test all the D2Ss.

The cables coming out of the D2S usually go in the CAEN digitizer. In this case, they go into a test board, which simply re-proposes the signal to male pins, which are more easily accessible.

### Python Script
- Log in to the computer using account `ArCS`.
- Open a terminal and go to `/home/arcs/larasic/`.
- Run Python script `test_asics.py`:
```
python test_asics.py -c 0 -p True
```
`-c` specifies which channel is being tested (only one channel at a time can be tested), and `-p` starts the generation of the square signal.

The current firmware in the Teensy has been modified to test one CMB at a time. This means that the argument of `-c` should be between 0 and 47, which allows testing all 48 channels of a single CMB.

Note that the scripts times out after 4 minutes. 

### Looking at the Signals

- Turn on the two power supplies.
- Turn on the oscilloscope.
- Start the `test_asics.py` script as indicated above.
- On the computer, open the `WaveForms` software. Documentation of this software is available [here](https://digilent.com/reference/software/waveforms/waveforms-3/start).
- If a `Device Manager` window appears, select the `ADP3450` connected to the computer. Click `Select`.
- On the left-hand menu, select `Scope`.
- On the right-hand side, only select the channel connected to the oscilloscope.
- Adjust the range (we expect signals of about 250 mV).
- On the top bar, select the Trigger Source to be the channel connected to the oscilloscope.
- Click `Run` to start reading signals.

An example of signals is on [docdb 5364](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=5364).

**Once done, make sure to turn off the power supplies before leaving!**

### Save the Signals
Signals can be saved from the WaveForm software by going to `Export` on the top menu, making sure you are on the `Data` tab, and then clicking `Save`.

Right now, we are keeping the WRD 01 and D2S 01 boards fixed, and we are testing the CMB board. For this reason, we save files with name `cmbXX_chYY.csv` in `/home/arcs/Documents/electronics_test/wrd01_d2s01/`. Where `XX` is the CMB board number, and YY is the channel being tested.

### Plot the Saved Signals

Use a USB key to transfer the signals to your computer (or send yourself an email with the files attached, or upload them to Google Drive).
On your computer, you can then more easily open the files and plot their content.

A Jupyter notebook is available in this repository, in the [https://github.com/ArCS-FNAL/larasic/tree/main/Analysis](Analysis) folder.



