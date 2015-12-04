Here is a provisional list of the quantities we would like to have in the output FITS file.

(Note we still have to work out the header section.)

* `ENERGY` (KeV): Reconstructed energy of the event
* `ABSORPTION_X` (mm): Reconstructed absorption x coordinate for the event
* `ABSORPTION_Y` (mm): Reconstructed absorption y coordinate for the event
* `POLARIZATION_ANGLE` (degrees): reconstructed emission angle of the photoelectron
* `RA` (degrees): Reconstructed direction of the event in Right Ascension
* `DEC` (degrees): Reconstructed direction of the event in Declination
* `L` (degrees): Reconstructed direction of the event in Galactic Longitude
* `B` (degrees): Reconstructed direction of the event in Galactic Latitude
* `THETA` (arcmin): Reconstructed angle of incidence of the event with respect to the boresight
* `PHI` (degrees): Reconstructed angle of incidence of the event with respect to the +X axis
* `TIME` (seconds): Mission elapsed time when the event was detected (seconds since 00:00:00 on January 1, 2001 UTC)
* `EVENT_ID`: Sequence number for the event
* `RUN_ID`: Unique identifier for the data acquisition period
* `RECON_VERSION`: TBD
* `CALIB_VERSION`: TBD
* `LIVETIME` (seconds): TBD

And, for simulated data, we obviously like to have:

* `MC_ENERGY` (KeV): Monte Carlo energy of the event
* `MC_ABSORPTION_X` (mm): Monte Carlo absorption x coordinate for the event
* `MC_ABSORPTION_Y` (mm): Monte Carlo absorption y coordinate for the event
* `MC_POLARIZATION_ANGLE` (degrees): polarization  angle of the photon emitted by the source
* `MC_SRC_ID` (number,number): ID of the source, ID of the component
* `MC_RA` (degrees): Monte Carlo direction of the event in Right Ascension
* `MC_DEC` (degrees): Monte Carlo direction of the event in Declination
* `MC_L` (degrees): Monte Carlo direction of the event in Galactic Longitude
* `MC_B` (degrees): Monte Carlo direction of the event in Galactic Latitude
* `MC_THETA` (arcmin): Monte Carlo angle of incidence of the event with respect to the boresight
* `MC_PHI` (degrees): Monte Carlo angle of incidence of the event with respect to the +X axis
* `XIMPOL_VERSION`: TBD