an example configuration file will look like this:

```xml
 <?xml version="1.0" encoding="utf-8"?>
 <ProfilerConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <SerializeWrapTicks>25</SerializeWrapTicks>
   <SerializeWrapTime>0.5</SerializeWrapTime>
 </ProfilerConfig>
```

SerializeWrapTicks: the amount of ticks the PB will wait before profiling. this is to prevent the jitter from killing the PB due to it taking a while to complete.

SerializeWrapTime: the maximum average runtime in Milliseconds a programmable block may take, any pbs going over this value will be damaged due to "overheating".