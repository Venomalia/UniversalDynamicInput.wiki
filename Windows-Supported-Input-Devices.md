
- **DInput/0/Keyboard Mouse**
  > **Keyboard and Mouse**.
- **XInput/0/Gamepad**
  > any **XInput** device, such as Xbox 360, Xbox One or Xbox Series X.
- **Bluetooth/0/Wii Remote**
  > Connect a Real **Wii Remote** with [Emulated Controllers](https://wiki.dolphin-emu.org/index.php?title=Configuring_Controllers#Real_Wii_Remote).
- **SDL/0/Switch Pro Controller**
  > **Switch Pro controller**, recommended [BetterJoy](https://github.com/Davidobot/BetterJoy).
- **SDL/0/Nintendo Switch Joy-Con (L/R)**
  > **Switch Joy-con**, recommended [BetterJoy](https://github.com/Davidobot/BetterJoy).
- **DSUClient/0/BetterJoy**
  > **Switch Pro controller**, recommended [BetterJoy](https://github.com/Davidobot/BetterJoy).
- **DSUClient/1/BetterJoy**
  > **Switch Joy-con**, recommended [BetterJoy](https://github.com/Davidobot/BetterJoy).
- **DSUClient/0/DualShock4**
  > **DualShock 3,4,5 (DualSense)**, recommended [DS4windows](https://github.com/Ryochan7/DS4Windows).
- **DInput/0/Bluetooth LE...**
  > **Xbox Series X** via bluetooth.
- **DInput/0/Pro Controller**
  > **Switch Pro controller**.
- **DInput/0/Wireless Gamepad**
  > **Switch Pro controller** via bluetooth.
- **DInput/0/Wireless Controller**
  > **DualShock 3,4,5 (DualSense)** via bluetooth.
- **DInput/0/Core (Plus) Wired Controller**
  > **Switch Pro controller (PowerA)**
- **DInput/0/Stadia Controller rev. A**
  > **Stadia Controller**.
- **DInput/0/USB GamePad**
  > **General DInput**.
- **DInput/0/Twin USB Joystick**
  > Twin USB Gamepad PS2 adapter
- **SDL/0/Logitech Gamepad F710**
  > Logitech F710

### Device Request
if your device is not listed you can make a [device request](https://github.com/Venomalia/UniversalDynamicInput/issues/new/choose).

### DSUClient
If you use **BetterJoy**, **DS4Windows** or any other **DSUClient** you have to name them correctly.  
Enter `Controller Settings` > **`Alternate Input Sources`**. Use the name `DualShock4` or `BetterJoy` for Switch controllers.

## DevicesTextureChanger
With the **DevicesTextureChanger.bat** in **#DefaultDevices** you can exchange certain devices.
- Changes XInput to DualShock4.