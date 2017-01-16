# Validation of CoLoRe sims
## Simulations suite:
100 simulations with:
* N_grid=1536
* z_max=1.1 (Lbox=4962.7)
* R_smooth=5 Mpc/h
* ~7 million objects with positions, redshifts and ellipticities
![](https://github.com/damonge/CoLoRe/blob/w_2lpt/doc/plots/nz.png)

## Analysis
* Added Gaussian photo-z to sources with \sigma_z=0.03
* Sample divided into two overlapping redshift bins (see above).
* Interpolated sources to Nside=128 maps to create maps of the galaxy overdensity and cosmic shear (E and B modes).
* Computed full-sky all (galaxy-galaxy, galaxy-lensing and lensing-lensing) power spectra with [NaMaster](https://github.com/damonge/NaMaster) for each simulation and pair of bins.
* Averaged power spectra over all simulations.
* Estimated theoretical power spectra with [LimberJack](https://github.com/damonge/LimberJack), accounting for lognormal transformation, and using non-Limber for l<100
