
## overview
- [Supported Input Devices](./Supported-Input-Devices#supported-input-devices)
- [Device Request](./Supported-Input-Devices#device-request)
- [DSUClient](./Supported-Input-Devices#DSUClient)


## Supported Input Devices

* **Keyboard and Mouse**
  * `DInput/0/Keyboard Mouse` on Windows.
  * `XInput2/0/Virtual core pointer` on Linux.
  * `Quartz/0/Keyboard & Mouse` on MacOS.

* **any XInput device**
  * `XInput/0/Gamepad`

* **X-Box 360**
  * `SDL/0/Xbox 360 Controller`
  * `SDL/0/Controller (Xbox 360 Wireless Receiver for Windows)`
  * `evdev/0/Microsoft X-Box 360 pad 0`

* **X-Box One / X-Box One S**
  * `XInput/0/Gamepad`
  * `WGInput/0/Xbox One Game Controller`
  * `SDL/0/Xbox One S Controller`
  * `evdev/0/Microsoft X-Box One pad`
  * `evdev/0/Microsoft X-Box One S pad`
  * `evdev/0/Xbox Wireless Controller` via bluetooth.
  * `Android/1/Xbox Wireless Controller`

* **Xbox Series X**
  * `XInput/0/Gamepad`
  * `SDL/0/Xbox Series X Controller`
  * `DInput/0/Bluetooth LE...`

* **Microsoft Xbox Series S|X**
  * `evdev/0/Microsoft Xbox Series S|X Controller`

* **Xbox Elite Series 2 Controller**
  * `XInput/0/Gamepad`
  * `SDL/0/Xbox One Elite 2 Controlle`

* **DualShock 3,4,5 (DualSense)**
  * `evdev/0/Sony Interactive Entertainment Wireless Controller`
  * `evdev/0/Wireless Controller` via bluetooth
  * `DInput/0/Wireless Controller` via bluetooth
  * `DSUClient/0/DualShock4` requires a [DSUClient](./#dsuclient).
  * `SDL/0/Nefarius Software Solutions e.U. DS3 Compatible HID Device` [Nefarious DS3 Drive](https://github.com/nefarius/DsHidMini)
  * `DInput/0/DS3 Compatible HID Device` [Nefarious DS3 Drive](https://github.com/nefarius/DsHidMini)

* **DualShock 4 (DualSense)**
  * `SDL/0/PS4 Controller`

* **DualShock 5 (DualSense)**
  * `SDL/0/PS5 Controller`
  * `SDL/0/DualSense Wireless Controller`
  * `evdev/0/Sony Interactive Entertainment DualSense Wireless Controller`

* **DualSense Edge**
  * `SDL/0/Dualsense Edge Wireless Controller`
  * `evdev/0/Sony Interactive Entertainment Dualsense Edge Wireless Controlle`

* **Switch Pro controller**
  * `DInput/0/Pro Controller`
  * `DInput/0/Wireless Gamepad` via bluetooth.
  * `SDL/0/Switch Pro Controller`
  * `DSUClient/0/BetterJoy` requires a [DSUClient](./#dsuclient).
  * `DInput/0/Core (Plus) Wired Controller PowerA` from PowerA.

* **Switch Joy-con**
  * `SDL/0/Nintendo Switch Joy-Con (L/R)` via bluetooth.
  * `DSUClient/1/BetterJoy` requires a [DSUClient](./#dsuclient).

* **Steam Controller**
  * `SDL/0/Steam Controller`

* **Steam Deck**
  * `SteamDeck/0/Steam Deck`
  * `SDL/0/Steam Virtual Gamepad`
  * `evdev/0/Microsoft X-Box 360 pad 0`

* **Twin USB Gamepad PS2 adapter**
  * `SDL/0/Twin USB PS2 Adapter`
  * `DInput/0/Twin USB Joystick`

* **Stadia Controller**
  * `DInput/0/Stadia Controller rev. A`
  * `SDL/0/Google Stadia Controller`

* **Switch PowerA Spectra Wired Controller**
  * `evdev/0/Bensussen Deutsch & Associates,Inc.(BDA) NSW Spectra Wired Controller`

* **8BitDo Pro 2**
  * `evdev/0/8BitDo Pro 2`
  * `SDL/0/(8bitDo Pro 2 Wired Controller)`

* **8BitDo Ultimate Wireless**
  * `SDL/0/8BitDo Ultimate Wireless / Pro 2 Wired Controller`
  * `evdev/0/8BitDo Ultimate Wireless / Pro 2 Wired Controller`

* **8BitDo Ultimate 2.4G Wireless Controller**
  * `SDL/0/(8BitDo Ultimate wireless Controller for PC)`

* **8BitDo Ultimate 2 Bluetooth**
  * `SDL/0/8BitDo UM 2 Receiver`
  * `SDL/0/Controller (8BitDo UM 2 Receiver)`

* **8BitDo Ultimate Mobile Gaming Controller**
  * `Android/1/8BitDo Ultimate MG`

* **8BitDo Ultimate 2C Wireless**
  * `SDL/0/8BitDo Ultimate 2C Wireless`
  * `evdev/0/8BitDo Ultimate 2C Wireless`

* **Lenovo Legion Go S**
  * `SDL/0/Lenovo Legion Go S Controller`

* **Logitech F710**
  * `SDL/0/Logitech Gamepad F710`

* **Logitech F310**
  * `SDL/0/Controller (Gamepad F310)`

* **Logitech Dual Action**
  * `SDL/0/Logitech Dual Action`

* **Hori PS4 Wired Mini Gamepad**
  * `SDL/0/HORIPAD mini4`

* **Retroid Pocket 5**
  * `Android/1/Xbox Wireless Controller`

* **Wii Remote**
  * `Bluetooth/0/Wii Remote` Connect a Real Wii Remote with [Emulated Controllers](https://wiki.dolphin-emu.org/index.php?title=Configuring_Controllers#Real_Wii_Remote).

* **General DInput**
  * `DInput/0/USB GamePad`

## Device Request
if your device is not listed you can make a [device request](https://github.com/Venomalia/UniversalDynamicInput/issues/new/choose) or [contribute](https://github.com/Venomalia/UniversalDynamicInput/wiki/Add-a-Devices) a new  input devices.

## DSUClient
If you use a **DSUClient** you have to name them correctly in dolphin.  
  > Enter `Controller Settings` > **`Alternate Input Sources`**. Use the name `DualShock4` or `BetterJoy` for Switch controllers.

### recommended DSUClients
* Windows: [DS4windows](https://github.com/Ryochan7/DS4Windows).
* Linux: [ds4drv](https://github.com/TheDrHax/ds4drv-cemuhook).
* MacOS: [ds4macos](https://github.com/marcowindt/ds4macos).