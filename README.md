# FPGA-Based Adaptive ECG Denoising & R-Peak Verification System

Hardware–software co-design of a real-time adaptive **LMS / Sign-Data LMS + FIR** noise-cancellation filter implemented in Verilog RTL for FPGA deployment, paired with a Python/Gradio R-peak detection benchmarking dashboard.

---

## Project Flow

```text
[✓] Analog Front-End      → OTA amplifier, ~90x gain
        │
[✓] ADC Digitization      → 12-bit offset binary (0–4095)
        │
[✓] Noise Test Vectors    → Baseline Wander (BW), Power-Line Interference (PLI), Muscle Noise
        │
[✓] Adaptive Noise Filter → LMS / Sign-Data LMS + FIR
        │
[✓] Verilog Filter Block  → RTL implementation
        │
[ ] FPGA Synthesis & Test → Vivado synthesis, timing/utilization & board validation
        │
[ ] R-Peak Verification   → Pan-Tompkins & 5-algorithm benchmarking (Gradio / MIT-BIH)
