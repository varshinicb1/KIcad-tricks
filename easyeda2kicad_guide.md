# Using easyeda2kicad to Convert EasyEDA/LCSC Parts to KiCad Libraries

## Overview
`easyeda2kicad` is a Python tool that converts components from **EasyEDA** or **LCSC** into **KiCad-compatible libraries** — including **symbol**, **footprint**, and **3D model**.  
It supports **KiCad v6.x** and **v5.x** formats and is especially useful for preparing parts for **JLCPCB SMT assembly**.

---

## 1. Installation
Install via pip:
```bash
pip install easyeda2kicad
```
> If `pip` defaults to Python 2, use `pip3`.

---

## 2. Get the LCSC Part Number
1. Visit the **LCSC** website → [https://lcsc.com](https://lcsc.com)  
2. Open your component’s page.  
3. Copy the **LCSC Part Number** (e.g., `C2040`) from the top-right.

---

## 3. Convert the Component
Run `easyeda2kicad` with your LCSC ID.

### Full Symbol + Footprint + 3D Model
```bash
easyeda2kicad --full --lcsc_id=C2040
```

### Save to a Custom Location
```bash
easyeda2kicad --full --lcsc_id=C2040 --output ~/Kicad_Libs/my_lib
```

---

## 4. Generated Files
By default, files are saved to:
```
~/Documents/Kicad/easyeda2kicad/
  ├── easyeda2kicad.kicad_sym       # Symbol library (KiCad v6+)
  ├── easyeda2kicad.pretty/         # Footprint library
  └── easyeda2kicad.3dshapes/       # 3D models (.wrl & .step)
```

---

## 5. Add to KiCad
### Step 1 – Set Environment Path
- **KiCad → Preferences → Configure Paths**
- Add:
```
EASYEDA2KICAD = /home/<your_username>/Documents/Kicad/easyeda2kicad/
```

### Step 2 – Add Symbol Library
- **KiCad → Preferences → Manage Symbol Libraries**
- Add global library:
```
${EASYEDA2KICAD}/easyeda2kicad.kicad_sym
```

### Step 3 – Add Footprint Library
- **KiCad → Preferences → Manage Footprint Libraries**
- Add global library:
```
${EASYEDA2KICAD}/easyeda2kicad.pretty
```

---

## 6. Use in Your Project
- When placing symbols in KiCad, search for your part by name.
- The correct footprint will already be linked.
- The 3D model will appear in the PCB 3D Viewer.

---

## 7. Additional Commands
| Action | Command Example |
|--------|----------------|
| Symbol only | `easyeda2kicad --symbol --lcsc_id=C2040` |
| Footprint only | `easyeda2kicad --footprint --lcsc_id=C2040` |
| 3D model only | `easyeda2kicad --3d --lcsc_id=C2040` |
| Legacy KiCad v5 symbol | `easyeda2kicad --symbol --lcsc_id=C2040 --v5` |
| Overwrite existing | `easyeda2kicad --symbol --footprint --lcsc_id=C2040 --output ~/libs/my_lib --overwrite` |

---

## 8. Notes & Best Practices
- **Double-check footprints and pin mappings** — the tool speeds up library creation but does not guarantee correctness.
- 3D models are saved in both `.WRL` and `.STEP` formats.
- Works on **Linux, Windows, macOS**.

---

## 9. Bulk Conversion (Optional)
If you have an **EasyEDA JSON export** of your schematic, you can automate the conversion of all components.  
*(Custom script can be made if required)*

---

**Author:** uPesy  
**License:** AGPL-3.0  
**Source:** [https://github.com/uPesy/easyeda2kicad.py](https://github.com/uPesy/easyeda2kicad.py)  
