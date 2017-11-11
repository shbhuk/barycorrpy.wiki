When converting UTC to TDB ([different time standards explained](http://www.cv.nrao.edu/~rfisher/Ephemerides/times.html#TDB)), we need to correct for the leap second correction.

The leap seconds are announced when the difference between UTC and TAI approaches 1.0 second and is generally published in either January or July. To correct for this, the leap second file is downloaded from [here](http://maia.usno.navy.mil/ser7/tai-utc.dat). Further a log file `leapsec_log.txt` is created to check for how old is the file, and when it needs to be updated.


![Flowchart which shows how the leap second management routine works](https://github.com/shbhuk/barycorrpy/blob/master/barycorrpy/imgs/Leap%20second%20management%20(1).png)

