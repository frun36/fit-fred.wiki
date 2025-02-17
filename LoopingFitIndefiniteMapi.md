# `LoopingFitIndefiniteMapi`
## Overview
`LoopingFitIndefiniteMapi` is a base class for creating `IndefiniteMapi` services meant to be executed periodically. It inherits `BasicFitIndefiniteMapi` to also provide the basic functionalities to child classes. Moreover, it provides the following functionalities:
- handling the sleep necessary for periodic execution
- parsing and handling requests from WinCC
- support for default requests - `START` and `STOP` for controlling the service execution

## Functionalities
### Sleep handling
Sleep handling is provided by the `handleSleepAndWake(useconds_t interval, bool& running)` method. It is responsible for performing a measurement of the elapsed time since its previous call, and then waiting for the remaining amount of time to achieve execution every `interval` microseconds. If the elapsed time is greater than the interval, it prints a warning informing of service overload. It also handles the `START` and `STOP` requests.

The measured elapsed time of the **previous call** of `processExecution` logic (not including the sleep time) can be accessed using the `getPrevElapsed` method.

### Request handling
Requests are of the form:
```
[PREFIX][,COMMA,SEPARATED,ARGUMENTS]
```
They are handled either directly in `handleSleepAndWake` when the service is stopped, or in `executeQueuedRequests` (needs to be called by the child class in an appropriate time in the `processExecution` method). Supported requests are those, whose prefixes and handlers have been added by the `addOrReplaceHandler(const string& prefix, RequestHandler handler)` method, where `RequestHandler` is a function of signature `Result<string, string>(vector<string>)`. The request is matched based on the prefix, and the handler is called with the parsed comma separated arguments as the function argument. If the handler succeeds, the message returned in the `ok` variant is logged, and if it fails, the `error` variant gets printed and published.

The `executeQueuedRequests` method:
- executes all queued requests (merging identical consecutive requests), up until the first failed execution
- returns a `RequestExecutionResult`, containing information about the successfully executed requests, the skipped requests, and the error that caused the skip

The `RequestExecutionResult` can be directly converted to string, and is meant to be appended to the end of `LoopingFitIndefiniteMapi` service's main response.