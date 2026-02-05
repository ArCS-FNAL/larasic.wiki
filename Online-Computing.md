# Overview of System


## Electronics

The LArIAT electronics is well described on [docdb 1953](https://lartpc-docdb.fnal.gov/cgi-bin/sso/RetrieveFile?docid=1953&filename=LArIAT-FE-documentation-v1-figs.pdf&version=1).

Additional information is also available on the [LArIAT Detector Paper](https://arxiv.org/pdf/1911.10379).

Some changes to the LArIAT electronics are needed to feed the cold cables through the new cryostat. The final (still work-in-progress) electronics for ArCS is being collected on [docdb 5390](https://lartpc-docdb.fnal.gov/cgi-bin/sso/ShowDocument?docid=5390).


## Power Supplies

- `Cathode HV`: Glassman LX125N16, location: control room, nominal: 23.5 kV
- `Wire bias`: to be identified, location: control room, nominal: shield = -298 V, induction = 18.5 V, collection = 338 V 
- `WRD` crate: 5V linear power supply from D0, location: rack in the enclosure, close to cryostat
- `D2S` crate: 5V linear power supply from D0, location: rack in the enclosure

## Servers

<img width="735" height="428" alt="image" src="https://github.com/user-attachments/assets/f9837f5f-7714-45e2-bcd0-2d253a718d23" />
Gateways:
- ftbf-mc7-gw01
- ftbf-mc7-gw02

To be verified...
```
lariat-gateway01 is up
lariat-gateway02 is down

lariat-daq01 - up
lariat-daq02 - not in system
lariat-daq03 - not in system
lariat-daq04 - down
```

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

