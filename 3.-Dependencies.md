BCPy has the following external package dependencies - 

1. [astropy](http://www.astropy.org/)
2. [numpy](http://www.numpy.org/)
3. [scipy](https://www.scipy.org/) 
4. [jplephem](https://pypi.python.org/pypi/jplephem)

When the `setup.py` file is run during installation of BCPy, setuptools will attempt to find these packages and download / update them if it is unable to do so. 



Further, these will be first time installations: 
On importing the package for the first time - 
1. IERS bulletin using the Astropy utility . Updated either when the file is more than 30 days old, or when a date is queried that it does not cover. 

On running `call_bcpy()` for the first time - 

2. Ephemerides from jplephem. The default is set to DE430, this file would be downloaded the first time barycorrpy is run. This ephemeris is about 100MB in size. 

3. Leap Second [file](http://maia.usno.navy.mil/ser7/tai-utc.dat) (`leap_sec.txt`) to account for differences between TAI and UTC. 
This will be accompanied by the creation of an auxiliary file called `leapsec_log.txt` to check for when the leap second file needs to be updated. 

4. The `hip2.dat` file is included with the package installation and is the Hipparcos catalogue. It can be used to extract positional information of the star. The Hipparcos catalogue is sourced from [Vizier](http://vizier.cfa.harvard.edu/viz-bin/VizieR?-source=I/311). Though the Hipparcos catalogue data is largely reliable, it should be and verified (especially proper motion) if the star is a binary.

5. To calculate Earth Orientation Parameters, BCPy uses the gcrs_posvel_from_itrf() function from [PINT](https://github.com/nanograv/PINT). This routine is included with the package install.