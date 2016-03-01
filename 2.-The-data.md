# Getting the data

## ESO Science Archive Facility (Raw Data)

MUSE data can be download directly from the [ESO Science Archive Facility](http://archive.eso.org/cms.html). Browsing the archive does not require authentication, but to request and download data you have to log in to the [ESO User Portal](http://www.eso.org/UserPortal/). The ESO Archive Query Form can be found [here], but there also exist an specific [MUSE Query Form](http://archive.eso.org/wdb/wdb/eso/muse/form). Here you can access raw data performed with MUSE since 2014. Not that not all data displayed in the query results are publicly available. As stated in the [Data Access Policy website](http://archive.eso.org/cms/eso-data-access-policy.html)
"The Principal Investigators (PIs) of successful proposals for time on ESO telescopes and their delegates have exclusive access to their scientific data for the duration of a proprietary period. Normally this period will expire one year after the data have been made available to the PI in a form that is suitable for scientific analysis." After the proprietary period ends data is publicly available.


## Processed Data

There are also some publicly available processed data from MUSE. These can be download from the [MUSE Science Web Service](http://muse-vlt.eu/science/) in the [data release](http://muse-vlt.eu/science/data-releases/) page. For example, for the globular cluster NGC 6397 you can find a fits containing 14271 spectra (all the spectra from the globular cluster with a signal-to-noise ratio). For more details see [Husser et al. (2016)][@musecluster1] and [Kamann et al. (2016)][@musecluster2].


# Understanding the Data

An example file download from the catalog is *MUSE.2014-07-27T03:31:23.279.fits.fz*. There are a few things to note by looking at the file name. The first thing is the extension *.fz*. 

MUSE raw data download from the online catalog is [tile compressed](http://archive.noao.edu/doc/SDM_fpack_usernotes.html). The extension for a tile compressed fits is *.fz*. It can be unpack with the tool [funpack](https://heasarc.gsfc.nasa.gov/fitsio/fpack/). As stated on the MUSE Pipeline User Manual, there is no need to unpack if the reducing of the data is done calling EsoRex from the command line or a script.  Also there is no problem importing them with *astropy.io.fits* or [ds9](http://ds9.si.edu/site/Home.html). From the [astropy documentation](http://docs.astropy.org/en/stable/io/fits/usage/unfamiliar.html#astropy-io-fits-compressedimagedata) 

>"In Astropy, the header of a compressed image HDU appears to the user like any image header. [...] As with the header, the data of a compressed image HDU appears to the user as standard uncompressed image data." [Astropy Documentation](http://docs.astropy.org/en/stable/io/fits/usage/unfamiliar.html#compressed-image-data). 

The second thing we can try to understand is the name of the file. This is the Dataset ID and it is the name under which that data is store in the ESO Archive. This is a unique identifier consisting of the instrument prefix and a timestamp in the format YYY-MM-DDTHH:MM:SS.sss . In the [header](http://archive.eso.org/hdr?DpId=MUSE.2014-07-27T03:31:23.279) it can be found by looking at the tag *ARCFILE*. 

Now we are ready to open the file an examine its contents. In Python this can be done like:

```python
from astropy.io import fits
file = fits.open('input.fits')
file.info()
```

The last line is to summarize the content of the opened FITS file. If we do that we notice that the raw data consist of 24 FITS extensions with data for each of the individual [Integral Field Units (IFUs)](https://www.eso.org/sci/facilities/paranal/instruments/muse/inst.html), and a primary Header/Data Unit (HDU) containing just keywords. The primary HDU contains more than 700 lines, some keywords being more useful than others in the data reduction process. For my own work I wrote the python srcipt [seetype](https://github.com/manuelmarcano22/muse2016/blob/master/scripts/2014-07-27/executables/seetype.py) that creates what I called a mastersof (sof=set-of-frames). The *mastersof.txt* is just a text file with the full path of all the *.fz* files in a given folders with what I have found to be the most useful keywords. That is: "Observation category", "Observation type", "Instrument mode used" and "Pointing" (if it is am object observation). The file is sorted by observation time and then category. This gives you a quick summary of the data available to process for that night. An example can be found in the folder *products* for one of the observation nights (for example, see the one for night [2014-07-27](https://github.com/manuelmarcano22/muse2016/blob/master/scripts/2014-07-27/products/mastersof.txt)).

In your download data you should have several different kind of calibration and observation data. You can examine this by looking at the tag in the header *HIERARCH ESO DPR TYPE*. For my data an extract of the mastersof.txt with information about the files looked something like this:

>- MUSE.2014-07-26T14:26:30.597.fits.fz BIAS # WFM-NOAO-N Calibrations 2014-07-26T14:26:30.597 10.1 FAST
>- MUSE.2014-07-26T12:49:07.075.fits.fz FLAT # WFM-NOAO-N Calibrations 2014-07-26T12:49:07.074 9.98 SCI1.0
>- MUSE.2014-07-26T14:36:34.398.fits.fz FLAT # WFM-NOAO-N Calibrations 2014-07-26T14:36:34.397 10.13 FAST
>- MUSE.2014-07-26T13:47:23.974.fits.fz ARC # WFM-NOAO-E Calibrations 2014-07-26T13:47:23.973 10.09 SCI1.0
>- MUSE.2014-07-27T22:15:04.793.fits.fz SKYFLAT # WFM-NOAO-N Twilight-N 2014-07-27T22:15:04.792 11.22 SCI1.0
>- MUSE.2014-07-27T00:03:17.512.fits.fz STD # WFM-NOAO-E EG274-E-std 2014-07-27T00:03:17.512 10.82 SCI1.0 16:23:34.5 RA -39:13:47.4 DEC (J2000)
>- MUSE.2014-07-27T01:59:00.480.fits.fz OBJECT # WFM-NOAO-N NGC6397-center-cross 2014-07-27T01:59:00.480 10.77 SCI1.0 17:40:42.0 RA -53:40:27.5 DEC (J2000)

Where the two must useful columns are the first one, the *HIERARCH ESO DPR TYPE*, and the last one, the *HIERARCH ESO DET READ CURNAME*. The first column identifies what type or raw calibration file we have, and the "READ CURNAME" tells us the readout mode used. There are two readout modes: SCI1.0 mode. This one is always used without binning during observation. And FAST readout mode with a 1x4 binning, only used in engineering mode. One have to be careful to only work with the same (or compatible) instrument configuration. 

In this particular case we see that we have 5 types of raw calibration files: BIAS, FLAT, ARC SKYFLAT and STD are raw calibration files. Each instrument has dedicated Quality Control web pages linked from: www.eso.org/qc . 
and the [Data Processing and Quality Control](http://www.eso.org/observing/dfo/quality/MUSE/pipeline/pipe_calib.html) has some information and examples for each of the types of calibration data.  One useful thing to remember is the number of items per set. This will get put create your input files (set-of-frames) for the EsoReX recipes. For example, a set of three arc-lamp frames (one lamp each) repeated 5 times (5x3) is required to create wavelenght solution, and normally 11 input BIAS, and FLAT frames are combined to create the master bias and flat fits. 

In addition to the calibration files that can be download from the ESO Archive, there are some static calibrations files, like bad pixel table and sky lines, that are needed in the process. This is found in the folder where the muse reduction software was installed or it also can be download from the ESO website from the [VLT Instrument Pipelines](http://www.eso.org/sci/software/pipelines/). 

# Data Reduction

Now that we have all the calibration data and the object observations we can begin the data reduction. Each subsequent page of this wiki will try to explain in detail each of the individual steps taken for this. 












# References

Husser T-O, Kamann S, Dreizler S, Wendt M, Wulff N, Bacon R, et al. MUSE crowded field 3D spectroscopy of over 12,000 stars in the globular cluster NGC 6397 - I. The first comprehensive spectroscopic HRD of a globular cluster. ArXiv e-prints [Internet]. 2016 Feb 1 [cited 2016 Feb 23];1602:arXiv:1602.01649. Available from: http://adsabs.harvard.edu/abs/2016arXiv160201649H

Kamann S, Husser T-O, Brinchmann J, Emsellem E, Weilbacher PM, Wisotzki L, et al. MUSE crowded field 3D spectroscopy of over 12,000 stars in the globular cluster NGC 6397 - II. Probing the internal dynamics and the presence of a central black hole. ArXiv e-prints [Internet]. 2016 Feb 1 [cited 2016 Feb 23];1602:arXiv:1602.01643. Available from: http://adsabs.harvard.edu/abs/2016arXiv160201643K





[@musecluster1]: http://dx.doi.org/10.1002/aris.201 "Husser T-O, Kamann S, Dreizler S, Wendt M, Wulff N, Bacon R, et al. MUSE crowded field 3D spectroscopy of over 12,000 stars in the globular cluster NGC 6397 - I. The first comprehensive spectroscopic HRD of a globular cluster. ArXiv e-prints [Internet]. 2016 Feb 1 [cited 2016 Feb 23];1602:arXiv:1602.01649. Available from: http://adsabs.harvard.edu/abs/2016arXiv160201649H"

[@musecluster2]: http://adsabs.harvard.edu/abs/2016arXiv160201643K "Kamann S, Husser T-O, Brinchmann J, Emsellem E, Weilbacher PM, Wisotzki L, et al. MUSE crowded field 3D spectroscopy of over 12,000 stars in the globular cluster NGC 6397 - II. Probing the internal dynamics and the presence of a central black hole. ArXiv e-prints [Internet]. 2016 Feb 1 [cited 2016 Feb 23];1602:arXiv:1602.01643. Available from: http://adsabs.harvard.edu/abs/2016arXiv160201643K"



