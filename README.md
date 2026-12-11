# MantOS Sketch MonoDots

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-2563EB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![NumPy](https://img.shields.io/badge/NumPy-Matrix-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Pillow](https://img.shields.io/badge/Pillow-Imaging-059669?style=for-the-badge&logo=python&logoColor=white)](https://python-pillow.org/)

A generative monochrome stipple-art desktop app built with Python, Tkinter, Pillow, NumPy, and Turtle Graphics that recreates any image using brightness-scaled black ink dots.

![MantOS Sketch MonoDots Preview](screenshots/preview.png)

---

## Why This Project?

Visualizing grayscale brightness density through stipple pointillism is popular for generative art, education, and line-art studies.

* Samples brightness matrices via Pillow + NumPy and animates proportional dot sizes across a high-resolution Turtle canvas.
* Turns any portrait or photo into an animated dot-matrix illustration in one click.

---

## Features

| Feature | Description | Status |
|---|---|---|
| Brightness-Scaled Stippling | Maps grayscale pixel luminance (`0`–`255`) to variable dot diameters via NumPy. | Complete |
| Animated Turtle Canvas | Renders real-time pointillist plotting on a dedicated Turtle graphics canvas. | Complete |
| Responsive Dark Slate UI | Image selector, High-DPI icon integration, and built-in Help dialog. | Complete |

---

## Tech Stack & Dependencies

| Layer | Technology | Purpose |
|---|---|---|
| Core GUI & Canvas | Python `tkinter` & `turtle` | File dialog launcher and real-time vector dot plotter |
| Image Matrix | `Pillow` & `NumPy` | Grayscale conversion, scaling, and pixel brightness array sampling |

---

## Project Structure

```text
MantOS Sketch MonoDots/
├── MantOS_Sketch_MonoDots.py              # Application source & entry point
├── LICENSE                                # MIT License
├── README.md                             
├── .gitignore                            
├── assets/
│   └── icons/
│       └── my_icon.ico
├── docs/
│   ├── HOW_TO_USE.txt
│   └── LICENSE.txt
├── MantOS - Sketch MonoDots Setup.exe # Signed Windows installer
└── screenshots/
    └── preview.png
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mantrariziya/SketchMonoDots.git
   cd SketchMonoDots
   ```
2. Install required Python packages:
   ```bash
   pip install pillow numpy
   ```
3. Run the application:
   ```bash
   python MantOS_Sketch_MonoDots.py
   ```
4. Optional (Windows): Install via `MantOS - Sketch MonoDots Setup.exe` (also available in **Releases**).

---

## Author

Mantra Riziya

[![Portfolio](https://img.shields.io/badge/Portfolio-mantos.in-22D3EE?style=flat&logo=googlechrome&logoColor=white)](https://mantos.in)
[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
