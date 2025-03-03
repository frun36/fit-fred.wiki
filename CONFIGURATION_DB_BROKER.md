## Overview
`CONFIGURATION_DB_BROKER` provides interface to configuration database through SQL-like commands. 

## Command format
All commands follow general format:
```
[COMMAND],[ARG 1], [ARG 2],...
```

## Commands list
----
### Fetching data

#### SELECT CONFIGURATION_PARAMETERS
Fetch configuration parameters:
 - request: SELECT CONFIGURATION_PARAMETERS,[CONFIGURATION NAME / *],[BOARD NAME / *],[PARAMETER NAME / *]
 - response: [CONFIGURATION NAME],[BOARD NAME],[PARAMETER NAME],[PHYSICAL VALUE]

#### SELECT CONFIGURATIONS
Fetch all configurations:
  - request: SELECT CONFIGURATIONS,[CONFIGURATION NAME / *],[AUTHOR / *]
  - response: [CONFIGURATION NAME],[AUTHOR],[DATE],[COMMENT]

----
### Data update
#### INSERT CONFIGURATIONS
Create new configuration:
 - request: INSERT CONFIGURATIONS,[CONFIGURATION NAME],[AUTHOR],[COMMENT]
 - response: -

#### INSERT CONFIGURATION_PARAMETERS
`INSERT` adds parameter to configuration:
 - request: INSERT CONFIGURATION_PARAMETERS,[CONFIGURATION NAME],[BOARD NAME],[PARAMETER NAME],[PHYSICAL VALUE]
 - response: -

#### UPDATE CONFIGURATION_PARAMETERS
Updates parameter value:
 - request: UPDATE CONFIGURATION_PARAMETERS,[CONFIGURATION NAME],[BOARD NAME],[PARAMETER NAME],[PHYSICAL VALUE]
 - response: -

#### DELETE CONFIGURATION_PARAMETERS
Deletes parameter value from configuration
 - request DELETE CONFIGURATION_PARAMETERS,[CONFIGURATION NAME],[BOARD NAME],[PARAMETER NAME]
 - response

