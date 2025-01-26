# How to Burn Firmware in the Future?

We use GD32 chips, so first download the corresponding burning software.

## Software and Firmware
- **Burning Software:** GigaDevice_MCU_ISP_Programmer_V3.0.2.5782  
- **Firmware:** HEX file `V4.3.0.hex`  
- **Serial Port Driver:** CH340E Serial Port Chip Driver  

## Preparations for Updating

1. **Connect the Device:**  
   Connect the device to a Windows system computer via USB first.

2. **Launch the Burning Software:**  
   Launch the `GigaDevice_MCU_ISP_Programmer`.

3. **Enter Bootloader Mode:**  
   - First, press and hold the "upper" button without releasing it. After a few milliseconds, use another finger to simultaneously press and hold the "middle" button.  
   - Ensure the "upper" button is pressed before the "middle" button. Keep both buttons pressed simultaneously.  
   - This will allow the device to enter the Bootloader burning mode, and a black square will appear on the screen. This indicates that the device has entered burning mode.  
   - If the black square does not appear on the screen, repeat the process.

4. **Select the Serial Port:**  
   - In the software, select the corresponding serial port number. The number of the serial port corresponding to CH340E.  
   - After that, proceed to the next step and go to the firmware selection page.

5. **Unlock the Flash Page (if locked):**  
   - If the flash page is locked, first click to unlock it, then return to the initial screen.  
   - After that, repeat the burning steps.

## Important Notes
- **Do Not Release the Power Button:**  
   During the entire burning process, do not release the power button (especially when the progress bar is scrolling) until the burning is complete.  
   - This is necessary to prevent unexpected power loss, which may lead to errors and damage to the device.



January 24, 2024
## New! [v4.3.0](https://github.com/Weesky/KB6011/releases/tag/v4.3.0) Firmware - Essential Update!
All 2024 models are compatible and recommended to upgrade.

### Key Updates:

Fixed voltage compensation parameters.
Added support for LDN7317 parameters.
Additional optimizations and improvements.
https://github.com/Weesky/KB6011/releases/tag/v4.3.0
