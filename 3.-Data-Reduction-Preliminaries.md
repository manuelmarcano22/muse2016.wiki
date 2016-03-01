The easiest way to reduced MUSE data is using the official MUSE pipeline. These pipelines are provided by ESO for most instruments and they can be downloaded from (https://www.eso.org/sci/software/pipelines/).
The MUSE pipelines includes a set of dynamic libraries or "recipes" to process the data. This recipes can't be run directly from the commandline, but ESO provides several tools  to do  this:

1. Running [EsoRex](http://www.eso.org/sci/software/cpl/esorex.html) from the command line or in a bash script. 
2. Using [GASGANO](https://www.eso.org/sci/software/gasgano.html) (a GUI-based tool).
3. Using [Reflex](http://www.eso.org/sci/software/reflex/).
4. Using the Python bindings for the Common Pipeline Library [project's github page](https://github.com/olebole/python-cpl). 


The approach taken by me to analyze the data was to write bash shell scripts that makes use of EsoRex to execute the appropriate recipes with the necessary input parameters. 

# EsoRex

EsoRex is the "EsoRex  is  the  ESO  Recipe Execution Tool." It is a tool to be able to  can list, configure and execute CPL-based recipes from the command line. All the details on how to use EsoRex can be found in (http://www.eso.org/sci/software/cpl/esorex.html). 

This is an example use of EsoRex in one of the scripts:

```bash
#Call to esorex
esorex --recipe-config=$RECIPE_CONFIG/$recipe'.rc' $recipe $filesof 
```

This shows us that the syntax is simply:

```
esorex [esorex options] [recipe name] [sof]
```

The esorex options can be set using optional argument, like --foo, or by defining environmental variables. See the section on [configuration files](#configuration-files) to see an example of how to set the options defining variables. 

The last argument, sof, is the so called set-of-frames. This is a simple text file with the absolute path to the input data files that the recipe uses and a tag that indicates the type of file. As done in the user manual I gave the extension *.sof* to my sof files. All the sof can be found in the products folder for each of the observation nights. Since there are simply text files these can be created in any text editor (e.g. vim) before executing each recipe. In my case I automatically generate the require sof for each recipe in the same bash script used to call esorex and execute the recipe. I do this either by including the full path of the required static calibration data or aby adding lines from another text file I created called *cleanmastersof". 
 
## The Clean Master set-of-frames 

THis is a text flie created from the mastersof that was the putut of th epython program seetype.py. mastesof contains all the files in the direcctoty. We wont necesarry use all since foe xample we have to work with the same instrument mode, or we might have dowloaded several set of BIAS and flats. THe idea is to include only a set f each calibration files and all the objects obseragtiins. This all the files to use itn the data reduction. 

# Configuration Files

1. Params
2. esorexrc
3. reciperc


### Params

### esorexrc

### reciperc



# The Bash Script

Now that we have all the require configurations files we can run the script to do the data reduction. Each step and script to do it will be presented in detail in the next pages but the general form of all of them is the following:

**1. Source the parameters.**

This sets the requires enviromental vairbles to run esorex. 

**2. Generate sof**

from clean masters sof, calibration, or product frames in the outpitdir as defined in params. 


**3. Run Recipe**


Runs the recipe with the configuration file found in the path $RECIPE_CONFIG defined in params. 

muse_bias.rc

**4. Productsof**

Writes to product file with the date it was created. 




