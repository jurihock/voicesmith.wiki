## Legend

* `WH` wired headset/headphones
* `BH` bluetooth headset connection
* `BT` bluetooth on/off settings (smartphone)
* `BM` bluetooth option (app)

## Test cases

|Option|States 1|States 2|States 3|States 4|States 5|States 6|
|------|--------|--------|--------|--------|--------|--------|
|`WH`|on/off|on|on|off|on|off|
|`BH`|on|off|off|off|on/off|off|
|`BT`|on|on|off|off|on/off|on|
|`BM`|on|on|on|on/off|off|on|

* **Result 1:** Audio routing through `BH`.
* **Result 2:** Audio routing through `WH` after a short startup delay.
* **Result 3:** Immediately audio routing through `WH`.
* **Result 4:** Message.
* **Result 5:** Audio routing through `WH`.
* **Result 6:** Message.