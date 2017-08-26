# "check_tansfer" - preview with table mode

![table mode screenshot](https://github.com/dsmv/sdaccel/blob/master/docs/check_transfer/screenshots/Screenshot%20from%202017-08-26%20table_mode.png)

There is test table at the top of the screen.
Columns:
* **BlockWr** - count of written blocks
* **BlockRd** - count of read blocks
* **BlockOk** - count of correct blocks
* **BlockError** - count of incorrect blocks
* **SPD_CURRENT** - velocity of data transfer for last 4 seconds
* **SPD_AVR** - velocity of data transfer from test start

Test table are showing current status information during tests.

Test table are providing TableEngineConsole class: https://dsmv.github.io/sdaccel/check_transfer/classTableEngineConsole.html

The program can not be started in this mode from SDAccel or on Nimbix server.

The program can be started from Qt. Please set your terminal for wide mode (132 characters per line) 