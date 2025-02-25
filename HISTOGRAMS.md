# `HISTOGRAMS`
## Overview
The `HISTOGRAMS` services are responsible for the configuration and readout of board histograms (as in [HistogramsReader](https://github.com/Nikitavoz/HistogramsReader)). The service logic and communication interface is slightly different for PM and TCM boards.

## PM
The PM histograms service inherits `LoopingFitIndefiniteMapi`, so it loops every second and handles commands. It is stopped by default.

### Supported commands
- `START`/`STOP` - starts/stops the service (the **readout** of values)
- `READ` - perform a single read when the service is stopped
- `RESET` - zeros out histograms
- `SELECT,[LIST,OF,HISTOGRAMS]` - selects which histograms are to be read out
    - Arguments: comma separated list of histogram names to be read out
    - The histogram names are: ADC0, ADC1, TIME
    - Invalid names get ignored
    - If a histogram name is not present on the argument list, its readout gets disabled
- `HISTOGRAMMING,[0|1]` - controls the histogramming process on the PM
    - Arguments: 0 - disable, 1 - enable
    - PM histogramming is a process controlled by the electronics - starting or stopping the service only controls the readout
    - This command instructs the electronics to perform the histogramming process, so that the readout data gets updated
- `BCID_FILTER,[OFF|0|1|...|3563]` - controls the BCID filter
    - Arguments: OFF - disable, 0-3563 - BCID to filter

### Response format
```
[READOUT_ID]
CH01ADC0[,DATA]
CH01ADC1[,DATA]
CH01TIME[,DATA]
CH02ADC0[,DATA]
...
CH12TIME[,DATA]
READ_ELAPSED,[MS]ms
PREV_ELAPSED,[MS]ms
[Info about executed/failed requests]
```
Where:
- `READOUT_ID` - ordinal number of the readout, to allow for missing packet detection
- `DATA` - comma separated list of values from consecutive bins (ordered by bin number), present in a specific line only if readout of a histogram is enabled. The histogram name is always present in a line, even if no data is published.
- The same format of data is repeated for all 12 channels
- `READ_ELAPSED` - time the histogram readout itself took (in the current repeat, without the parsing)

## TCM
The TCM service is very similar to the PM service but it is slightly simpler, since the TCM collects the histogram data at all times. The service is stopped by default.

### Supported commands
- `START`/`STOP` - starts/stops the service (the **readout** of values)
- `READ` - perform a single read when the service is stopped
- `RESET` - zeros out histograms
- `COUNTER,[0|1|...|15]` - allows to select which counter should be used for generation of the first histogram
    - Arguments: 0 - disabled, 1-15 - ID of the selected counter

### Response format
```
[READOUT_ID]
[SELECTED_COUNTER][,DATA]
OR_A[,DATA]
OR_C[,DATA]
PREV_ELAPSED,[MS]ms
READ_ELAPSED,[MS]ms
[Info about executed/failed requests]
```
Where:
- `READOUT_ID` - ordinal number of the readout, to allow for missing packet detection
- `SELECTED_COUNTER` - ID of the selected counter, 0 if disabled
- `DATA` - comma separated list of values from consecutive bins (ordered by bin number). No data is read out and published for the selectable counter if it is set to 0 (disabled), but the counter id always remains present in the line.
- `READ_ELAPSED` - time the histogram readout itself took (in the current repeat, without the parsing)