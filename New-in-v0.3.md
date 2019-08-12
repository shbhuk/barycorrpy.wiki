1. Include barycentric correction for the Sun in `get_BC_vel()` and `exposure_meter_BC_vel()`, by using `SolarBarycentricCorrection()` function.
2. Switch from using Scipy constants to Astropy constants.
3. Cache File IO for Leap second management.
4. Predictive mode.
5. Include `PhysicalConstants` module