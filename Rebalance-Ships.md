We can consume arbitrary data formats to generate and maintain alternatives to xreborn_shipfiles. Csv, json, xml, or a link to google sheets, we do not care what format you choose or how you name your rows/keys as long as they are mappable to values in the macros/wares somewhat like the examples below.    
#### Google Sheets https://docs.google.com/spreadsheets/u/0/

###### Almost sent you guys to the actual specification for json and csv but they are dry as a bone 
#### JSON https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON
```json
{
    "macros": [
        {
            "macroname": "units_size_l_canteran_transporter_macro",
            "software": [
                {
                    "software_dockmk2": {
                        "compatible": "1"
                    },
                    "software_flightassistmk1": {
                        "default": "1"
                    }
                }
            ],
            "hull": "1334561324",
            "people": "235"
        },
        {
            "macroname": "units_size_l_ice_collector_macro",
            "software": [
                {
                    "software_scannerobjectmk1": {
                        "default": "1"
                    },
                    "software_trademk1": {
                        "compatible": "1"
                    }
                }
            ],
            "purpose": "mine",
            "explosiondamage": "2345235"
        }
    ]
}
```
#### CSV https://en.wikipedia.org/wiki/Comma-separated_values
                                               
```csv
macroname,hull,people
units_size_l_canteran_transporter_macro,2345,4056 
```
#### TOML https://github.com/toml-lang/toml
```toml
[[macro]]
macroname = "units_size_l_canteran_transporter_macro"
hull = 23472409273
people = 2394
    [[macro.software]]
    ware = "software_flightassistmk1"
    compatible = 1
    default = 0
    [[macro.software]]
    ware = "software_dockmk2"
    compatible = 0
    default = 1
[[macro]]
macroname = "units_size_l_ice_collector_macro"
hull = 23472409273
people = 2394
    [[macro.software]]
    ware = "software_scannerobjectmk1"
    compatible = 0
    default = 1
    [[macro.software]]
    ware = "software_trademk1"
    compatible = 1
    default = 0
```
#### FULL XML 
- https://github.com/albysmith/XReborn-Ships/blob/master/mod_files/xreborn_shipfiles/macros/large/units_size_l_ice_collector_macro.xml
```xml
<macros>
  <macro name="units_size_l_ice_collector_macro" class="ship_l">
    <component ref="units_size_l_ice_collector" />
    <properties>
      <identification name="{78238230,317}" description="{78238230,318}" icon="ship_l_mine_01" />
      <software>
        <software ware="software_dockmk2" compatible="1" />
        <software ware="software_flightassistmk1" default="1" />
        <software ware="software_scannerlongrangemk1" default="1" />
        <software ware="software_scannerlongrangemk2" compatible="1" />
        <software ware="software_scannerobjectmk1" default="1" />
        <software ware="software_scannerobjectmk2" compatible="1" />
        <software ware="software_targetmk1" compatible="1" />
        <software ware="software_trademk1" compatible="1" />
      </software>
      <secrecy level="1" />
      <explosiondamage value="9051" />
      <storage missile="21" unit="6" />
      <purpose primary="mine" />
      <ship type="largeminer" />
      <hull max="79831" />
      <people capacity="152" />
      <physics mass="616.414">
        <inertia pitch="251.12" yaw="251.12" roll="200.896" />
        <drag forward="163.283" reverse="653.131" horizontal="238.151" vertical="238.151" pitch="190.283" yaw="190.283" roll="190.283" />
      </physics>
      <thruster tags="large" />
      <sound_occlusion inside="0.4" />
    </properties>
    <connections>
      <connection ref="cockpit_connection">
        <macro ref="bridge_arg_l_01_macro" connection="con_cockpit" />
      </connection>
      <connection ref="con_storage01">
        <macro ref="units_size_l_ice_collector_storage_macro" connection="ShipConnection" />
      </connection>
      <connection ref="con_shipstorage_s01">
        <macro ref="units_size_l_ice_collector_shipstorage_s_macro" connection="object" />
      </connection>
      <!-- <connection ref="con_dock_01">
        <macro ref="dockarea_arg_m_ship_01_macro" connection="Connection01" />
      </connection> -->
      <connection ref="con_dock_02">
        <macro ref="dockarea_tel_l_transporter_01_macro" connection="Connection01" />
      </connection>
      <connection ref="con_shipstorage_xs_01">
        <macro ref="shipstorage_gen_xs_01_macro" connection="object" />
      </connection>
    </connections>
  </macro>
</macros>
```

    If you have an idea that is in line with Vanilla balance it will be included with credit. Sizeable groups of changes that do not conform with Vanilla balance will be added into an alternative to xreborn_shipfiles that will be maintained by XReborn as insert_your_cool_mod_name.