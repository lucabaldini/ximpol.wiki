While most of the details about the format of the Instrument Response Functions (IRFs) need to be ironed out, we decided that:

1. they will be written as FITS files and;
2. we should make an effort in using FITS keywords to keep track (within the IRF files) of what went into the generation (e.g., detector configuration and software version).

Eventually the IRFs will be produced (in the proper format) by a full Monte Carlo of the detector, but for the time being we want to provide facilities to create "toy" (but realistic) IRFs based on all the different bits that we have available. To this end, we have all the relevant data files in [this folder](../tree/master/detector/data).

* [Effective Area](Effective Area)
* [Point-Spread Function](Point-Spread Function)
* [Energy Dispersion](Energy Dispersion)
* [Modulation Factor](Modulation Factor)