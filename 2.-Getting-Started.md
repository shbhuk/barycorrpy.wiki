A sample script (sample_script.py) is included with the package.    

    from __future__ import print_function
    from .barycorrpy import call_BCPy 
    from astropy.time import Time
    import datetime


    JDUTC = Time(2458000,format='jd',scale='utc')

    # Observation of Tau Ceti taken from CTIO on JD 2458000. 
    # Observatory location manually entered. Stellar positional parameters taken from Hipparcos Catalogue
    result  = call_BCPy(JDUTC=JDUTC,hip_id=8102,lat=-30.169283,longi=-70.806789,alt=2241.9,ephemeris='de430')


    # Observation of Tau Ceti taken from CTIO on JD 2458000. Observatory location taken from Astropy list. 
    # Stellar positional parameters taken from Hipparcos Catalogue

    result2  = call_BCPy(JDUTC=JDUTC,hip_id=8102,obsname='CTIO',ephemeris='de430')

    # Observation of Tau Ceti taken from CTIO on JD 2458000,2458010,2458020. 
    # Observatory and stellar parameters entered by user.
    # Use DE405 ephemeris

    ra=26.0213645867
    dec=-15.9395557246  
    obsname=''
    lat=-30.169283
    longi=-70.806789
    alt=2241.9
    epoch = 2451545.0  
    pmra = -1721.05
    pmdec = 854.16 
    px = 273.96 
    rv = 0.0 
    zmeas=0.0
    JDUTC=Time([2458000,2458010,2458020],format='jd',scale='utc')
    ephemeris='https://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/planets/a_old_versions/de405.bsp'

    result3=call_BCPy(JDUTC=JDUTC,ra=ra,dec=dec,obsname=obsname,lat=lat,longi=longi,alt=alt,pmra=pmra,
        pmdec=pmdec,px=px,rv=rv,zmeas=zmeas,epoch=epoch,ephemeris=ephemeris,leap_update=True)
        
    if result3[2]>0:
        print('Check')





To import it, and access the results - 

    from barycorrpy import sample_script  

    print(sample_script.result)     
    print(sample_script.result2)    
    print(sample_script.result3)  


The sample script can be copied and modified according to the observation parameters. The warning message that is output along with the velocity correction should be checked for any warning or error messages.
## Input Parameters

### Stellar Parameters
The code requires the following stellar positional parameters - 
1) RA
2) Dec
3) PMRA
4) PMDec
5) Parallax 
6) Epoch of coordinates

These can be either entered manually by the user, or they can just enter the Hipparcos Catalogue ID and the parameters will be queried from the catalogue. Access to the web is not required for this as the catalogue is installed with the package install (~33MB).

The user can also use [Astroquery](https://astroquery.readthedocs.io/en/latest/) to obtain these.

### Observatory location
For an observatory close to the equator an error in its coordinates of about 100 m corresponds to a time discrepancy of about 0.2 seconds. This is just at the limit of the tolerance required for 1 cm/s. 
Therefore the user can either enter the latitude, longitude and altitude of the observatory, or use the `astropy.coordinates.EarthLocation` routine. However the precision of the Astropy observatory database must be verified by the user. 


### 1 cm/s precision
For 1 cm/s precision in the barycentric velocity, the following precision is needed (these are detailed in [Wright et al. 2014](https://arxiv.org/pdf/1409.4774.pdf)).

1) 0.2 sec in time of observation 
2) Observatory position to ~ 100m
3) 0.2" in stellar position
4) Proper motion to 1 mas/year

