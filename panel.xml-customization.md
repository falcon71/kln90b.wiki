The behaviour of the unit can be customized with a panel.xml file. This file should reside in the panel folder next to the PANEL.CFG file.
```xml
<PlaneHTMLConfig>
    <Instrument>
        <Name>KLN90B</Name>
        <!-- An invalid value is not used: the unit falls back to the default and lists the value on a message at start-up -->
        <VFROnly>false</VFROnly> <!-- true, if this instrument is not rated for IFR -->
        <Input>
            <AltimeterInterfaced>true</AltimeterInterfaced> <!-- true if the altimeter is interfaced via gray code. Required for IFR. Irrelevant when Airdata.IsInterfaced is set to true  -->
            <ObsSource>1</ObsSource> <!-- 0 to disable, otherwise 1 or 2. Required for approach approval. Synced with L:KLN90B_ObsSource -->
            <HeadingInput>false</HeadingInput> <!-- true, when the KLN receives heading input from PLANE HEADING DEGREES GYRO. Instead of true, the name of another SimVar in degrees, like L:MY_GYRO_HEADING, for a custom gyro. Needed for roll steering and HDG up. Synced with L:KLN90B_HeadingInput -->
            <ElectricitySimVar>CIRCUIT ON:1</ElectricitySimVar> <!-- this boolean SimVar will be used to determine if the KLN 90B receives electricity.If an index is used, it is synced with L:KLN90B_ElectricitySimVarIndex -->
            <Airdata>
                <IsInterfaced>false</IsInterfaced> <!-- Will also provide altitude data -->
                <BaroSource>0</BaroSource> <!-- 1 or 2 if the baro setting of the respective altimeter is transmitted -->
                <Interface>RS232</Interface> <!-- RS232 or ARINC429, how the air data computer is wired. Only used by the failure simulation -->
            </Airdata>
            <ObsInterface>Analog</ObsInterface> <!-- Analog (the OBS resolver of the CDI/HSI) or ARINC429 (an EFIS). Only used by the failure simulation -->
            <HeadingInterface>ARINC429</HeadingInterface> <!-- ARINC429 or RS232, how the heading input is wired. Only used by the failure simulation -->
            <FuelComputer>
                <IsInterfaced>false</IsInterfaced>
                <Unit>GAL</Unit> <!-- GAL,IMP,L,KG or LB -->
                <Type>Avgas</Type> <!-- Avgas, JetA1 or JetB -->
                <FOBTransmitted>true</FOBTransmitted> <!-- false for a Shadin fuel computer without a fuel flow display: the pilot enters the Fuel On Board on OTH 5 and the unit counts it down by the Fuel Used. Never false together with FuelUsedTransmitted -->
                <FuelUsedTransmitted>true</FuelUsedTransmitted> <!-- false for an ARNAV fuel computer, which does not transmit Fuel Used. Never false together with FOBTransmitted -->
            </FuelComputer>
            <ExternalSwitches>
                <LegObsSwitchInstalled>false</LegObsSwitchInstalled> <!-- true, when an external switch is installed, that toggles between LEG/OBS mode. Recommended for approaches. -->
                <AppArmSwitchInstalled>false</AppArmSwitchInstalled> <!-- true, when an external switch is installed, that arms approach mode. Required for approach approval. Without it, the unit has no APT 8 page and cannot load approaches. -->
            </ExternalSwitches>
        </Input>
        <Output>
            <ObsTarget>0</ObsTarget> <!-- 0 to disable. If 1 or 2 is set, the KLN writes the OBS to this device. Synced with L:KLN90B_ObsTarget -->
            <AltitudeAlertEnabled>false</AltitudeAlertEnabled> <!-- false if altitude alert is disabled completely. even if true, you will need to include an AvionicSounds entry for kln_short_beep and kln_long_beep in your sound.xml. The SET 9 volume is in L:KLN90B_AlertVolume (0 to 99), for an RTPC on both sounds-->
            <WriteGPSSimVars>true</WriteGPSSimVars> <!-- if true, the KLN90 will write various GPS SimVars, which can be used for the HSI, RMI etc. Synced with L:KLN90B_WriteGpsSimvars -->
            <RmiInterface>OBI</RmiInterface> <!-- OBI or ARINC429, how the RMI receives L:KLN90B_GPS_WP_BEARING. Only used by the failure simulation -->
            <DataInterface>ARINC429</DataInterface> <!-- ARINC429 or RS232, how an EFIS, distance indicator or moving map receives position, distance, waypoints and the flight plan. Only used by the failure simulation -->
            <RmiInstalled>false</RmiInstalled> <!-- true, when an RMI is wired to the bearing output. Only an installed RMI can fail in the failure simulation; the output is written either way -->
            <ExternalAnnunciators> <!-- true for each remote lamp the aircraft has. Only an installed lamp can fail in the failure simulation; the outputs are written either way -->
                <MsgInstalled>false</MsgInstalled> <!-- L:KLN90B_MsgLight -->
                <WptInstalled>false</WptInstalled> <!-- L:KLN90B_WptLight -->
                <ArmInstalled>false</ArmInstalled> <!-- GPS APPROACH MODE 1. Requires Input.ExternalSwitches.AppArmSwitchInstalled -->
                <ActvInstalled>false</ActvInstalled> <!-- GPS APPROACH MODE 2. Not with VFROnly -->
            </ExternalAnnunciators>
        </Output>
    </Instrument>
</PlaneHTMLConfig>
```

