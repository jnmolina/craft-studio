# CraftStudio (`v0.1`)

**CraftStudio** is a lightweight, zero-dependency, 100% offline web suite for mocking up 3D craft designs, generating unfolded paper/origami templates, and converting images into ready-to-use fiber art and painting patterns with universal thread and pigment matching.

## Key Features (`v0.1`)

### 1. 3D Shape & Craft Mockup Studio
- **Multi-Craft Primitives**: Add and combine Logs/Cylinders, Boxes/Cubes, Triangle Pyramids, Triangular Prisms, Yarn Spheres, Cones, Wire Loops, and Twigs.
- **Interactive 3D Transform Gizmos & Sliders**:
  - Click any shape in the 3D scene to select it.
  - Drag the on-canvas **RGB X/Y/Z Gizmo Handles** in **Move (`W`)**, **Rotate (`E`)**, or **Scale (`R`)** modes, or use the synchronized sliders.
- **Auto-Generated Craft Specs**: Live instructions for **Woodworking** (cut lists & bevel angles), **Papercraft** (cardstock net dimensions), **Crochet Amigurumi** (Magic Ring `sc` rounds), **Knitting** (cast-on & row counts), and **Wire Armatures** (cut lengths + twist allowances).
- **Blender / CAD Export**: One-click Wavefront `.OBJ` 3D mesh export.

### 2. Paper Shapes (Unfolded Nets) & Origami Folding Studio
- **Printable 3D Paper Shape Nets**: Unfolded cut-and-score templates with toggleable trapezoid glue tabs for Rectangular Boxes, Square/Triangular Pyramids, Equilateral Tetrahedrons, Triangular Prisms, and Rolled Cylinders.
- **Origami Crease Patterns**: Standard Mountain (Red Dashed) and Valley (Blue Dash-Dot) crease patterns for the Waterbomb Base, Preliminary Square Base (Crane foundation), Kite/Swan Base, Traditional Masu Box, and Miura-Ori Rigid Tessellation.
- **Live 3D Folding Simulator**: Drag the **Interactive 3D Fold Progress (0%–100%)** slider to watch the flat sheet fold into 3D.

### 3. Image-to-Pattern Generator & Universal Swatch Picker (AllThreads + Coolors Style)
- **Level of Detail (LOD) Engine**: Switch between **LOD 1 (Minimal Folk)**, **LOD 2 (Stylized Craft)**, **LOD 3 (Detailed)**, and **LOD 4 (Fine Art)**—or fine-tune Resolution (`16–88`), Palette Size (`2–18` colors), and Spatial Region Smoothing (`0–5` passes).
- **5 Pattern Output Modes**:
  - **Cross-Stitch** (14ct Aida grid + symbols)
  - **Hand Embroidery** (stylized vector contour regions + satin/long-and-short stitch guide)
  - **Paint-by-Number / Color Block** (region contours + numbered zones for Watercolor, Acrylic, and Oil painting)
  - **Crochet Tapestry / C2C** (grid + written row-by-row instructions)
  - **Knitting Colorwork** (4:5 knit stitch aspect ratio chart)
- **Universal Thread & Paint Converter**:
  - Cross-references **DMC**, **Anchor**, **Madeira**, and **Sulky** threads alongside **Artist Watercolor** (Winsor & Newton / Daniel Smith pigment codes), **Heavy Body Acrylics**, **Traditional Oil Paints**, and **Primary Mixing Formulas**.
  - Includes an interactive **Canvas Eyedropper**, **Coolors-style proportional palette bar**, custom color picker, and search box.

## Usage
Open `index.html` or `craft_studio.html` in any modern web browser. No server or build step required.
