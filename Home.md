# `fit-fred` wiki

## Overview
`fit-fred` is the interface between the FEE and WinCC OA for the FIT detector (ALICE, CERN), meant as a replacement for the custom solution: [ControlServer](https://github.com/Nikitavoz/ControlServer) and [HistogramsReader](https://github.com/Nikitavoz/HistogramsReader), which is not supported by the central DCS. `fit-fred` uses the MAPI framework from DCS's [FRED](https://gitlab.cern.ch/alialfred/FREDServer) to implement all necessary functionalities as MAPI services.

The system is written to:
- provide an abstraction over the electronics (addresses and raw values) to WinCC
- be as generic as possible with respect to the FEE structure (parameters and their encoding)

The FEE register map (containing parameter names, addresses, bit positions, electronic-physical value equations, etc.) is stored in the FRED DB.

## Services
The general idea was to have separate MAPI topics for each functionality for each board. Some global services are implemented under the TCM - those are marked with an asterisk*. The general address for a service is:
```
FRED/TCM/TCM0/[SERVICE_NAME] # TCM and global services
FRED/PM/PMxx/[SERVICE_NAME]  # PM services
```
Currently implemented services:
- [`PARAMETERS`](https://github.com/frun36/fit-fred/wiki/PARAMETERS) - reading and writing each board's parameter values
- [`SET_PHASE_DELAY`](https://github.com/frun36/fit-fred/wiki/SET_PHASE_DELAY)* - similar to `PARAMETERS` but for the `DELAY_A` and `DELAY_C` parameters, since they require some extra logic
- [`STATUS`](https://github.com/frun36/fit-fred/wiki/BOARD_STATUS) - periodic (every second) readout and publishing of some required parameter values
- [`CONFIGURATIONS`](https://github.com/frun36/fit-fred/wiki/CONFIGURATIONS)* - fetching and applying configurations (saved sets of parameter values) 
- [`CONFIGURATION_DB_BROKER`](https://github.com/frun36/fit-fred/wiki/CONFIGURATION_DB_BROKER)* - interface between WinCC and the FRED DB for reading, saving and editing configurations
- [`COUNTER_RATES`](https://github.com/frun36/fit-fred/wiki/COUNTER_RATES) - periodic readout of counters, and publishing them along with the computed rates
- [`RESET_SYSTEM`](https://github.com/frun36/fit-fred/wiki/RESET_SYSTEM)* - reset of the whole FEE
- [`RESET_ERRORS`](https://github.com/frun36/fit-fred/wiki/RESET_ERRORS)* - clearing errors on the FEE
- [`RESET`](https://github.com/frun36/fit-fred/wiki/RESET) - some GBT-related reset commands
- [`HISTOGRAMS`](https://github.com/frun36/fit-fred/wiki/HISTOGRAMS) - readout and configuration of board histograms