**Name**: Required to be KLN90B in order to find the right tag

**VFROnly**: If set to true, then a warning screen will be displayed at startup

**BasePath**: Only necessary when [bundling the KLN with your aircraft](Bundling-the-KLN-with-your-aircraft).

## Input
**AltimeterInterfaced**: true if the altimeter is interfaced via gray code. Required for IFR. Irrelevant when Airdata.IsInterfaced is set to true

**ObsSource**: disabled with 0. Otherwise it will read `Nav OBS:1` or `Nav OBS:2` for the current OBS setting. The KLN 90B will warn the user if the current OBS setting is not correct for the current leg. You may change this value on the fly by writing `L:KLN90B_ObsSource`.

**HeadingInput**: `false`: No heading is interfaced. NAV 5 cannot be oriented to the aircraft heading, and [roll-steering](https://github.com/falcon71/kln90b/wiki/Autopilot#roll-steering) will be unavailable.  
`true`: The NAV 5 map can be oriented to the aircraft heading. The heading will also be used for wind calculations. The heading input will be read from the Simvar `PLANE HEADING DEGREES GYRO`.  
`A Simvar instead of true/false`: Same as true, but this Simvar will be read for heading input instead of the default. The Simvar is expected to be in degrees (0-359.99).  
You can turn heading input on and off on the fly by writing `L:KLN90B_HeadingInput`. The Simvar value will be kept.

**ElectricitySimVar**: If specified, the KLN 90B will check this boolean SimVar for electricity. If the value is 0, then no electricity will be available and the KLN 90B will stay or turn off. If this is an indexed value (seperated by a colon), then the index may be changed on the fly by writing `L:KLN90B_ElectricitySimVarIndex`.

### Airdata
**IsInterfaced**: If set to true, then the OTH 9 and OTH 10 pages will become available. The airdata computer will also provide altitude information which is more accurate than gray code.

**BaroSource**: Normally, the altimeter transmits pressure altitude and the pilot must enter the barometer setting for indicated altitude. Some air data computers may transmit the barometer. If set to 1 or 2, then `KOHLSMAN SETTING HG:1` or `KOHLSMAN SETTING HG:2` will be read.

### FuelComputer
**IsInterfaced**: If set to true, then the OTH 5, OTH 6, OTH 7 and OTH 8 pages will become available.

**Unit**: The unit, the computer uses. GAL,IMP,L,KG or LB

**Type**: The fuel type used when calculating GAL, IMP or L. Defaults to Avgas

**FOBTransmitted**: false if Fuel On Board must be entered by the pilot manually. Some Shadin fuel computer installations do not transmit fuel on board.

**FuelUsedTransmitted**: false if this fuel computer does not transmit Fuel Used, as is the case for ARNAV fuel computers.

### ExternalSwitches
**LegObsSwitchInstalled**: If set to true, the MOD 1 and MOD 2 pages become readonly and an external switch must to used to toggle between the LEG and OBS mode. Use `GPS OBS ACTIVE` to toggle between OBS and LEG mode. For more details, see [[External Annunciators|External-Annunciators]].

**AppArmSwitchInstalled**: Must be set to true for the APT 8 page to be available.

## Output
**ObsTarget**: If set to 1 or 2, then the current OBS value is written using the `VOR1_SET` or `VOR2_SET` K Event. You may change this value on the fly by writing `L:KLN90B_ObsTarget`.

**AltitudeAlertEnabled**: If set to false, the SET 9 page will display FEATURE DISABLED. Note: In order to use the altitude alerter, you will need to include an AvionicSounds entry for kln_short_beep and kln_long_beep in your sound.xml. `L:KLN90B_AlertVolume` holds the pilot selected volume, the range is 0-99.

**WriteGPSSimVars**: If set to true, the following GPS SimVars are written:
* `GPS OVERRIDDEN`
* `GPS MAGVAR`
* `GPS CDI SCALING`
* `GPS IS ACTIVE WAY POINT`
* `GPS IS ACTIVE FLIGHT PLAN`
* `GPS WP CROSS TRK`
* `GPS WP DESIRED TRACK`
* `GPS COURSE TO STEER`
* `GPS WP BEARING` - Please see [RMI](https://github.com/falcon71/kln90b/wiki/RMI)
* `GPS WP TRUE BEARING`- Please see [RMI](https://github.com/falcon71/kln90b/wiki/RMI)
* `GPS WP DISTANCE`
* `GPS POSITION LAT`
* `GPS POSITION LON`
* `GPS GROUND SPEED`
* `GPS GROUND TRUE TRACK`
* `GPS WP ETE`
* `GPS WP ETA`
* `GPS ETE`
* `GPS ETA`
* `GPS FLIGHT PLAN WP COUNT`
* `GPS FLIGHT PLAN WP INDEX`
* `GPS WP PREV VALID`
* `GPS WP PREV ID`
* `GPS WP PREV LAT`
* `GPS WP PREV LON`
* `GPS WP NEXT ID`
* `GPS WP NEXT LAT`
* `GPS WP NEXT LON`
* `GPS OBS VALUE`
* `GPS OBS ACTIVE`
* `GPS IS APPROACH ACTIVE`
* `GPS APPROACH MODE` 0 = ENROUTE, 1 = APR ARM, 2 = APR ACTIVE, 3 = Selftest (ARM and ACTIVE should both be lit on external annunciators. Only used during selftest, not during normal operation)
* `GPS GROUND MAGNETIC TRACK`
* `GPS WP TRACK ANGLE ERROR`

Since the KLN 90B cannot output vertical information, the following SimVars are set to 0:

* `GPS GSI SCALING`
* `GPS VERTICAL ANGLE`
* `GPS VERTICAL ANGLE ERROR`
* `GPS VERTICAL ERROR`
* `GPS HAS GLIDEPATH`

Additionally, the device will sync FPL 0 back to the internal simulator flightplan if this setting is true. You may change this value on the fly by writing `L:KLN90B_WriteGpsSimvars`.

Please create an issue if you are missing a GPS SimVar.

### Interfaces (failure simulation only)

These keys describe how the KLN 90B is wired in your aircraft. The failure simulation uses them to decide which outputs and inputs a failed interface takes with it. The defaults suit most aircraft.

| Key | Values | Default | Meaning |
|---|---|---|---|
| `Input.Airdata.Interface` | `RS232`, `ARINC429` | `RS232` | How the air data computer is wired (only with `Input.Airdata.IsInterfaced`). The baro always comes over RS-232 |
| `Input.ObsInterface` | `Analog`, `ARINC429` | `Analog` | The selected course: the OBS resolver of the CDI/HSI, or an EFIS |
| `Input.HeadingInterface` | `ARINC429`, `RS232` | `ARINC429` | How the heading input is wired (EFIS or KA 90, or an RS-232 converter) |
| `Output.RmiInterface` | `OBI`, `ARINC429` | `OBI` | How the RMI receives `L:KLN90B_GPS_WP_BEARING` |
| `Output.DataInterface` | `ARINC429`, `RS232` | `ARINC429` | How an EFIS, distance indicator or moving map receives position, distance, waypoints and the flight plan |
| `Output.RmiInstalled` | `true`, `false` | `false` | Allows failing the RMI |
| `Output.ExternalAnnunciators.*Installed` | `true`, `false` | `false` | Defines if the light is installed. A light can only fail if it is marked as installed. See [External Annunciators](https://github.com/falcon71/kln90b/wiki/External-Annunciators) for details |

## ARINC 429 and RS-232 output failures

An instrument that takes the KLN's data over a bus, an EFIS for example, cannot see when the data stop: a KLN that is
off, still booting, or whose output has failed simply sends nothing. Two read-only LVars say whether the KLN transmits:

| LVar | Type | 1 while |
|---|---|---|
| `L:KLN90B_Arinc429OutputTransmitted` | Boolean | the KLN transmits on its ARINC 429 output |
| `L:KLN90B_Rs232OutputTransmitted` | Boolean | the KLN transmits the nav data on its RS-232 output (`Output.DataInterface` RS232) |

Each is 0 while the KLN is off, while it boots until the Self Test page shows and while that output has failed (FLR: `429 OUTPUT`,
`RS-232 OUT`). An EFIS can show its reversion mode while the LVar of the output it reads is 0. An EFIS that shows the
KLN's MSG annunciation from `L:KLN90B_MsgLight` should hide it while that LVar is 0, because this LVar is also used for the MSG lamp of external annunciators.