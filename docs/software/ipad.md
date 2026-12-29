---
sidebar_position: 4
sidebar_label: Print from an iPad
---

# Print from an iPad with EFUGY 3D Slicer

Use Safari to control your M200U1 (M200 Ultra) running Klipper and EFUGY 3D Slicer to prepare a model on your iPad. You can complete the workflow without a computer.

- **[Open the guide (PDF, 6 pages)](/file/M200U1_iPad_Klipper_EFUGY_User_Guide.pdf)** for step-by-step instructions and troubleshooting.
- **[Download the complete iPad kit (ZIP)](/file/M200U1_iPad_Klipper_EFUGY_Guide_EN.zip)** for the guide, G-code templates, a 20 mm test cube and OrcaSlicer reference profiles.

## Set up your first print

1. Connect the iPad and printer to the same local network. Open the printer’s IP address in Safari and check that you can see the Klipper dashboard.
2. In the **Files** app, open **Downloads** and tap the ZIP to extract it. Open the PDF inside the folder.
3. In EFUGY, create a **Custom Klipper** profile using the settings in the guide. The JSON files in `Reference_OrcaSlicer_M200U1` are for reference. Enter the settings manually in EFUGY.
4. Open `Gcode_Templates` and copy the start template for your filament into **Start G-code**. Copy the contents of `05_End_Gcode.txt` into **End G-code**.
5. Import the STL from `Test_Model`, slice it and inspect the layer preview. Follow the guide to transfer the G-code to the printer and monitor the first layer.

:::caution Before starting the printer
These templates use M200U1 Klipper macros and fixed temperatures. Check the nozzle, bed limits, macro names and filament temperatures against your own setup before printing.
:::
