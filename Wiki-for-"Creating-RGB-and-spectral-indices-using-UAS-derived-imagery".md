                                 Welcome to the Multispectral_Image_Processing wiki!

This wiki shall guide you through the installation process of QGIS (because of GDAL), R, RTools, RStudio and the packages needed for the completion this chapter on a Windows based computer.

1. **Download and install QGIS** though the **OSGeo4W network installer** from [here](https://www.qgis.org/en/site/forusers/download). Choose the OSGeo4W installer version according to your Windows version (64 or 32 bit). In the installer select **Desktop Express Install** to install all the programs listed and ticked to get the latest QGIS release with the corresponding **GDAL** version. This may take some time and you will have to tick some boxes to agree to several licences. 
This installation will set automatically the PATH variables for GDAL and thus R is going to use this GDAL version. You will run into problems if you have multiple GDAL versions (possibly from different GI programs) on your computer.

2. **Install R** from the [the official R project website](https://www.r-project.org) for Windows. It is advisable to download and install the newest R (that would be 4.0.3 (2020-10-10) -- "Bunny-Wunnies Freak Out"). 
On the official R project website you will have to choose a [CRAN mirror](https://cran.r-project.org/mirrors.html), that is a URL to download from. It is strongly suggested to choose a location close to you. Once you've chosen your CRAN mirror you will click on **Download R for Windows** and on the next page you will see **base** and either you can click on it to download R or on "install R for the first time". 

3. Additionally you will have to download and install **Rtools** to be able to build R & R packages on Windows and to be able to download and compile R packages from github. You will see this on the CRAN mirror in the list below base. 

4. Subsequently you will **install RStudio Desktop**, a graphical user interface to R from the [official RStudio website](https://rstudio.com/products/rstudio/download/) for Windows 10/8/7, which makes it easy to work with R and to create projects. 

Note: it is advisable to keep your R and Rstudio updated!
                   
                    After installing these programs you are ready to start setting up your R & RStudio!

**Setting up R and RStudio**

1. Open RStudio.  

2. Click on the Project drop-down menu in the upper right corner of the GUI (**Project > Open Project**) and navigate to where you stored the data for this exercise, and locate the _Multispectral_Image_Processing folder_. Open the **Multispectral_Image_Processing.Rproj** file. Once you load the project-file, a completely empty working space will be visible. 

3. Four windows are visible in the RStudio GUI. The bottom right one displays multiple tabs. The first tab contains the files. Because you opened a project, you are automatically in the project folder and see all the R.files and folders of the project. 
Open the R.files with the subsequent numbers: 00_, 0_, 1_, 2_ and 3_!

4. You will start with the R.file 00_install_packages.R and install the packages needed for the project.

a. Let's start with installing the **devtools** package which is one of the most important packages as it helps to install the packages 
   that are in the developmental phase. Installing the devtools package can take some time, gives that your are has only base-packages. 
      
   `install.packages("devtools")`

To execute a command highlight line 4 with the cursor of you mouse and click either **Run** (in right upper corner of the left upper window) or put the cursor the the beginning of the line and click **ctrl + Enter**. 
Alternatively you can always install packages by clicking the drop-down menu **Tools  > Install Packages**, but by putting it in code 
you make if reproducible for future execution and others to reproduce your workflow on any other computer.

b. Install the packages **raster**, **rgdal**, **gdalUtils**, **mapview**, **sp**, **spData**, **sf**, **tools**, **RStoolbox**, 
   **rgeos**, **lattice**, **ggplot2**, **RColorBrewer**, **signal** and **rootSolve**
   
   `install.packages(c("raster", "rgdal", "gdalUtils", "mapview", "sp", "spData", "sf", "tools", "RStoolbox", "rgeos", "lattice", 
    "ggplot2", "RColorBrewer", "signal", "rootSolve"))` 

This can also take some time.

c. Now install with devtools the packages link2GI and uavRst form github (if not available on CRAN)!

  `devtools::install_github("r-spatial/link2GI", ref = "master", dependencies = TRUE, force = TRUE)`

  `devtools::install_github("gisma/uavRst", ref = "master", dependencies = TRUE, force= TRUE)`

d. In case there is a problem with the installation of uavRst from Github, please install the following packages from the archive: 

   `devtools::install_url('http://cran.r-project.org/src/contrib/Archive/spatial.tools/spatial.tools_1.6.2.tar.gz')`

   `devtools::install_url('http://cran.r-project.org/src/contrib/Archive/velox/velox_0.2.0.tar.gz')`

If you have further problems installing uavRst, read the error messages carefully and follow the advice (install other missing packages e.g)
and/or consult the Github page of uavRst.

e. If the package **glcm** would not be avialable on CRAN you can install it from github! Before doing so, please check in the bottom right 
   window in thew Packages tab is you have **glcm** already installed.

   `devtools::install_github("azvoleff/glcm")`

Anyways if R is complaining at any given time that a package is missing, you can install packages by typing in the console `install.packages()` or by clicking the drop-down menu **Tools  > Install Packages** as mentioned above. 

                     Now, you can finally prepare R & RStudio for the exercises of this chapter!

**Setting up the working environment for the chapter**

As already stated in the .Rmd of this repository, the Rfiles build up on each other. But, after the installation of the R packages you will only actively use 3 of the R.files. 
It was also mentioned, that the Rfile **0_library_n_prep.R** does not need to be executed, but it is very important for the whole project because it contains a list of all packages which have to be loaded in R at the beginning of each project. Additionally this script installs packages which might be missing. Also it is tested in this script if you have a valid GDAL installation (which you should have by having installed QGIS at the beginnig). 

The Rfile you will be executing each time you will open this R project is **1_set_up_working_envrnmnt.R**, which script as described in the **Readme** cleans the memory of R, reads the library (0_library_n_prep.R) and creates and sets a folder structure on your computer. 

Executing this script for the first time it sets a folder structure for this project on your computer. Thus, you will have to change the path of the projRootDir to where you placed the directory of this chapter. 

`projRootDir <- "D:/Multispectral_Image_Processing/"` 
"**your_path_on_the_computer**/Multipsectral_Image_Processing"

The directory of this chapter contains the folders Metashape_raw data, RGB_raw and Spect_raw. All the other folders will be set by executing this script for the first time. 

`paths<-link2GI::initProj(projRootDir = projRootDir,`

                        `projFolders = c("RGB_raw/", "Spect_raw/", 
                                         "RGB_corr/", "Spect_corr/",
                                         "RGB_crp/", "Spect_crp/",
                                         "indices_RGB/", "indices_spect/") ,
                         global = TRUE,
                         path_prefix = "path_")`

When executing this script the subsequent times it merely sets the previously created folder structure in the R project, because when you close and reopen RStudio, it's memory can save the environment settings (you will be asked if you want to save you workspace image) but they are not active. It is anyways better to start with a session with a clean global environment. This is why it is the easiest to run `rm(list=ls())` each time before you close and then run the **1_set_up_envrnmnt.R** setup script each time you open RStudio.

