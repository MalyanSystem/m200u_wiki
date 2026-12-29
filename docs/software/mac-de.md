---
displayed_sidebar: mySidebar
pagination_prev: null
pagination_next: null
description: OrcaSlicer auf dem Mac installieren und die Profile für den Malyan M200 Ultra mit 0,4-mm-Düse, PLA und PETG importieren.
---

import useBaseUrl from '@docusaurus/useBaseUrl';

# OrcaSlicer auf dem Mac

[English instructions](./mac.md)

Fehlt der Malyan M200 Ultra in der Druckerauswahl? Mit den folgenden Schritten können Sie das Profil auf Ihrem MacBook hinzufügen. Der Drucker muss dafür noch nicht mit dem Mac verbunden sein.

**<a href={useBaseUrl('/file/M200-Ultra-OrcaSlicer.zip')} download>M200-Ultra-Profile herunterladen (ZIP)</a>** · 0,4-mm-Düse · 0,20 mm Schichthöhe · PLA und PETG

## 1. OrcaSlicer für macOS installieren

Wenn OrcaSlicer auf Ihrem Mac bereits läuft, können Sie direkt mit Schritt 2 beginnen.

1. Öffnen Sie die [offizielle Downloadseite von OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer/releases/latest) auf GitHub. Unter **Downloads** finden Sie in der Zeile **macOS** die Datei mit **Mac_universal** im Namen und der Endung **.dmg**. Sie eignet sich für Macs mit Apple-Chip und für Intel-Macs. Die Malyan-Datei mit der Endung **.exe** ist für Windows.
2. Öffnen Sie die heruntergeladene Datei und ziehen Sie OrcaSlicer in den Ordner **Programme**. Starten Sie OrcaSlicer von dort.
3. Falls der Einrichtungsassistent eine Druckerauswahl verlangt und Malyan fehlt, wählen Sie unter **Benutzerdefinierter Drucker** zunächst **Klipper**. Schließen Sie den Assistenten ab. Wechseln Sie vor dem Slicen in Schritt 3 auf das Profil für den M200 Ultra.

## 2. Vier Profile importieren

1. Speichern Sie <a href={useBaseUrl('/file/M200-Ultra-OrcaSlicer.zip')} download>M200-Ultra-OrcaSlicer.zip</a> im Ordner **Downloads**.
2. Öffnen Sie in OrcaSlicer ein **neues Projekt**. Wählen Sie oben in der Menüleiste **Datei → Importieren → Konfigurationen importieren**. Der benachbarte Menüpunkt **Zip-Archiv importieren** ist für Modelle gedacht.
3. Wählen Sie die ZIP-Datei aus. Falls Safari sie bereits entpackt hat, öffnen Sie den Ordner, markieren Sie die vier JSON-Dateien gemeinsam mit **⌘ + A** und klicken Sie auf **Öffnen**.
4. Beim ersten Import sollte OrcaSlicer vier importierte Konfigurationen melden. Falls keine importiert wurde, prüfen Sie bitte, ob Sie **Konfigurationen importieren** und das oben verlinkte Profilpaket ausgewählt haben.

## 3. Den M200 Ultra auswählen

Öffnen Sie **Vorbereiten** und wählen Sie links die folgenden Einstellungen. Wenn Sie noch den vorläufigen Klipper-Drucker sehen, öffnen Sie die Druckerliste und schauen Sie unter **Benutzerdefinierte Profile** nach.

- **Drucker** — `Malyan M200 Ultra 0.4 nozzle`
- **Filament** — je nach eingelegter Rolle `Malyan Generic PLA` oder `Malyan Generic PETG`
- **Prozess** — `0.20mm Standard @Malyan M200 Ultra`

![Beispiel mit Malyan M200 Ultra, 0,4-mm-Düse, Malyan Generic PLA und 0,20 mm Schichthöhe](/img/M200-Ultra-Auswahl.png)

## 4. Die Vorschau prüfen

Öffnen Sie ein STL-Modell, klicken Sie auf **Aktuelle Platte slicen** und prüfen Sie die Schichten in der **Vorschau**. Kontrollieren Sie vor dem Druck die Auswahl von Drucker, Düse und Filament. Die Profile verwenden die Klipper-Start- und Endmakros des M200 Ultra.

**Das Profil ist da, aber der Drucker ist offline?** Auf GitHub laden Sie die Software herunter. Das Druckerprofil legt fest, wie OrcaSlicer das Modell für den Druck vorbereitet. Für die Übertragung per WLAN folgen Sie der [bebilderten Netzwerkanleitung](./network-printing.md). Sie können auch [über einen USB-Stick drucken](./usb-printing.md).
