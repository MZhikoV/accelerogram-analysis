# Computational analysis of real accelerograms

A MATLAB GUI for computing the frequency and energy characteristics of earthquake accelerograms. The accelerograms are selected according to the Eurocode 8 requirements for real accelerogram selection and structural analysis. Peak and integral characteristics are assessed, and the results were verified against results obtained by processing the same signals with established software.

Developed in 2016-2017 as part of my doctoral studies in structural engineering (UACEG, Sofia).

## What it calculates

- **Time series:** acceleration, velocity and displacement records
- **Response spectra:** displacement, pseudo-velocity and pseudo-acceleration spectra, computed with Newmark's method for linear single-degree-of-freedom systems (after Chopra, *Dynamics of Structures*)
- **Fourier amplitude and power spectra** (FFT-based)
- **Ground motion parameters:** PGA, PGV, PGD and their ratios, Arias intensity, RMS values, characteristic intensity, specific energy density, CAV, ASI, VSI and Housner intensity
- **Energy characteristics:** relative and absolute input energy

## Screenshots

| Data input | Time series |
|---|---|
| ![Data input](GUI_Screen/Data_input.PNG) | ![Time series](GUI_Screen/Time_series.PNG) |

| Response spectra | Fourier / power spectra |
|---|---|
| ![Response spectra](GUI_Screen/Response_Spectra.PNG) | ![Fourier and power spectra](GUI_Screen/Fourier_Power_Spectra.PNG) |

| Ground motion parameters | Energy characteristics |
|---|---|
| ![Ground motion parameters](GUI_Screen/Ground_MOtion_Parameters.PNG) | ![Energy characteristics](GUI_Screen/Energy_Characteristics.PNG) |

## How to run

1. Open MATLAB and set the `Files` folder as the current folder (or add it to the path).
2. Run `main` in the Command Window. The main window opens, and the menu leads to the other screens.
3. In the data input screen, load your accelerogram records (the file dialog accepts `.txt`, `.raw` and `.cor` files).

The GUI was built with GUIDE, which newer MATLAB releases have deprecated. Check the MATLAB version you use.

## Project structure

- `Files/main.m` - main window and menu
- `Files/acc_load_02.m` - data input
- `Files/time_series.m`, `R_spectra.m`, `Fourier.m`, `gm_param.m`, `energy.m` - the analysis screens
- `Files/NewmarkMethod.m`, `PSV_PSA.m`, `FFT_function.m`, `gm_param_function.m` - the calculation functions

## License

MIT
