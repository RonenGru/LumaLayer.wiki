# 📘 LumaLayer User Guide (v1.2)

Welcome to LumaLayer! This tool is designed to turn 2D images into 3D filament paintings and unique physical products. This guide will walk you through the interface and the advanced merchandise features.

### **Key Concepts**
*   **Height = Brightness:** Dark pixels print low. Light pixels print high.
*   **Blending:** We use very thin layers (0.08mm). By stacking different colors, we can predict exactly how they blend to create new shades based on the **Beer-Lambert Law** of light physics.
*   **Merchandise Factory:** LumaLayer isn't just for making plates; it generates ready-to-sell products like **interlocking puzzles** and **packaging**.

***

### 1. The Main Interface
The screen is divided into three main sections:
1.  **Left Panel (Filament Stack):** Your palette. Define your colors and TD values here.
2.  **Center Panel (Reference):** Your source image. Use the **Magic Wand**, **Personalization Tools**, and **Zoom** here.
3.  **Right Panel (Simulation):** The preview. This shows you a physics-based simulation of how the final plastic object will look.

**💡 Pro Tip for Laptop Users:**
If the text is too small on your screen, use **View > Zoom** in the top menu to scale the interface (125% - 150% is recommended for High-DPI laptops).

***

### 2. Personalization Suite (Pro Feature)

Located in the Sidebar under the **"Cookie Cutter"** and **"Text Overlay"** tabs.

*   **Cookie Cutter (Shaping):** Change the silhouette of your print. Choose from Circles, Hearts, Stars, or Rounded Rectangles.
*   **Keychain Loop:** Check the "Add Keychain Loop" box to automatically add a reinforced 3D loop to the top of your object. Use the position sliders to place it anywhere on the edge.
*   **Text Overlay:** Add text directly to the 3D model. 
    *   **Resolution Independent:** Text stays crisp and scales perfectly regardless of image resolution.
    *   **Custom Fonts:** Click the folder icon [📁] to load any `.ttf` or `.otf` file from your computer.

***

### 3. The Merchandise Factory (Pro Feature)

This module turns your art into a finished product.

#### **🧩 The Puzzle Factory**
 Turn your art into a fully interlocking 3D Jigsaw Puzzle.
 1.  **Grid Size:** Adjust the number of pieces (e.g., 5x5).
 2.  **Tolerance (Gap):** This is the physical gap between pieces. 0.20mm is standard. If pieces are too tight, increase this to 0.25mm.
 3.  **Export Puzzle STLs:** Generates a **single STL file** containing all the interlocking pieces.
 
 *   **💡 Pro Tip:** If you want to print pieces one at a time or rearrange them on your bed, open the file in your slicer (Bambu Studio, Orca, PrusaSlicer), right-click the model, and select **"Split to Objects."** This will allow you to move every piece individually while keeping them all in one project.

***

#### **🖼️ Assembly Mats**
Creates a dedicated tray to help assemble and display your puzzle.
*   **Full Inlay Mode:** Includes raised ridges that trace the jigsaw pattern. Great for stability and beginners.
*   **Border Only Mode:** A clean outer frame with a solid floor. Provides stability without giving away the puzzle solution.

#### **📦 LumaBox Generator**
Generates custom-fitted, sliding-lid packaging.
*   **Automatic Scaling:** The Tray and Lid are automatically calculated to fit your specific puzzle or painting.
*   **Custom Lid:** The lid automatically features an embossed version of your artwork and text, creating a professional retail look.

***

### 4. Hardware Integration (LumaMeter v3.0)

LumaLayer integrates wirelessly with the **LumaMeter** hardware sensor.

1.  **WiFi Link:** Toggle "Link LumaMeter" ON. 
2.  **Calibration:** Insert your filament into the device. The sensor will take a high-precision 300ms reading.
3.  **Instant Sync:** The TD value and the estimated RGB color will fly wirelessly into the LumaLayer sidebar. 

*If your device is not connected to WiFi, follow the mobile-setup instructions on our [Firmware Installer Page](https://ronengru.github.io/LumaLayer/flash.html).*

***

### 5. Advanced Art Tools

#### **🪄 Magic Lift (Subject Isolation)**
"Lift" specific objects (like a red umbrella in a B&W photo) so they print at a higher Z-height.
1.  Toggle **"Edit Mask"** ON.
2.  **Left Click** on the object to mask it (turns Green). **Right Click** to add missed spots.
3.  Adjust **"Lift"** slider to physically raise the object's geometry.

#### **🧱 Force Solid (Vibrant Mode)**
*Located on every Layer Control (Checkbox)*
Check this box to bypass the blending physics for a specific color.
*   **How it works:** It forces that specific color to print with at least **5 layers of thickness (0.40mm)**.
*   **When to use:** Crucial for **Text, Frames, and Logos** where you want pure, opaque color without shadows bleeding through from below.

***

### 6. Slicer Configuration (CRITICAL)

To get the correct results, your slicer (Bambu Studio, Orca, Cura, PrusaSlicer) **must** use these settings:

*   **Layer Height:** **0.08mm**
*   **First Layer Height:** **0.16mm**
*   **Infill:** **100% (Rectilinear)**. 
*   **Bottom/Top Shells:** Set to **4 or more**. (This ensures the print is solid plastic with no internal air gaps).
*   **Walls:** **1 or 2** is sufficient.

#### **How to use the "Recipe"**
When you save your art, LumaLayer generates a **Recipe (HTML/Text)**. 
1.  Open the Recipe file.
2.  It will tell you exactly which layer number to swap your filaments (e.g., *Layer 18: Swap to Red*).
3.  In your slicer, right-click the layer slider and select **"Add Pause"** or **"Change Filament"** at those specific numbers.

***

### 7. Support & Community
LumaLayer is built for creators. If you need help or want to show off your prints:

*   **Discord:** [Join the Community](https://discord.gg/RNgHYxhQff)
*   **Tutorials:** [Watch on YouTube](https://www.youtube.com/@CreatewithTech)
*   **Ko-Fi:** [Support the Project / Get Pro](https://ko-fi.com/createwithtech)

***
*Guide Version: 1.2 | Last Updated: March 2026*