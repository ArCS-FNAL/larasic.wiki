
Access to DAQ Servers

<img width="735" height="428" alt="image" src="https://github.com/user-attachments/assets/f9837f5f-7714-45e2-bcd0-2d253a718d23" />

ArCS DAQ Servers

<img width="798" height="451" alt="image" src="https://github.com/user-attachments/assets/ad655959-2fc0-4e03-ade7-41e93ffc35bc" />

a3818 card

[lariat@lariat-daq01 ~]$ lspci | grep 1015
02:00.0 Memory controller: Xilinx Corporation Device 1015



## Beamline Instrumentation

Information here are taken from lariat [docdb 1155 ](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=1155).

| Detector | Channels | Readout |
| -------------------|---------|----------|
| Time of Flight (TOF) | 4 PMTs | CAEN V1751 |
| Wire Chambers (WC) | 4x128 | Network Readout (and V1740?) |

## Trigger

Triggering is done with CAEN V1495. Takes signal from beam instrumentation

## DAQ

Some good presentations on the DAQ and rack layout:
- [LArIAT DocDB 1280](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=1280)
- [LArIAT DocDB 1155](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=1155)

The documentation on the LArIAT DAQ is on the [LArIAT Wiki](https://cdcvs.fnal.gov/redmine/projects/lariat-online/wiki).

Notes on recent (November-December 2025) DAQ tests are here: [LArIAT DAQ Notes](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=5659). 
