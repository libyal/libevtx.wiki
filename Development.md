# Python development

## Get version
```
import pyevtx

pyevtx.get_version()
```

## Open file
```
import pyevtx

evtx_file = pyevtx.file()

evtx_file.open("Application.Evtx")

evtx_file.close()
```

**Note that the explicit call to close is not required.**

## Open file using a file-like object
```
import pyevtx

file_object = open("Application.Evtx", "rb")

evtx_file = pyevtx.file()

evtx_file.open_file_object(file_object)

evtx_file.close()
```

**Note that the explicit call to close is not required.**

## Also see
```
import pyevtx

help(pyevtx)
help(pyevtx.file)
```

