# Synthetic Data Generation Pipeline (Automated Labeling)

## 📌 Overview & Methodology
This pipeline generates photorealistic, highly diverse synthetic datasets for computer vision tasks using 3D modeling and automated simulation environments.

### ⚙️ How the Pipeline Works:
1. **3D Asset Modeling:** The pipeline begins with high-precision 3D modeling of target objects.
2. **Environment & Scene Simulation:** Using **Blender** and its Python scripting API (`bpy`), we simulate a virtual studio environment with full control over camera parameters, lens types, and lighting setups.
3. **Domain Randomization:** In each frame, programmatic Python scripts automatically apply randomized transformations:
   * **Spatial Variations:** Random object rotation, translation (location), and scaling.
   * **Material & Texture Variations:** Dynamic randomized textures, surface materials, and color variations.
   * **Background Diversity:** Ingesting randomized backgrounds from external datasets to prevent domain overfitting.
   * **Environmental Conditions:** Simulating weather artifacts such as fog, rain, snow, and lens distortions.
4. **Automated Pixel-Perfect Annotation:** Since exact 3D coordinates and camera matrices are known within the scene, accurate bounding boxes and segmentation masks are computed automatically via perspective projection—eliminating the need for manual labeling.

---
