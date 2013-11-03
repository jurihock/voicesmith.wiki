# QA Tests

## Legend

* `WH` wired headset/headphones
* `BH` bluetooth headset connection
* `BT` bluetooth on/off settings (smartphone)
* `BM` bluetooth option (app)

## Test case 1

|Option|State|
|-------|-----|
|`WH`|on/off|
|`BH`|on|
|`BT`|on|
|`BM`|on|

**Result:** Audio routing through `BH`.

## Test case 2

|Option|State|
|-------|-----|
|`WH`|on|
|`BH`|off|
|`BT`|on|
|`BM`|on|

**Result:** Audio routing through `WH` after a short startup delay.

## Test case 3

|Option|State|
|-------|-----|
|`WH`|on|
|`BH`|off|
|`BT`|off|
|`BM`|on|

**Result:** Immediately audio routing through `WH`.

## Test case 4

|Option|State|
|-------|-----|
|`WH`|off|
|`BH`|off|
|`BT`|off|
|`BM`|on/off|

**Result:** Message.

## Test case 5

|Option|State|
|-------|-----|
|`WH`|on|
|`BH`|on/off|
|`BT`|on/off|
|`BM`|off|

**Result:** Audio routing through `WH`.

## Test case 6

|Option|State|
|-------|-----|
|`WH`|off|
|`BH`|off|
|`BT`|on|
|`BM`|on|

**Result:** Message.