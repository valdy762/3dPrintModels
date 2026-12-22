# DIY Portable Monitor Case (iPad 2 LCD)

A custom 3D-printable enclosure designed for building a portable external monitor using a salvaged **iPad 2 9.7-inch LCD panel** and an **AliExpress HDMI/eDP/LVDS driver board (scaler)**.

<img width="951" height="782" alt="assembly" src="https://github.com/user-attachments/assets/9da5367d-7c26-4290-8e45-1430d030fede" />

<img width="5712" height="4284" alt="IMG_5759" src="https://github.com/user-attachments/assets/17eac3d8-e29a-49b4-801d-e2f7e4c4d91f" />



Modeled from scratch in **FreeCAD 26.3.0**.

---

## 📋 Overview

Repurposing an old iPad 2 display (LP097X02 or compatible 1024×768 panel) into a secondary desktop monitor or Raspberry Pi display is a popular hardware hacking project. This repository contains the parametric CAD source files for a clean, protective housing that securely mounts the LCD panel, driver board, and OSD button keypad.

### Key Features
* **Custom Fit:** Tailored specifically to the dimensions and cable routing of the 9.7" iPad 2 LCD panel.
* **Integrated Scaler Mounting:** Dedicated standoffs and port cutouts for standard AliExpress iPad 2 LCD controller boards (HDMI / VGA / DC 12V / Micro-USB).
* **Accessible Controls:** Cutouts and actuator buttons for the 5-key OSD control board (Power, Menu, Up, Down, Auto/Exit).
* **Parametric Source:** Built in **FreeCAD 26.3.0** so you can easily tweak tolerances, wall thicknesses, or port cutouts to match your exact scaler revision.

---

## 🛠️ Hardware & Bill of Materials (BOM)

To complete this build, you will need the following components:

| Component | Specification / Notes | Qty |
| :--- | :--- | :--- |
| **LCD Panel** | Apple iPad 2 9.7" LCD (`LP097X02-SLN1` / `SLQ1` / `SLA1`, 1024×768) | 1 |
| **Driver Board (Scaler)** | AliExpress LVDS Controller Board for iPad 2 (HDMI + Audio / DC 12V) | 1 |
| **OSD Button Board** | 5-button control strip (usually included with the scaler kit) | 1 |
| **Power Supply** | 12V 2A DC power adapter (5.5mm × 2.1mm barrel jack) | 1 |
| **Fasteners** | M2.5 or M3 heat-set inserts and machine screws *(adjust per model)* | ~30 |
| **Insulation Tape** | Kapton or electrical tape (to insulate the back of the LCD from PCB contacts) | 1 roll |

---

## 📐 Modifying in FreeCAD

This model was designed using **FreeCAD 26.3.0**. 

---

## ⚠️ Disclaimer

* Handle the iPad 2 LCD panel and its LVDS connector with extreme care — the glass is thin and the ribbon cable tears easily.
* Double-check the pinout and voltage requirements of your specific AliExpress scaler board before powering it on.

---

## 📄 License

This project is open-source and available under the **Creative Commons Attribution-ShareAlike 4.0**.
