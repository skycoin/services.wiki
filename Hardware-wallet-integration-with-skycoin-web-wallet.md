
# Integration with the skycoin web wallet

[Skycoin's web application](https://github.com/skycoin/skycoin)

Check this [pull request](https://github.com/skycoin/skycoin/pull/1686) to see most up to date code.

## Backup

**TODO** [check this issue](https://github.com/skycoin/skycoin/issues/1708)

## Pin code

**TODO** [check this issue for PIN code integration](https://github.com/skycoin/skycoin/issues/1765)

**TODO** [check this issue for PIN code configuration from the web wallet](https://github.com/skycoin/skycoin/issues/1768)

The PIN code can be configured from skycoin-cli using command:

    skycoin-cli deviceSetPinCode

## Use many connected devices at the same time

**TODO** [check this issue](https://github.com/skycoin/skycoin/issues/1709)

## Wipe a device from the web wallet

**TODO** [check this issue](https://github.com/skycoin/skycoin/issues/1769)


## Web wallet dependencies to external code

Here is the external code that was added in the project for hardware wallet integration:
* Low level interface to decode google protobuf messages used in the communication with the PC under [github.com/golang/protobuf](https://github.com/mpsido/skycoin/tree/develop-hardware-wallet/vendor/github.com/golang/protobuf).
* To send/receive messages from/to usb wire : [wire](https://github.com/mpsido/skycoin/tree/develop-hardware-wallet/src/device-wallet/wire), [usb](https://github.com/mpsido/skycoin/tree/develop-hardware-wallet/src/device-wallet/usb) and [usbhid](https://github.com/mpsido/skycoin/tree/develop-hardware-wallet/src/device-wallet/usbhid)

## Other TODOs

Known bugs and code improvements:
* Golang functions communicating with the device need to timeout if the device is not ansering. [issue #1771](https://github.com/skycoin/skycoin/issues/1771)
* Code would be more easy to work on if there was a "device-wallet" factory (very useful when we will fix issue [#1709](https://github.com/skycoin/skycoin/issues/1709))
* When the wallet is waiting for a PIN code we might have to create a callback to be called when the pin code arrives (current code makes the GUI to say what the PIN code is sent for, and the parameters need to be repeated).
* Pin code integration for Check signature message in skycoin-cli [issue #1775](https://github.com/skycoin/skycoin/issues/1775)
* update [e2e tests](https://github.com/skycoin/skycoin/issues/1783)
