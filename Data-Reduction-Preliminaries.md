The easiest way to reduced MUSE data is using the official MUSE pipeline. The "muse reduction kit" comes with individual "recipes" to process the data. These pipelines are provided by ESO for most instruments and they can be downloaded from (https://www.eso.org/sci/software/pipelines/). There are different ways to run the recipes:

1. Running [EsoRex](http://www.eso.org/sci/software/cpl/esorex.html) from the command line or in a bash script. 
2. Using [GASGANO](https://www.eso.org/sci/software/gasgano.html).
3. Using [Reflex](http://www.eso.org/sci/software/reflex/).
4. Using the Python bindings for the Common Pipeline Library [project's github page](https://github.com/olebole/python-cpl). 


The approach taken by me to analyze the data was to write bash shell scripts that makes use of EsoRex to execute the appropriate recipes with the necessary input parameters. 

# EsoRex


## 

## Clean Master set-of-frames 

# Configuration Files

1. Params
2. esorexrc
3. reciperc


# The Bash Scripts

source the parameters  , Generate sof from clean or calibration, run the with confguration file and writes the product to the productssof. 


