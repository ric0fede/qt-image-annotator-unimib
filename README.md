# ImageAnnotationStage

A desktop application for image annotation and dataset creation, developed as a **Bachelor's Thesis project** at the [Imaging and Vision Laboratory](https://www.ivl.disco.unimib.it/), Università degli Studi di Milano-Bicocca.

> **Thesis**: Redesign of a desktop application for image annotation  
> **Supervised by**: Prof. Gianluigi Ciocca and Dr. Flavio Piccoli

---

## Overview

ImageAnnotationStage is a C++/Qt desktop application that allows users to manually annotate images with geometric shapes (rectangles, ellipses, and polygons) and export structured annotation files. It is designed to support dataset creation workflows for computer vision research and experiments.

## Features

- **Multiple annotation shapes**: rectangles, ellipses, and free-form polygons
- **Shape management**: move, resize, and delete individual annotations
- **Highlight mode**: visual feedback when hovering over annotation control points
- **Zoom support**: slider-based zoom with keyboard shortcuts
- **Single and multi-image workflows**: annotate a single image or navigate through a sequence
- **Annotation persistence**: save and reload annotations from structured `.txt` files
- **Customizable appearance**: configure line thickness, shape colors, and control point size via the Options dialog
- **Custom category lists**: load `.lst` files defining object classes and types

## Project Structure

```
ImageAnnotationStage/
├── main.cpp               # Entry point
├── mainwindow.cpp/.h/.ui  # Main application window and logic
├── displayimage.cpp/.h    # Image display and annotation rendering/interaction
├── options.cpp/.h/.ui     # Options dialog (colors, thickness)
├── projectwizard.cpp/.h   # Wizard for multi-image project setup
├── listtool.cpp/.h/.ui    # Tool for creating custom category lists (WIP)
├── food.lst               # Example category list file
└── ImageAnnotationStage.pro  # Qt project file
```

## Requirements

- Qt 4.8+ (or Qt 5.x with minor adjustments)
- A C++ compiler compatible with your Qt version (e.g., MinGW on Windows, GCC on Linux)
- Qt Creator (recommended IDE)

## Building

1. Open `ImageAnnotationStage.pro` in Qt Creator
2. Configure the kit (compiler + Qt version)
3. Build and run

Alternatively, from the command line:

```bash
qmake ImageAnnotationStage.pro
make
./ImageAnnotationStage
```

## Usage

### Annotating a Single Image

1. Go to **File → Annotate Single Image** (or `Ctrl+N`)
2. Select the image file (`.jpg`, `.png`, `.bmp`)
3. Load a category list (`.lst` file) defining your object classes
4. Select an **Object Class** and **Object Type** from the left panels
5. Choose a shape (**Square**, **Ellipse**, or **Polygon**) and draw on the image
6. Assign a name to each annotation when prompted
7. Save with **Save** or `Ctrl+S`

### Annotating Multiple Images

1. Go to **File → Annotate Multiple Images** (`Ctrl+M`)
2. Follow the project wizard to define a project name and output folder
3. Navigate between images using **Load Next** (`Ctrl+PgUp`) and **Load Previous** (`Ctrl+PgDn`)
4. End the session with **End Project** (`Ctrl+T`)

### Loading Existing Annotations

Use **File → Load Annotations** (`Ctrl+L`) to reload a previously saved `.txt` annotation file along with its corresponding image.

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Annotate Single Image | `Ctrl+N` |
| Annotate Multiple Images | `Ctrl+M` |
| Load Annotations | `Ctrl+L` |
| Save | `Ctrl+S` |
| Options | `Ctrl+O` |
| Instructions | `Ctrl+I` |
| Quit | `Ctrl+Q` |
| Select Square | `Ctrl+Shift+S` |
| Select Ellipse | `Ctrl+Shift+E` |
| Select Polygon | `Ctrl+Shift+P` |
| Toggle Highlight | `Ctrl+Shift+H` |
| Clear Selected | `Del` |
| Clear Last | `Ctrl+Del` |
| Clear All | `Ctrl+Shift+Del` |
| Zoom In | `Ctrl++` |
| Zoom Out | `Ctrl+-` |
| Load Next | `Ctrl+PgUp` |
| Load Previous | `Ctrl+PgDn` |
| End Project | `Ctrl+T` |

## Annotation File Format

Annotation files are plain text (`.txt`) with the following structure:

```
133518122014          ← magic number
image_filename.jpg    ← source image filename
Object	Type	Name	Shape:	x1,y1:x2,y2:...
...
```

Each annotated shape is stored with its object class, type, instance name, shape type (Square/Ellipse/Polygon), and the list of defining points at 1:1 scale.

## Category List Format

Category lists are tab-separated `.lst` files:

```
Food	Tomato Sauce
Food	Salt
Tool	Knife
Body	Face
```

Each line defines an **Object Class** and an **Object Type** (instance category).

## Acknowledgements

This project was developed as part of a Bachelor's thesis at the Imaging and Vision Laboratory (IVL), Università degli Studi di Milano-Bicocca, under the supervision of Prof. Gianluigi Ciocca and Dr. Flavio Piccoli.

## License

This project was developed for academic purposes. Please contact the authors for information on usage and distribution.
