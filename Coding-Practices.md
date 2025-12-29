## Wrtting an issue

Hello,
I would suggest that we use the same philosophy of xarray contributors when having a question where describing it using natural language is more difficult that giving a code example
Example :  https://github.com/pydata/xarray/issues/8583
They use the Minimal Complete Verifiable Example "philosophy":
* Minimal example — the example is as focused as reasonably possible to demonstrate the underlying issue in xarray.
* Complete example — the example is self-contained, including all data and the text of any traceback.
* Verifiable example — the example copy & pastes into an IPython prompt returning the result

In this case you can try to create a minimal code sample easily copy pastable and producing your issue. Maybe even create an issue on sentinelutils for instance so we can discuss it, because surely your issue will be encountered by others too!

_Message from Etienne Schalk, Xarray contributor and coworker_

## installing packages in subgroups with python

Hi,
A quick note: if you're adding dependencies that are only used for notebooks or documentation, please remember to put these dependencies in subgroups in the pyproject file, like this:

`notebook = ["eopf[notebook] >= xxx", "dep1", "dep2", ...]`

`doc = ["eopf[doc] >= 1.0.1"]`

Instead of including them in the main dependencies of the processor.

Those who will deploy the processors on computing clusters thank you in advance.

Cheers
_Message from Guillaume Baty (translated from french), coworker_