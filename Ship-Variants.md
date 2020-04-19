### Ship Variants

#### using units_size_l_canteran_miner_01_macro as an example copy these files into a new mod and change their names and references
- in: xreborn_shipfiles/macros/large/example_units_size_l_canteran_miner_01_macro.xml
    - copy the file and change 
```xml
<component ref="units_size_l_canteran_miner_01" />
``` 
to:
```xml
<component ref="example_units_size_l_canteran_miner_01" />
```
- in: xreborn_shipfiles/macros/components/example_units_size_l_canteran_miner_01.xml
    - copy the file and change 
```xml
<component ref="units_size_l_canteran_miner_01" />
``` 
to:
```xml
<component ref="example_units_size_l_canteran_miner_01" />
```
- in: xreborn_shipfiles/index/components
    - copy the file, delete the other index entries, and change 
```xml
<entry name="example_units_size_l_canteran_miner_01_macro" value="Extensions/your_module_name_here/components/large/example_units_size_l_canteran_miner_01_macro" />
``` 
to: 
```xml
<entry name="example_units_size_l_canteran_miner_01_macro" value="Extensions/your_module_name_here/components/large/example_units_size_l_canteran_miner_01_macro" />
```
- in: xreborn_shipfiles/index/macros 
    - copy the file, delete the other index entries, and change  
```xml
<entry name="example_units_size_l_canteran_miner_01_macro" value="Extensions/your_module_name_here/macros/large/example_units_size_l_canteran_miner_01_macro" />
``` 
to: 
```xml
<entry name="example_units_size_l_canteran_miner_01_macro" value="Extensions/your_module_name_here/macros/large/example_units_size_l_canteran_miner_01_macro" />
```
in: xreborn_miners/libraries/wares.xml
    - copy the file, delete irrelevant ware entries, and change
```xml
<ware id="units_size_l_canteran_miner_02_ware"
```
and:
```xml
 <component ref="units_size_l_canteran_miner_02_macro"
```
to:
```xml
<ware id="example_units_size_l_canteran_miner_02_ware"
```
and:
```xml
<component ref="example_units_size_l_canteran_miner_02_macro"
```
