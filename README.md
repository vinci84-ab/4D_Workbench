# 4D Seismic Feasibility Workbench

## How to Use It

### 1. Load a Well

- Import a **LAS 2.0** or **CSV** file, or select one of the two demo wells.
- The application automatically matches curves based on:
  - Mnemonic
  - Unit
  - Value range
- Each curve role is displayed with a **status badge**.
- You can manually change curve assignments or units.
- Select the **"No Density, No Shear"** demo to explore the curve derivation workflow.

### 2. Confirm Derived Curves

A dialog identifies measured curves and lists the curves that will be generated using the following methods:

- **Vsh (Shale Volume):** Calculated from the gamma-ray index.
- **Porosity:** Derived from density or density-neutron, including shale correction.
- **Sw (Water Saturation):** Calculated using Archie's equation, or assigned a constant when resistivity is unavailable.
- **Density:** Estimated using the Gardner relationship.
- **Vs (Shear Velocity):** Estimated using a Castagna sand/shale blend.

> **Important:** The application highlights uncertainties associated with derived curves, particularly when Vs is estimated from Vp.

### 3. Select the Target Zone

Define the reservoir interval using any of the following methods:

- Enter the **top and base depths** manually.
- Click directly on the well log.
- Drag the red horizontal boundary lines.
- Use **"Suggest Sand"** to automatically identify the best clean-sand interval.

**Visualization:**

- Solid red horizontal lines indicate the target-zone boundaries across all tracks.
- A yellow shaded band highlights the selected interval.
- Dashed log curves identify derived properties.

### 4. Model the 4D Seismic Response

#### Controls

Adjust the following parameters using interactive sliders:

- **ΔSw:** Change in water saturation
- **ΔSg:** Change in gas saturation
- **ΔP:** Change in pore pressure
- **PVT:** Pressure-volume-temperature properties
- **Stress Sensitivity:** Rock-frame response to effective stress changes
- **Seismic Settings:** Parameters controlling synthetic seismic modelling

#### Calculation Methodology

The application combines:

1. **Gassmann Fluid Substitution** to model changes in elastic properties caused by fluid replacement.
2. **Batzle-Wang Fluid Modelling** to estimate reservoir fluid properties.
3. **Stress-Dependent Dry-Frame Correction** to account for pressure-induced changes in rock stiffness.

The calculated 4D response is separated into three components:

- **Fluid-only response**
- **Pressure-only response**
- **Combined fluid and pressure response**

---

## Outputs

### 1. Base vs. Monitor Elastic Logs

Comparison of baseline and monitor properties:

- **Vp:** Compressional velocity
- **Vs:** Shear velocity
- **Ip:** Acoustic impedance
- **Is:** Shear impedance
- **Vp/Vs:** Velocity ratio

**Visualization:** Red/blue difference fills highlight changes between baseline and monitor conditions.

### 2. Rock-Physics QC Crossplots

Six quality-control crossplots featuring:

- Colour coding by **Sw, Vsh, PHIE, GR, or depth**
- Base-to-monitor vectors showing changes in elastic properties
- **Castagna** and **Gardner** reference trend lines

### 3. Synthetic Seismic Responses

Ricker-wavelet synthetic seismograms for:

- Baseline seismic
- Monitor seismic
- Difference seismic

### 4. Angle Gathers

- Synthetic angle gathers covering **0° to 40°**.

### 5. Summary and Export

- Summary table of modelling results
- **CSV export** of calculated outputs

---

## Caveats and Limitations

### 1. Rock-Physics Parameter Calibration

The default rock-physics parameters are generic starting values, including:

- Quartz and clay elastic moduli
- Stress sensitivities
- Overburden pressure gradient

> **Recommendation:** Calibrate these parameters using field-specific measurements before relying on absolute predictions.

### 2. Initial Pressure and Temperature

- Initial pore pressure and reservoir temperature are automatically estimated from the selected zone depth.
- These estimates remain active until the corresponding sliders are manually adjusted.

### 3. Default Pressure Depletion

- The initial pore-pressure change is set to **−3 MPa**, representing reservoir depletion.
- This produces a non-zero stress-related seismic response by default.
- Set **ΔP = 0 MPa** to isolate the fluid-substitution response.

---

## Key Takeaway

The **4D Seismic Feasibility Workbench** provides an integrated workflow for:

1. Well-log conditioning and curve validation
2. Missing log derivation
3. Rock-physics modelling
4. Fluid substitution and pressure sensitivity analysis
5. 4D seismic feasibility screening
6. Quality-control visualization
7. Synthetic seismic modelling
8. Results summarization and CSV export
