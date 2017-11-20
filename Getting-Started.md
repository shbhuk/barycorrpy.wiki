A sample script (sample_script.py) is included with the package.    

To import it - 

`import sample_script from barycorrpy  `   

To access the results -    
`print(sample_script.result)   `  
`print(sample_script.result2)  `  
`print(sample_script.result3)  `  


The sample script can be copied and modified according to the observation parameters. The warning message that is output along with the velocity correction should be checked for any warning or error messages.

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





