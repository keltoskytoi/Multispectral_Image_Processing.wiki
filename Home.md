                                 Welcome to the Multispectral_Image_Processing wiki!

This wiki shall guide you through the installation process of QGIS (because of GDAL), R, RTools, RStudio and the packages needed for the completion this chapter on a Windows based computer.

**First step:** 
Download and install **QGIS** though the **OSGeo4W network installer** from [here](https://www.qgis.org/en/site/forusers/download). Choose the OSGeo4W installer version according to your Windows version (64 or 32 bit). In the installer select **Desktop Express Install** to install all the programs listed and ticked to get the latest QGIS release with the corresponding **GDAL** version. This may take some time and you will have to tick some boxes to agree to several licences. 
This installation will set automatically the PATH variables for GDAL and thus R is going to use this GDAL version. You will run into problems if you have multiple GDAL versions (possibly from different GI programs) on your computer.

**Second step:** 
First you will install R from the [the official R project website](https://www.r-project.org) for Windows. The code has been written using R version 3.6.3 (Holding the Windstock) but it also runs with the newest (4.X) R. 
On the official R project website you will have to choose a [CRAN mirror](https://cran.r-project.org/mirrors.html), that is a URL to download from. It is strongly suggested to choose a location close to you. Once you've chosen your CRAN mirror you will click on **Download R for Windows** and on the next page you will see **base** and either you can click on it to download R or on "install R for the first time". 

**Third step:**
Additionally you will have to download and install **Rtools** to be able to build R & R packages on Windows and to be able to download and compile R packages from github. You will see this on the CRAN mirror under base. 

**Fourth step:**
Subsequently you will install RStudio Desktop, a graphical user interface to R from the [official RStudio website](https://rstudio.com/products/rstudio/download/) for Windows 10/8/7, which makes it easy to work with R and to create projects. 

Note: it is advisable to keep your R and Rstudio updated!
                   
                    After installing these programs you are finally ready to start working with R!

**Installing the packages for the completion of the chapter**

1. Open RStudio.  

2. Click on the _Project drop-down menu_ in the upper right corner of the GUI and choose **Open Project**. Navigate to where you stored the data for this exercise, and locate the _Multispectral_Image_Processing folder_. Open the **Multispectral_Image_Processing.Rproj** file. Once you load the project-file, a completely empty working space will be visible. 

3. Four windows are visible in the RStudio GUI. The bottom right one displays multiple tabs. The first tab contains the files. Because you opened a project, you are automatically in the project folder and see all the R.files and folders of the project. 
Open the R.files with the subsequent numbers: 00_, 0_, 1_, 2_ and 3_!

4. 













