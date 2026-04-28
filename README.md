# StarWars-UE5-Lumen-Nanite-Cinematic
A high-fidelity Star Wars cinematic sequence rendered in Unreal Engine 5, featuring custom interior modeling, Nanite geometry optimization, and Lumen global illumination.  A fully optimized cinematic environment built in Unreal Engine 5, utilizing advanced rail camera rigging, real-time Lumen lighting, and custom 3D architecture.

**Author:** Muhammad Shayan Shahbaz  
**Engine:** Unreal Engine 5  

## Please download vidoe to view Thank you!

---

##Project Showcase

*Click the link below to view the final rendered cinematic sequence:*
* **Final Render:** [`shipp.mp4`](./shipp.mp4)

---

## Technical Architecture & Features

This environment was built with a strong focus on real-time rendering optimization and cinematic composition.

### 1. Rendering & Lighting (Lumen)
* **Real-Time Global Illumination:** Utilized UE5's Lumen for fully dynamic lighting and reflections, completely bypassing the need for pre-baked lightmaps.
* **Surface Reflections:** Highly optimized metallic and glossy material textures for the ship's interior flooring to dynamically reflect character models and the surrounding environment.
* **Atmospheric Lighting:** Configured scene capture camera settings to balance the harsh directional lighting of space with the ambient, sterile interior lighting of an Imperial ship.

### 2. Geometry Optimization (Nanite)
* **Micro-Polygon Rendering:** Leveraged Nanite virtualized geometry to seamlessly render massive armies of high-resolution Stormtrooper models and TIE Fighter assets without suffering frame drops or compromising performance. 

### 3. Cinematography & Camera Rigging
* **Advanced Camera Tracking:** Rigged virtual rail cameras to achieve smooth, professional tracking shots that mimic heavy physical camera dollies used in live-action filmmaking.
* **Depth of Field (DoF):** Applied physical camera parameters (f-stop, focal length) to isolate subjects and create a realistic cinematic blur in the foreground and background.

### 4. 3D Modeling & Asset Integration
* **Custom Architecture:** Designed, modeled, and textured the primary focal point—the massive interior ship bay—from scratch. 
* **Asset Integration:** Sourced and seamlessly integrated third-party high-poly models (Stormtroopers, TIE Fighters) into the custom environment, ensuring uniform lighting reaction and textural consistency across all assets.
