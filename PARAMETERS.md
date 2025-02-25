# `PARAMETERS`
## Overview
The `PARAMETERS` service is responsible for reading and writing parameter values.

## Request format
The request format follows the specification outlined on the [WinCC message](https://github.com/frun36/fit-fred/wiki/ReadWriteWinCC) page - the parameter address and electronic value don't need to be specified in the request, only its name and physical value, since FRED has access to the register map stored in the DB. 

> [!NOTE]
> In order to enable easier optimisation of resulting SWT sequences (merging operations on parameters in a single register into one operation), `READ` and `WRITE` (or `WRITE_ELECTRONIC`) operations **cannot** be mixed in requests.

An example read request looks like this:
```
PARAM_1,READ\n
PARAM_2,READ\n
...
```

and a write request like this:
```
PARAM_1,WRITE,17.2\n
PARAM_2,WRITE,-0.9\n
...
```

## Response format
Due to the read-after-write approach, the response to both read and write requests is identical, and looks like:
```
PARAM_1,17.2\n
PARAM_2,-0.9\n
...
```

## `DELAY_A` and `DELAY_C`
Since these two parameters require special handling (clearing of readiness changed bits after the delay change is completed), a special service *([`SET_PHASE_DELAY`](https://github.com/frun36/fit-fred/wiki/SET_PHASE_DELAY)) has been created. It is not recommended to change these parameters from within the `PARAMETERS` service. 