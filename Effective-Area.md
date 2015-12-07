We start off by parametrizing the effective area of the instrument as the product of:

1. The collecting area of the XIPE optics, available in [detector/data/aeff_optics_xipe_m4_x3.asc](../blob/master/detector/data/aeff_optics_xipe_m4_x3.asc) in ascii format. This is the overall area for the three telescopes. 
2. The quantum efficiency of the MGD in the baseline configuration (Ne/DME 80/20, 1 atm, 1 cm absorption gap), available in [detector/data/eff_hedme8020_1atm_1cm_cuts80p_be50um_p_x.asc](../blob/master/detector/data/eff_hedme8020_1atm_1cm_cuts80p_be50um_p_x.asc). Mind this include the effect of the 50 um Be window and that of an energy-independent cut on the quality of the event to achieve the modulation factor predicted by the Monte Carlo.
