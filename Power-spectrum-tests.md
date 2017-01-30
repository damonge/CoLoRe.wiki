# Validation of CoLoRe sims
## Simulations suite:
100 simulations with:
* N_grid=1536
* z_max=1.1 (Lbox=4962.7)
* R_smooth=5 Mpc/h
* ~7 million objects with positions, redshifts and ellipticities
![](https://github.com/damonge/CoLoRe/blob/master/doc/plots/nz.png)

## Analysis
* Added Gaussian photo-z to sources with \sigma_z=0.03
* Sample divided into two overlapping redshift bins (see above).
* Interpolated sources to Nside=128 maps to create maps of the galaxy overdensity and cosmic shear (E and B modes).
* Computed all (galaxy-galaxy, galaxy-lensing and lensing-lensing) full-sky power spectra with [NaMaster](https://github.com/damonge/NaMaster) for each simulation and pair of bins.
* Averaged power spectra over all simulations.
* Estimated theoretical power spectra with [LimberJack](https://github.com/damonge/LimberJack), accounting for lognormal transformation, and using non-Limber for l<100.
* The theory must be corrected (analytically) for several smoothing effects:
 * Simulation resolution.
 * Interpolation into spherical shells.
 * HealPix resolution.
* Compared theory and simulations.

## Results
<img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/cells.png" align="left" height="500" > 

|       |       |
| :---: | :---: |
| <img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/plot_d0d0.png" align="left" height="300" > | <img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/plot_d0d1.png" align="left" height="300" > |
| <img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/plot_d0e0.png" align="left" height="300" > | <img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/plot_d0e1.png" align="left" height="300" > |
| <img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/plot_d1d1.png" align="left" height="300" > | <img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/plot_d1e1.png" align="left" height="300" > |
| <img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/plot_e0e0.png" align="left" height="300" > | <img src="https://github.com/damonge/CoLoRe/blob/master/doc/plots/plot_e1e1.png" align="left" height="300" > |

## Main resolved issues
* Accounting for lognormal transformation.
* Accounting for interpolation into spherical shells.
* Shot-noise correction.
