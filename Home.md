## What is MUSE?

In one line the Multi Unit Spectroscopic Explorer [(MUSE)](https://www.eso.org/sci/facilities/develop/instruments/muse.html) is an instrument in the Very Large Telescope (VLT) of the European Southern Observatory (ESO) that provides integral-field spectroscopy in the visible range. Much more information and useful links about this instrument can be found in the [ESO](https://www.eso.org/sci/facilities/develop/instruments/muse.html) webpage about MUSE. 

### Integral-Field Spectroscopy 

Also in one line as described in this [webpage][@IFSwiki] "Integral field spectrographs (IFS) are instruments that allow you to gather spectra of the sky over a two-dimensional field-of-view." In the case of MUSE the spectra are obtained from a field of view of one Arcminute by arcminute (1' x 1'). This means that you can think of the final product obtained from the observation as a cube, where one of the axis is wavelength. 

IFS is a very powerful technique and the development of MUSE (adaptive optics and extended field of view is still under development) is expected to bring significant contributions to many areas of research in astrophysics.  A list of the publications using MUSE data can be found [here](http://muse-vlt.eu/science/publications/), and an overview of science goals [here](http://muse.univ-lyon1.fr/spip.php?rubrique2). But nothing comes for free in life, the extra dimension in our data brings a lot of useful information but also complexity with it. This also means that a very complicated instrument with a complex optical design is needed to take such data. [This page](https://www.eso.org/sci/facilities/paranal/instruments/muse/inst.html) provides technical details on the instrument.

## The Data

As mentioned above the desired final product is a data cube, and like for any other astronomical observation,  the raw data obtained from the instrument needs to be reduced, and that is the main purpose of this wiki.


### Data Reduction. The painful reason for this wiki

The data reduction was done with the official MUSE pipeline recipes. At the time when this wiki was written the current version was 1.2.1. The MUSE Pipeline team produces an [user manual](ftp://ftp.eso.org/pub/dfs/pipelines/muse/muse-pipeline-manual-1.2.1.pdf), and this is the go-to place for information about how to use the software to reduce the raw data. The most-up to date version of the user manual is currently version 0.8. 

## What is this wiki for and who can benefit from it?

Mainly my future self when he tries to reduce MUSE data again, or tries to remember what I did in 2016. This might be a complement to the manual to anybody also reducing MUSE data and what to learn from my mistakes. 

## The Structure of the wiki

It will go through each individual process of the data reduction process. Explaining in detail the steps I followed to get a final data cube. 




[@IFSwiki]: http://ifs.wikidot.com/what-is-ifs "Integral Field Spectroscopy Wiki [Internet]. [cited 2016 Feb 23]. Available from: http://ifs.wikidot.com/what-is-ifs"