an example configuration file will look like this:

```xml
<ProfilerConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <SerializeWrapTicks>20</SerializeWrapTicks>
  <SerializeWrapTime>0.5</SerializeWrapTime>
  <SerializeWrapPerPlayer>false</SerializeWrapPerPlayer>
  <SerializeWrapPlayerOverrides>
    <Player>
      <Name>SirHamsterAlot</Name>
      <PersonalMaxMs>10</PersonalMaxMs>
      <OverrideEnabled>true</OverrideEnabled>
    </Player>
    <Player>
      <Name>Hamster</Name>
      <PersonalMaxMs>10</PersonalMaxMs>
      <OverrideEnabled>false</OverrideEnabled>
    </Player>
    <Player>
      <Name>dasd</Name>
      <PersonalMaxMs>0</PersonalMaxMs>
      <OverrideEnabled>false</OverrideEnabled>
    </Player>
  </SerializeWrapPlayerOverrides>
</ProfilerConfig>
```

SerializeWrapTicks: the amount of ticks the PB will wait before profiling. this is to prevent the jitter from killing the PB due to it taking a while to complete.

SerializeWrapTime: the maximum average runtime in Milliseconds a programmable block may take, any pbs going over this value will be damaged due to "overheating".

SerializeWrapPlayerOverrides: a list of overrides;
    Name: the playername.
    PersonalMaxMs: max MS override for that playername.
    OverrideEnabled: if the override is enabled for that player.