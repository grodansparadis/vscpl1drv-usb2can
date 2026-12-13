# Configuration and flags

A host opens a CANAL driver with a **configuration string** and **flags**
(`CanalOpen(const char *pDevice, unsigned long flags)`).

## Configuration string

```
serial;bitrate[;mask;filter]
serial;0;tseg1;tseg2;sjw;brp[;mask;filter]
```

| Part | Description |
| :--- | :---------- |
| `serial` | The serial number of the adapter: 8 letters or digits (other characters are ignored). Required. |
| `bitrate` | CAN bit rate in kbit/s: 125, 250, 500, 800 or 1000 (other values give 125). Required. 0 means the bit timing follows. |
| `tseg1`, `tseg2`, `sjw`, `brp` | The bit timing when `bitrate` is 0. All four are required then. |
| `mask`, `filter` | 32-bit mask and filter for received frames (see below). Default 0: all frames are received. |

Numbers are decimal, or hex with `0x`.

`CanalSetBaudrate` is not supported; the bit rate is set at open.

?> 8devices' CANAL API document lists the custom timing as
`tseg2;tseg1;sjw;brp`. This driver reads `tseg1` first, as shown above.

## Flags

The flags are passed to the adapter when it is opened. The values are from
8devices' [CANAL API document](https://www.8devices.com/media/products/usb2can/downloads/CANAL_API.pdf):

| Bit | Value | Description |
| :-: | :---: | :---------- |
| 0 | 1 | Loopback |
| 1 | 2 | Silent (listen only) |
| 2 | 4 | Disable automatic retransmission |
| 3 | 8 | Status frames: the adapter's status messages are passed to the host as frames |

## Filter and mask

A frame is received when `((id XOR filter) AND mask) == 0`, where `id` is the
CAN id with bit 31 set for an extended frame and bit 30 set for a remote
(RTR) frame. A mask bit set to 1 means that bit must match the filter; a
mask of 0 receives everything. The driver filters the frames itself (the
adapter's firmware has no filter). Status frames (flag bit 3) are not
filtered.

The mask and filter of the configuration string are the starting values.
`CanalSetFilter` and `CanalSetMask` change them while the adapter is open.

Example: `ED000200;125;0xC00007FF;0x80000123` receives only extended data
frames with id 0x123.

## Use it in the VSCP daemon

```json
"drivers": {
  "level1": [
    {
      "enable": true,
      "name": "usb2can",
      "config": "ED000200;125",
      "flags": 0,
      "translation": 0,
      "path": "C:\\vscp\\drivers\\level1\\vscpl1_usb2candrv.dll",
      "guid": "FF:FF:FF:FF:FF:FF:FF:F5:00:00:00:00:00:00:00:00"
    }
  ]
}
```
