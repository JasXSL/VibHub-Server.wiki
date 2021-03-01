Devices can attach the following metadata upon connecting:

| key | type | Description |
|---|---|---|
| numPorts | int | Nr of ports the device supports. |
| version | string | Software version of the device. Max 64 bytes. |
| hwversion | string | Hardware version of the device. Max 64 bytes. |
| capabilities | object | [Tasks](Tasks) supported by the device. Key is the task, and value either true (supported), false (not supported), or "custom" if the behavior is modified |
| custom | string | Custom data set by the device. Max 256 bytes |