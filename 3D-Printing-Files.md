##STL Settings

###For SketchUp:
SketchUp needs a further plugin, SketchUp STL, install from the SketchUp Extension Warehouse or download via [this link](https://extensions.sketchup.com/en/content/sketchup-stl)

* Choose whether to export just the select geometries, or the entire model.
* Export Unit: Choose either _model units_ or select other units
* File Format: ASCII or Binary. This will make a slight difference to file size.

Also check out SolidInspector2 in the Extension Warehouse, which has many tools for finding gaps, naked edges, unconnected geometries, and other errors, which may lead to problems when processing files.

###For Rhino:
You can choose either **File > Export** or **File > Export Selected**, and **STL (Stereolithography)(stl)** from the dropdown menu. Choose Binary(default) or ASCII format - modern slicer programs handle either equally well.

####For Reference, these are the default settings:
* Tolerance: 0.001 centimeters 
* Density: 0.0
* Maximum Angle: 0.0
* Maximum Aspect Ratio: 6.0
* Minimum Edge Length: 0.0001
* Maximum Edge Length: 0.0
* Maximum Distance, Edge to Surface: 0.001
* Minimum Initial Grid Quads: 0
* Refine Mesh: On
* Jagged Seams: Off
* Pack Textures: On
* Simple Planes: Off

(you may need to press a drop-down button to access the full settings)

The command **ShowEdges** is useful when inspecting PolySurfaces for gaps, naked edges and non-manifold edges, which cause problems with preparing models for 3D printing.