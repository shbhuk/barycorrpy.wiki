This wiki is a brief guide on how to install, run, and troubleshoot barycorrpy (BCPy). BCPy is the Python version of Jason Eastman's IDL code [BaryCorr](http://astroutils.astronomy.ohio-state.edu/exofast/pro/exofast/bary/zbarycorr.pro) based on [Wright & Eastman 2014](https://arxiv.org/pdf/1409.4774.pdf) . BCPy can be used to calculate the barycentric velocity correction for a star with an accuracy of < 1 cm/s . 
To do this, it takes into consideration the following - 

1. Orbital motion of the Earth to determine the position and velocity of the geocenter wrt the Solar System Barycenter (SSB)
2. Rotation of the Earth
3. Precession, Nutation and Polar motion of the Earth, along with **1** and **2.** this is used to calculate the position and velocity of the observatory wrt the SSB.
4. Gravitational Time dilation due to objects of the Solar System -  blueshift due to difference between gravitational potential at infinity and in the Solar System.
5. Special relativistic time dilation due to the observatory's motion 
6. Proper motion and systemic radial velocity of the star 
7. Parallax correction
8. Shapiro delay - extra path length due to light going in and out of Sun's gravitational well.
9. Correct time standards, including the leap second offset between UTC and TAI

Contents : 

- [1. Installation](https://github.com/shbhuk/barycorrpy/wiki/1.-Installation)
- [2. Getting Started](https://github.com/shbhuk/barycorrpy/wiki/2.-Getting-Started)
- [3. Dependencies](https://github.com/shbhuk/barycorrpy/wiki/3.-Dependencies)
- [4. FAQ](https://github.com/shbhuk/barycorrpy/wiki/4.-FAQ)
- [5. Leap Second Management](https://github.com/shbhuk/barycorrpy/wiki/5.-Leap-Second-Management)
- [6. Error Management](https://github.com/shbhuk/barycorrpy/wiki/6.-Error-management)


## Citation 
To cite using this code you can cite this paper - [INSERT]
Guidelines to cite this package can be found [here](https://github.com/AASJournals/Tutorials/blob/master/Repositories/CitingRepositories.md).


