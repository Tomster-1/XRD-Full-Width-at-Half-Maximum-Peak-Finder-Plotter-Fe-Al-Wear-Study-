Python script for background-corrected FWHM extraction from X-ray diffraction (XRD) data, applied to Fe and Al samples before and after wear.

The workflow:
- Imports raw XRD angle–intensity data from Excel
- Cleans and standardises Fe/Al before–after datasets
- Computes FWHM using local background subtraction and linear interpolation
- Supports narrow-window peak isolation for low-intensity or noisy peaks
- Outputs numerical FWHM values for key crystallographic planes
- Generates verification plots showing peaks, half-maximum levels, and FWHM bounds

Designed for microstructural comparison (e.g. peak broadening due to wear, strain, or crystallite size effects) with transparent, reproducible peak-width measurement.

PYTHON OUTPUT (Doesn't Include Plots):
Calculated FWHM Values (Beta, degrees)
Fe BEFORE (110): 0.33368559614299187 ≈ 0.334
Fe BEFORE (200): 0.12235791550722297 ≈ 0.122
Fe AFTER (110): 0.29164113750991305 ≈ 0.292
Fe AFTER (200): 0.07486363407258523 ≈ 0.075
Al BEFORE (111): 0.15171625347444007 ≈ 0.152
Al BEFORE (200): 0.06732689771396139 ≈ 0.067
Al BEFORE (220): 0.07411498001567907 ≈ 0.074
Al AFTER (111): 0.22641253556934515 ≈ 0.226
Al AFTER (200): 0.21661193045665783 ≈ 0.217
Al AFTER (220): 0.2994683972307115 ≈ 0.299
