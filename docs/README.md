# vscpl1drv-usb2can

A VSCP Level I driver, a *CANAL driver*, for the
[USB2CAN](https://www.8devices.com) adapter from 8devices. The VSCP daemon,
VSCP Works and other [CANAL](https://grodansparadis.github.io/vscp-doc-canal) hosts can use the adapter with it.

* Windows only. The driver is `vscpl1_usb2candrv.dll`. On Linux, the adapter has a
  SocketCAN driver in the kernel (`usb_8dev`).
* Several adapters can be used at once; they are selected by serial number.
* Classic CAN at 125, 250, 500, 800 or 1000 kbit/s, or a custom bit timing.

8devices' description of the driver: [CANAL_API.pdf](http://www.8devices.com/media/files/CANAL_API.pdf).

## Files

| File | What it is |
| :--- | :--------- |
| `usb2can/win32/usb2candrv.cpp` | The exported CANAL functions. |
| `usb2can/common/usb2canobj.cpp` | The driver object: talks to the adapter. |
| `usb2can/usb2can.sln` | The Visual Studio solution. |


Copyright (C) 2000-2026 Ake Hedman, Grodans Paradis AB. MIT license.
