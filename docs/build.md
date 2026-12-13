# Build and install

Open `usb2can/usb2can.sln` in Visual Studio and build it. The CANAL headers
the driver needs are in `usb2can/vscp_common`.

```bash
git clone --recurse-submodules https://github.com/grodansparadis/vscpl1drv-usb2can.git
```

Copy `vscpl1_usb2candrv.dll` to the drivers folder of the host (for the VSCP
daemon, `drivers\level1`). The adapter's Windows USB driver from 8devices
must be installed.
