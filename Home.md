# Presentation of the wiki

Welcome to the FluoGAN wiki ! It aims to help the users tuning the parameters since it is not fully automatic for now. There are two kind of parameters : those which depends on the device et the other which depends on the sample. The parameters belonging to the first category can be tuned once for a particular setup, for example with a calibrated phantom sample, and then reused for every acquisition with this setup. The second category contains other parameters that may need to be changed from a sample to another.

1. Setup dependent : 
* PSF width (defined by the numerical aperture `NA`, `wavelength`, pixel size `px` or directly given full width half maximum `FWHM`)
* gain factor `alpha` which is usually automatically estimated. 
2. Sample dependent : 
* regularization parameters `g_x_l1` and `g_b_grad`. 

## First step : without discriminator

