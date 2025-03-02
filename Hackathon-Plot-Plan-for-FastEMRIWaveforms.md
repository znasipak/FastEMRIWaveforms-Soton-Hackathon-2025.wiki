# **Hackathon Plot Plan for FastEMRIWaveforms**

This document outlines the key plots for the paper associated with the new release of the FastEMRIWaveforms package. The plots are categorized based on their focus: **accuracy**, **speed**, and **science with EMRIs**. Each section can be expanded with additional plots as necessary. With each plot, we should have an accompanying text describing what point the plot wants to get across.

---

## **1. Accuracy**  
These plots will assess how closely the FastEMRIWaveforms results match reference models.

### **Trajectory Module**
- **Plot Name:** _Phase Drift Comparison_  
  - **X-axis:** Time (years)  
  - **Y-axis:** Phase error (radians)  
  - **Goal:** Compare phase evolution of FEW-generated trajectories against a post-Newtonian (PN) benchmark after several years of inspiral.

- **Plot Name:** _Trajectory Mismatch vs. Grid Density_  
  - **X-axis:** Grid Density (number of points)  
  - **Y-axis:** Mismatch with a high-resolution reference trajectory  
  - **Goal:** Show how increasing grid density improves trajectory accuracy but with diminishing returns.

### **Amplitude Module**
- **Plot Name:** _Mode Amplitude Errors_  
  - **X-axis:** Mode index (e.g., \( n \), \( m \), \( \ell \))  
  - **Y-axis:** Relative error in amplitude compared to Teukolsky solutions  
  - **Goal:** Highlight discrepancies between different interpolation schemes (e.g., bicubic spline vs. neural network).  

### **Waveform Module**
- **Plot Name:** _Waveform Mismatch vs. Eccentricity_  
  - **X-axis:** Initial eccentricity  
  - **Y-axis:** Mismatch with reference waveforms  
  - **Goal:** Show the accuracy of the waveform module at different eccentricities.  

---

## **2. Speed**  
These plots will measure the computational efficiency of different modules.

### **Trajectory Module**
- **Plot Name:** _ODE Integration Time vs. Grid Density_  
  - **X-axis:** Grid Density  
  - **Y-axis:** Computation time (ms)  
  - **Goal:** Demonstrate the trade-off between accuracy and speed in trajectory generation.

### **Amplitude Module**
- **Plot Name:** _Interpolation Time per Mode_  
  - **X-axis:** Number of modes  
  - **Y-axis:** Interpolation time (ms)  
  - **Goal:** Compare the computational cost of different interpolation methods for mode amplitudes.

### **Waveform Module**
- **Plot Name:** _Waveform Generation Time vs. Mode Content_  
  - **X-axis:** Fraction of retained modes (\( \epsilon \))  
  - **Y-axis:** Time to generate a waveform (ms)  
  - **Goal:** Show the impact of mode selection on waveform generation speed.

---

## **3. Science (Physical Insights & Performance in Astrophysical Contexts)**  
These plots will demonstrate how the FastEMRIWaveforms package contributes to scientific discoveries.

### **Trajectory Module**
- **Plot Name:** _Inspiral Lifetime vs. Spin_  
  - **X-axis:** Black hole spin \( a \)  
  - **Y-axis:** Inspiral duration (years)  
  - **Goal:** Show how the spin of the primary black hole affects the inspiral time, relevant for LISA observation windows.

### **Amplitude Module**
- **Plot Name:** _SNR Comparison Between AAK and Kerr Models_  
  - **X-axis:** Primary mass \( M \) (in \( M_\odot \))  
  - **Y-axis:** Accumulated SNR  
  - **Goal:** Show where simpler models overestimate or underestimate the signal strength compared to fully relativistic Kerr waveforms.

### **Waveform Module**
- **Plot Name:** _Sky Localization Error vs. Eccentricity_  
  - **X-axis:** Initial eccentricity  
  - **Y-axis:** Uncertainty in sky localization (deg²)  
  - **Goal:** Show how including more waveform modes improves LISA’s ability to localize sources.

---

### **Next Steps**
- Implement Python scripts for generating each plot.
- Benchmark performance across different configurations.
- Expand with additional plots as needed.

