# RadioMaster T8L ExpressLRS Firmware

This source tree builds a customized ExpressLRS 4.x firmware for the **RadioMaster T8L Internal 2.4GHz TX**. It adds an option to start the transmitter's Wi-Fi automatically after reboot.

## Important: check the controller version first

Before flashing this firmware, make sure the T8L controller is running **version 1.8**. Do not flash until you have confirmed this.

This is customized firmware for the T8L internal 2.4GHz transmitter. Do not flash it to a receiver, another radio, or a different transmitter target. Use the radio settings and regulatory domain appropriate for your location.

## Changes in this firmware

- Adds **Start WiFi automatically after reboot** to the transmitter's Wi-Fi configuration page. The setting is saved and takes effect after reboot.
- Waits five seconds after startup before automatically starting Wi-Fi.
- Tries the saved home Wi-Fi network first. If no home network is saved, or the connection cannot be made, it falls back to the **ExpressLRS TX** access point.
- Wi-Fi update mode stops ELRS RF transmission. Turn the startup option off and reboot to resume normal RF operation.

## Build on Windows

Install Git, Node.js, and PlatformIO (for example, through the PlatformIO extension in VS Code). Open PowerShell in this repository's `src` folder and build the web interface, then the T8L firmware:

```powershell
npm --prefix html run build:sx128x-tx-8285
& "$env:USERPROFILE\.platformio\penv\Scripts\platformio.exe" run -e Unified_ESP8285_2400_TX_via_UART
```

If the web build reports missing packages, install the web dependencies and retry:

```powershell
npm --prefix html ci
```

If PlatformIO asks you to choose a hardware target, select **RadioMaster T8L Internal 2.4GHz TX**. The build output is:

```text
.pio/build/Unified_ESP8285_2400_TX_via_UART/firmware.bin
```

## Flash with ExpressLRS Configurator

1. Download and install [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases).
2. Confirm the T8L controller is on **version 1.8** before continuing.
3. In Configurator, choose the **Local** option (enable advanced mode in settings before) then choose the local repo files.
4. Use the **RadioMaster T8L Internal 2.4GHz TX** target and flash using the connection method offered for your setup. Do not select a different target.
5. Reboot the radio after flashing.

## Enable automatic Wi-Fi

1. Start Wi-Fi on the T8L using its usual Wi-Fi action, then connect your computer to the T8L's Wi-Fi or to the same home network as the T8L.
2. Open `http://elrs_tx.local` in a browser. If that name does not resolve on your network, use the T8L's IP address instead.
3. In **WiFi Configuration**, save your home network details if desired, then enable **Start WiFi automatically after reboot**. The setting saves immediately.
4. Reboot the radio. After the startup delay, the T8L tries the saved home network; if it cannot connect, it starts the **ExpressLRS TX** access point. The access point password is `expresslrs`.




To return to normal RF operation, open the Wi-Fi configuration page, disable **Start WiFi automatically after reboot**, and reboot the radio. RF transmission is unavailable while Wi-Fi update mode is active.

## Use the T8L as a simulator controller

To use the controller with a flight simulator, download and set up the [ELRS Crossfire WiFi Joystick for Windows](https://github.com/juricabi/ELRS-Crossfire-WiFi-Joystick-Windows) and [vJoy](https://github.com/BrunnerInnovation/vJoy/releases). Follow the installation and connection instructions in the joystick project's README. Both the Windows bridge and vJoy are required to make the T8L controller available to simulators as a joystick.



## Warning
This Might cause issues with your drone, i haven't tested it yet.
