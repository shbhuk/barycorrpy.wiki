When converting UTC to TDB ([different time standards explained](http://www.cv.nrao.edu/~rfisher/Ephemerides/times.html#TDB)), we need to correct for the leap second correction.   
We do not use Astropy for this correction due to the lack of an efficient mechanism to update the files when a new leap second is announced. Leap seconds are hard coded into Astropy's ERFA routines, and thus to update for a new leap second the user would have to update Astropy and re-compile it.   
In this routine `utc_tdb.py`, we incorporate this is a stand alone file which is checked every time the code is run. 

The leap seconds are announced when the difference between UTC and TAI approaches 1.0 second and is generally published in either January or July. To correct for this, the leap second file is downloaded from [here](http://maia.usno.navy.mil/ser7/tai-utc.dat). Further a log file `leapsec_log.txt` is created to check for how old is the file, and when it needs to be updated.


![Flowchart which shows how the leap second management routine works](https://github.com/shbhuk/barycorrpy/blob/master/barycorrpy/imgs/Leap%20second%20management%20(1).png)

