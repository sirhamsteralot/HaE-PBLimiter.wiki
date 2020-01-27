an example configuration file will look like this:

```xml
<?xml version="1.0" encoding="utf-8"?>
<ProfilerConfig xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<!-- Number of ticks the limiter runs default 20 ticks -->
  <SerializeWrapTicks>20</SerializeWrapTicks>
<!-- Amount the damage gets multiplied by when multiple violations occur within a server restart -->
  <SerializeWrapViolationsMult>0</SerializeWrapViolationsMult>
<!-- maximum performance usage of pb allowed default .5ms (500us) -->
  <SerializeWrapTime>0.5</SerializeWrapTime>
<!-- amount of time after which non updating pb's get dropped from the perplayer setting -->
  <SerializeWrapTimeOutTime>300</SerializeWrapTimeOutTime>
<!-- how sensitive the limiter is to change. lower values will give more accurate picture but react less quickly to change in the pb runtime. default .01 -->
<SerializeWrapSignificance>0.01</SerializeWrapSignificance>
<!-- Check this option to only allow the above value per-player i.e. one player can only use .5ms by default for ALL PB they own. -->
  <SerializeWrapPerPlayer>false</SerializeWrapPerPlayer>
<!-- Insert player overrides here in ms example...-->
  <SerializeWrapPlayerOverrides>
    <Player>
      <Name>SirHamsterAlot</Name>
      <SteamId>0</SteamId>
      <PersonalMaxMs>10</PersonalMaxMs>
      <OverrideEnabled>true</OverrideEnabled>
    </Player>
  </SerializeWrapPlayerOverrides>
  <TakeIngameMeasurement>true</TakeIngameMeasurement>
</ProfilerConfig>
```

SerializeWrapTicks: the amount of ticks the PB will wait before profiling. this is to prevent the jitter from killing the PB due to it taking a while to complete.

SerializeWrapViolationsMult: Amount the damage gets multiplied by when multiple violations occur within a server restart.

SerializeWrapTimeOutTime: amount of time after which non updating pb's get dropped from the perplayer setting

SerializeWrapTime: the maximum average runtime in Milliseconds a programmable block may take, any pbs going over this value will be damaged due to "overheating".

SerializeWrapPerPlayer: this will count all pbs a player owns together and burn them based on that, aka you have 1ms for a player to run **ALL** of their scripts instead of counting per script individually.

TakeIngameMeasurement: To use its inbuild injected timer or to take the time from vanilla. true by default and reccomended to leave true.

SerializeWrapPlayerOverrides: a list of overrides;
- Name: the playername.
- SteamId: the steamid (optional, leave as 0 to just use the name)
- PersonalMaxMs: max MS override for that playername.
- OverrideEnabled: if the override is enabled for that player.