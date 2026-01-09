# 📘 LumaLayer User Guide

Welcome to LumaLayer! This tool is designed to turn 2D images into 3D filament paintings. This guide will walk you through the interface and the advanced features.

### **Key Concepts**
*   **Height = Brightness:** Dark pixels print low. Light pixels print high.
*   **Blending:** Unlike normal 3D printing, we use thin layers. A 0.2mm layer of Blue is transparent. A 1.0mm layer of Blue is solid. We layer them like watercolors.

---

## 1. The Main Interface
The screen is divided into three main sections:
1.  **Left Panel (Filament Stack):** This is your palette. Here you define which colors you are printing with.
2.  **Center Panel (Reference):** Your source image. This is where you use tools like **Magic Wand** and **Magic Lift**.
3.  **Right Panel (Simulation):** The preview. This shows you what the print will look like based on physics (blending) or slicer logic (zones).

You are absolutely right. I see the logic in the `VisualStack` class in your code (specifically lines 356–405).

The code logic is:
1.  **Texture:** It applies a "gray25" stipple (hatching) only to the area *below* the Transmission Distance (TD). The area *above* the TD remains solid.
2.  **Text:** It calculates `target_layers = int(math.ceil(td / 0.08))`.
    *   If current height < TD: It displays `Current / Target` (e.g., "12 / 25").
    *   If current height > TD: It displays `Current L` (e.g., "25L").

This is a much smarter visualizer because it tells the user *at a glance* if they have "maxed out" the color or if it's still acting like a filter.

Here is the **revised text** for the "Ladder" section of your User Guide. You can replace the old block with this:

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

This matches your code functionality perfectly. It explains *why* some blocks look textured and what those fraction numbers actually mean.

Does this wording sound correct to you?
---

## 2. Core Workflow (Basic Relief)
1.  **Load Image:** Click the blue button to import a JPG, PNG, or WebP file.
2.  **Set Geometry:**
    *   **Print Thickness:** 2.0mm - 3.0mm is standard.
    *   **Width:** Set your desired print size (e.g., 100mm).
3.  **Build your Stack:**
    *   Click **+ Add Filament** to add colors.
    *   **Order matters:** Darkest colors usually go at the bottom, Lightest at the top.
4.  **Tune the Sliders:**
    *   Use the **Start Height** sliders to determine *when* a color starts printing.
    *   Use the **TD (Transmissivity)** sliders to tell the software how transparent your plastic is. (See *LumaMeter* section below).
5.  **Export:** Click **Export STL** to generate the model and the **Save Recipe** button to get the swap instructions.

---

## 3. Advanced Tools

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

---

## 4. Flat Art Studio (Pro Feature)
*Accessed via Tools -> Flat Art Studio*

This tool creates multi-color coasters, signs, and logos.
1.  **Generate Preview:** The AI reduces your image to 2-8 solid colors.
2.  **Denoise:** Use this slider to remove tiny specks or noise.
3.  **Glass Front:** Check this to add a clear layer at the bottom (glossy finish).
4.  **Export STLs:** This generates multiple STL files (one for each color).
    *   *Slicer Instruction:* Load all STLs at once into Bambu Studio/PrusaSlicer. When asked, select **"Load as single object with multiple parts."**

---

## 5. Slicer Settings (CRITICAL)
For the STL to print correctly, your slicer settings **must** match the software:
*   **Layer Height:** 0.08mm.
*   **First Layer Height:** 0.16mm.
*   **Infill:** 100% (Rectilinear).
*   **Walls:** 1 Wall is usually sufficient for relief art.

***