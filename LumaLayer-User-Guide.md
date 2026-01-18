# 📘 LumaLayer User Guide

Welcome to LumaLayer! This tool is designed to turn 2D images into 3D filament paintings. This guide will walk you through the interface and the advanced features.

### **Key Concepts**
*   **Height = Brightness:** Dark pixels print low. Light pixels print high.
*   **Blending:** Unlike normal 3D printing, we use thin layers. A 0.2mm layer of Blue is transparent. A 1.0mm layer of Blue is solid. We layer them like watercolors.

***

### 1. The Main Interface
The screen is divided into three main sections:
1.  **Left Panel (Filament Stack):** This is your palette. Here you define which colors you are printing with.
2.  **Center Panel (Reference):** Your source image. This is where you use tools like **Magic Wand** and **Magic Lift**.
3.  **Right Panel (Simulation):** The preview. This shows you what the print will look like based on physics (blending) or slicer logic (zones).

***

### The "Ladder" (Visual Stack)
Between the Reference and Simulation is the Layer Ladder. This visualizes exactly how your colors are stacking up physically.

*   **Hatched Texture (////):** Indicates the filament is **Semi-Transparent**. It is currently blending with the color underneath it.
*   **Solid Color:** Indicates the filament is **Fully Opaque**. The color underneath is completely hidden.
*   **The "O" Line:** A dashed line with an "O" marks the exact height where the filament achieves full opacity based on its TD value.

**Understanding the Numbers:**
The text on the blocks tells you the layer count:
*   **Fraction (e.g., 12 / 25):** You are printing **12** layers, but you need **25** to make this color solid. *Result: Transparent/Blended.*
*   **Single Number (e.g., 8L):** You are printing **8** layers, and the color is fully saturated. *Result: Solid/Opaque.*

***

### 2. Core Workflow

**1. Load Image:**
Click the blue button to import a **JPG, PNG, or WebP** file.

**2. Set Geometry:**
*   **Print Thickness:** 2.0mm - 3.0mm is standard for most paintings.
*   **Width:** Set your desired print size (e.g., 100mm).

**3. Build your Filament Stack:**
You can build your colors using two methods.

**Method A: The Magic Click (Recommended)**
Let LumaLayer do the math for you.
1.  Look at your Reference Image. Find the **Darkest** color.
2.  **Left-Click** that spot on the image. LumaLayer will add the layer and calculate the start height automatically.
3.  Repeat this process, clicking progressively **Lighter** colors (Mid-tones, then Highlights).
4.  *Result:* A full stack generated in seconds.

**Method B: Manual Building (Precision Control)**
For users who want to build a palette from scratch.
1.  Click the green **+ Add Filament** button on the left.
2.  Select your color (or pick from the Library).
3.  Manually adjust the **Start Height** slider to determine exactly where that color begins to appear in the print depth.
4.  Repeat for as many colors as you need.

*Tip: You can mix these methods! Start with Magic Click, then manually add a specific highlight color at the top.*

**4. Tune the Sliders:**
Once your layers are created, tweak them to perfect the look:
*   **Start Height:** Adjusts when a color begins printing. Lower it to make the color appear "sooner" (covering more area). Raise it to restrict it to just the brightest highlights.
*   **TD (Transmissivity):** Tells the physics engine how transparent your plastic is. High TD = More transparent (needs to be thicker to hide colors below). Low TD = Opaque.

**5. Export:**
Click **Export STL** to generate the model and **Save Recipe** to get the text instructions for your printer.

***

Here is the complete, formatted Markdown block. You can copy this directly into your User Guide text file or Wiki editor.

***

### 3. Slicer Configuration (Critical)

LumaLayer generates standard STL files, but to achieve the correct color blending, you must configure your slicer (Bambu Studio, Orca, Cura, PrusaSlicer) with these specific settings.

*   **Layer Height:** **0.08mm**
    *   *This is the most important setting. The physics engine calculates blends based on exactly 0.08mm steps.*
*   **First Layer Height:** **0.16mm**
    *   *We use a thicker first layer for better bed adhesion. The software automatically accounts for this offset.*
*   **Infill:** **100%** (Rectilinear)
    *   *Do not use standard infill (like 15% gyroid). Filament paintings must be solid plastic to blend light correctly.*
*   **Top/Bottom Shells:** Set to **999** (or ensure it results in 100% solid infill).
*   **Supports:** **None**.
    *   *Filament paintings are flat reliefs and do not require supports.*

#### How to swap colors (Automatic vs. Manual)
Open the **Recipe Text File** saved with your STL to see the exact layer numbers for color changes.

*   **If you have an AMS/MMU (Automatic):**
    Simply paint the layers in your slicer using the layer height/color painting tool. The printer will handle the swaps automatically.

*   **If you have a Standard Printer (Manual):**
    **No AMS? No problem.** You can do this on *any* printer (Ender, Anycubic, etc.).
    1.  In your slicer (Cura/PrusaSlicer), use the "Post Processing" or "Color Change" feature to insert a **Pause** or **Filament Change (M600)** command at the start of the specific layer.
    2.  The printer will pause printing at that height and park the head.
    3.  You manually unload the old color, load the new one, and press Resume.
    4.  *Result:* A perfect multi-color print with zero expensive hardware required!

***

*(Note: Don't forget to renumber your subsequent sections! "Advanced Tools" becomes Section 4, "LumaMeter" becomes Section 5, etc.)*

### 4. Advanced Tools

### **🪄 Magic Lift (Color Pop)**
This tool allows you to "lift" specific objects (like a red umbrella in a B&W photo) so they print on top of the image.
1.  Toggle **"Lift"** ON (above the Reference Image).
2.  **Left Click** on the object you want to lift. It will turn **Green** (Mask).
3.  **Right Click** on missed spots to add them to the mask.
4.  Adjust the **"Rng" (Range)** slider to refine the selection.
5.  Adjust the **"Lift"** slider (e.g., +1.0mm) to physically raise that object.
6.  *Tip: Add a specific filament color at the top of your stack to color ONLY the lifted object.*

### **🤖 Auto-Guide (AI Helper)**
Stuck on where to start?
1.  Toggle **"Guide"** ON.
2.  The AI will analyze the image and place numbered markers (1, 2, 3...) on the dominant color zones.
3.  Use these numbers as a hint for where to click your Magic Wand or set your layers.

***

### 🧱 Force Solid (Vibrant Mode)
*Located on every Layer Control (Checkbox)*

Sometimes, colored filament can look "muddy" or transparent when printed over a dark background because the physics engine calculates that it should be thin to represent a shadow.

*   **How it works:** When you check the **"Force Solid"** box on a layer, the software overrides the physics engine. It forces that specific color to print at least **4 layers thick (0.32mm)** anywhere it appears in the image.
*   **The Result:** Colors become bold, opaque, and vibrant, even on dark backgrounds.
*   **When to use:** Perfect for **Cartoons, Logos, Text, and Pop Art**.
*   **When to skip:** Avoid using this on **Photographs or Portraits**. It removes the subtle blending needed for skin tones and soft shadows.

***

### **🩻 X-Ray Inspector**
Hover your mouse over the **Simulation Image**.
A status bar at the bottom will tell you:
*   Exact Height (mm).
*   Which Filament is active.
*   **Opacity Warning:** If a layer is too thin, it will say "⚠️ Transparent" or "⚠️ Blending."

### **🔌 LumaMeter Integration**
If you have built the LumaMeter hardware:
1.  Toggle **"Link LumaMeter"** ON.
2.  The status text will turn **Orange** ("Listening...").
3.  Insert filament into your device.
4.  The text will turn **Green** ("Linked") and the active slider will move automatically to match the real-world reading.

***

### 5. Flat Art Studio (Pro Feature)
*Accessed via Tools -> Flat Art Studio*

This tool creates multi-color coasters, signs, and logos.
1.  **Generate Preview:** The AI reduces your image to 2-8 solid colors.
2.  **Denoise:** Use this slider to remove tiny specks or noise.
3.  **Glass Front:** Check this to add a clear layer at the bottom (glossy finish).
4.  **Export STLs:** This generates multiple STL files (one for each color).
    *   *Slicer Instruction:* Load all STLs at once into Bambu Studio/PrusaSlicer. When asked, select **"Load as single object with multiple parts."**

***

### 6. Slicer Settings (CRITICAL)
For the STL to print correctly, your slicer settings **must** match the software:
*   **Layer Height:** 0.08mm.
*   **First Layer Height:** 0.16mm.
*   **Infill:** 100% (Rectilinear).
*   **Walls:** 1 Wall is usually sufficient for relief art.

***