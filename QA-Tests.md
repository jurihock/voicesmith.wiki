## Legend

* `WH` wired headset/headphones connection
* `BT` bluetooth on/off switch (smartphone settings)
* `BH` bluetooth headset connection
* `BM` bluetooth on/off switch (app settings)

## Test correctness of audio routing

|Options|Test case 1|Test case 2|Test case 3|Test case 4|Test case 5|Test case 6|
|-------|--------|--------|--------|--------|--------|--------|
|`WH`|on|on/off|on|on|off|off|
|`BT`|on/off|on|off|on|on|off|
|`BH`|on/off|on|off|off|off|off|
|`BM`|off|on|on|on|on|on/off|
|**Expected results**|Audio routing through `WH`|Audio routing through `BH`|Immediate audio routing through `WH`|Audio routing through `WH` after a short startup delay|Error message after a short delay|Immediate error message|