---
sidebar_position: 5
sidebar_label: OrcaSlicer on Mac
description: Install OrcaSlicer on macOS and import the Malyan M200 Ultra printer, process, PLA and PETG profiles.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# OrcaSlicer on Mac

[Anleitung auf Deutsch](./mac-de.md)

You can set up your M200 Ultra on a MacBook before connecting the printer. If the setup wizard does not list Malyan, import the profiles below.

**<a href={useBaseUrl('/file/M200-Ultra-OrcaSlicer.zip')} download>Download M200 Ultra profiles (ZIP)</a>** · 0.4 mm nozzle · 0.20 mm layers · PLA and PETG

## 1. Install OrcaSlicer for macOS

If you already use OrcaSlicer on your Mac, go to step 2.

1. Open the [official OrcaSlicer release](https://github.com/OrcaSlicer/OrcaSlicer/releases/latest) and scroll to **Downloads**. Choose the **macOS** file with **Mac_universal** in its name and the **.dmg** extension. It supports both Intel and Apple silicon. The Malyan **.exe** installer is for Windows.
2. Open the downloaded disk image and drag OrcaSlicer into **Applications**. Open OrcaSlicer from there.
3. If the first-run wizard asks for a printer and Malyan is missing, select **Klipper** under **Custom Printer** and finish the wizard. This is a temporary selection. Switch to the M200 Ultra profile in step 3 before slicing.

## 2. Import all four profiles

1. Save <a href={useBaseUrl('/file/M200-Ultra-OrcaSlicer.zip')} download>M200-Ultra-OrcaSlicer.zip</a> in **Downloads**.
2. In OrcaSlicer, open **New Project**. In the menu bar, choose **File → Import → Import Configs**. The adjacent **Import ZIP Archive** option is for models.
3. Select the ZIP file. If Safari already extracted it, open the folder, select the four JSON files together with **Command + A** and click **Open**.
4. On a first import, OrcaSlicer should report four configurations. If it reports none, check that you chose **Import Configs** and selected the profile package above.

## 3. Choose the M200 Ultra

Open **Prepare**. In the left panel, choose these three settings. Look under **User presets** if you still see the temporary Klipper printer.

- **Printer** — `Malyan M200 Ultra 0.4 nozzle`
- **Filament** — `Malyan Generic PLA` or `Malyan Generic PETG`, matching the spool you loaded
- **Process** — `0.20mm Standard @Malyan M200 Ultra`

![OrcaSlicer selection panel in German with the M200 Ultra 0.4 mm nozzle, Malyan Generic PLA and 0.20 mm Standard process selected](/img/M200-Ultra-Auswahl.png)

The example shows PLA in the German interface. The profile names are the same in English.

## 4. Check the preview

Open an STL model, click **Slice plate** and inspect the layers in **Preview**. Check the selected printer, nozzle and filament before printing. These profiles use the M200 Ultra's Klipper start and end macros.

**The profile appears but the printer is offline.** GitHub hosts the software download. Selecting a profile tells OrcaSlicer how to slice a model. To send a job over Wi-Fi, follow the [network connection guide](./network-printing.md). You can also [print from USB storage](./usb-printing.md).
