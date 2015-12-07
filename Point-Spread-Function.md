Apparently estimating the PSF based on the design of the optics is more difficult that predicting the effective area, as the former depends on the defects of the surfaces (i.e., you need some metrology on the actual mirrors).

We shall start by assuming a gaussian + King profile with a HEW of 15 arcsec. A few papers of interest for implemented an actual model out of this are:

* Romano P. et al., [_In-flight calibration of the SWIFT XRT effective area_](http://proceedings.spiedigitallibrary.org/proceeding.aspx?articleid=868815), Proc. SPIE **5898**, 589819 (2005)
* Fabiani S. et al., [_The Imaging Properties of the Gas Pixel Detector as a Focal Plane Polarimeter_](http://arxiv.org/abs/1403.7200), ApJS **212** (2014)

(Particularly, we want to use the same parameters beta and rc in the Fabiani et al. 2014.)