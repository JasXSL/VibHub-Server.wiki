Welcome to the VibHub developer wiki! Before we start, let's go over some terms:

| Term | Explanation |
|---|---|
| Device | This is the physical hardware VibHub |
| App | The code that sends vibration instructions to the Device |
| Server | This is the server that relays messages between the Device and the App |
| deviceID | A unique ID for each Device that allows the App to communicate with it |


# Related repositories

| Name/Link | Description |
|---|---|
| [VibHub Mini](https://github.com/JasXSL/VibHub-Mini) | Official 18650 Version of the VibHub |
| [VibHub ESP32](https://github.com/JasXSL/VibHub-ESP32) | Official 4xAA Version of the VibHub |
| [VibHub Browser](https://github.com/JasXSL/VibHub-Browser) | Official JS client library |
| [XOBJ SL Library](https://github.com/JasXSL/SL-XOBJ/blob/master/xobj_core/classes/jas%20VibHub.lsl) | Second Life library built on the XOBJ framework |
| [Browser Example](https://github.com/JasXSL/VibHub-SocketDemo) | Example browser app that you can run from a harddrive |


# Introduction

The VibHub consists of 3 parts:

1. The VibHub. This is your physical hardware, referred to as the Device
2. The App. This is the program that sends vibration instructions to your Device.
3. The Server. This is the server that connects the VibHub and App and relays messages between them.

# API Documentation

* [REST Program API](Server-%7C-REST-Program-API)
* [Websocket API](Server-%7C-Websocket-API)
* [VibHub Tasks](Tasks)
