# Martian Core Analysis

**Computational planetary seismology | Kriti 2025 Astronomy Project**

A nine-module study of the Martian interior combining seismic-wave physics, numerical simulation, and machine learning. The project explores how P- and S-wave propagation and shadow zones can inform estimates of the state and radius of Mars' core.

## Research and implementation

- Five theoretical modules covering material physics and seismic-wave behavior.
- Four practical modules covering regression-based core-radius estimation, seismic anomaly detection, and 3D visualization.
- Interactive 2D wave propagation and ray-tracing simulations.

[Module index](File%20Structure.md) · [Dataset documentation](Datasets.md) · [Final report](final_report%20%282%29.pdf)

The repository is a project submission and research exploration, not a validated independent determination of Mars' interior properties.

---

## Documentation for Running the Code

### Module 1: Wave Simulation (2D)
- **Files Included**: 2 `.py` files
- **How to Run**: 
    1. Run the script in **VS Code**.
    2. A **Tkinter window** will open, showing the simulation of seismic waves across Mars.
    3. The simulation will visualize the propagation of P and S waves.

---

### Module 2: Interactive Wave Simulation
- **How to Run**: 
    1. Run the Python script.
    2. A **Pygame window** will open.
    3. Click on the cutaway to generate a circular waveform, and interact with it.

---

### Reusable Code for the Simulation:
These functions are reused across multiple modules. 

- `get_slowness(position)`:
    - This function returns the **slowness** (analog of refractive index) for a given 2D Cartesian position on Mars.
    - Modify this function to adjust the model for your custom **P & S wave velocity** model.

- `trace_ray(origin, direction, max_steps=1000)`:
    - This function traces the ray across the 2D cutaway of Mars, starting from the **origin** and propagating in the **direction** provided.
    - Implements the project's ray-tracing procedure; changes should be checked against the assumed velocity model and numerical validation cases.

- `plot_mars_cutaway_with_rays(raypaths, mars_radius=3389.5, core_mantle_boundary=1550.0)`:
    - This function plots the ray paths on a **matplotlib** cutout of Mars.
    - This function controls the visualization; keep its geometry consistent with the physical model.

The mainline code calls these functions, rendering rays starting at a specific origin and across a range of directions. You can edit the range of directions as needed.

---

### Module 6: Seismic Signal Processing Using ML
- **Task 1**: 
    1. Open the `.ipynb` file on **Kaggle**.
    2. The dataset is public and contains 11 waves; the code runs on only 2 waves by default.
    3. Change the **file_path** with the dataset path provided in the Kaggle input window to process more waves.

- **Task 2**:
    1. This needs to be run in **VSCode**.
    2. Download the dataset from second link in  `Datasets` file where there are two links into the current directory.
    3. To Download click onto the Access Dataset button where they give option to download as zip.
    4. Extract the zip file.
    5. Open the Models folder.
    6. Bring `LSL_Models` in the current directory.
    7. Modify the **input_folder** and **output_folder** variables as necessary.
    8. Adjust the **folder_path** to the output folder.
    9. **Do not modify** the `out_subtends` variable (it stores ray termination points).
    10. `depthmodels = dataframes` assigns the Martian volume models in **pandas DataFrame format**.
    11. You can adjust the **range of angles** for initial ray paths or modify the **origin**.

---

### Module 7: Regression Model for Core Radius Prediction
- **How to Run**: 
    1. Ensure `LSL_models` is in the current directory.
    2. Run the provided code on VS Code.
    3. The results will be stored in `.csv` files.

---

### Module 8: Anomaly Detection in Seismic Data
- **How to Run**: 
    1. Open the file on **Kaggle** and run it directly.
    2. The dataset is publicly available.
    3. There are four parameters in the `detect_anomalies` function. 1st is file path,2nd is no. of components for KNN,3rd 
    is no. of epochs for autoencoders and last one is accuracy upto which anomaly has to be detected. 

---

### Module 9: Physics-Informed Neural Networks (PINN)
- **How to Run**: 
    1. Open the file on **Kaggle** and run it directly.
    2. The dataset is publicly available.

---

### Conclusion
This project explores the intricacies of seismic wave propagation on Mars, leveraging both theoretical knowledge and advanced machine learning techniques. The core findings regarding the Martian core's state and size are drawn from extensive data simulations and modeling. All necessary files and visualizations are available for further exploration.
