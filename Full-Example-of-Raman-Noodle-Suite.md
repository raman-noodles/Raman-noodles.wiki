# Introduction
To walk you through the full Raman Noodle suite of tools and show the robustness of the tools applied to Raman **and** Infrared spectra we built tools that can take generic, in this case open source Infrared spectra from the NIST WebBook database and perform analysis. 
  * Regarding the use case of experimental data we have included in the repository with an example data set of (open source) experimental Raman spectra data collected from a supercritical water gasification reactor - a Juypter notebook example, raw data in Microsoft Excel format, and individual output images can be found in the `Raman-noodles/development` folder [linked here](https://github.com/raman-noodles/Raman-noodles/tree/master/development). In the same folder has been included the _old_ method of baseline subtraction by the group in Matlab script format and formating the file in `Raman-noodles/development/MatlabCode` [linked here](https://github.com/raman-noodles/Raman-noodles/tree/master/development/MatlabCode)


<img width="790" alt="Screen Shot 2019-03-20 at 3 34 29 PM" src="https://user-images.githubusercontent.com/40575244/54723756-e0dd8d80-4b25-11e9-9c35-05df8cb5da83.png">


The following steps outlines how to go through the tools we've created and how they link together. The user interface for these individual tools is in linked Juypter notebooks that are linked along with the step they are associated with.

# Step 1 - Run 'shoyu'
  * NOTE: shoyu is a cleaver pun on the Raman Noodles theme of our software - (for "show you") - and in case you don't know, shoyu is the Japanese name for soy sauce - [Link to Wikipedia Soy Sauce Page](https://en.wikipedia.org/wiki/Soy_sauce)

The shoyu Juypter notebook is the starting point. It will walk you through (using markdown and inline comments) the set up the environment for using the NIST wrapper and will download IR data and combine component spectra to create a theoretical mixture of components.
### [Link to the shoyu Juypter Notebook](https://github.com/raman-noodles/Raman-noodles/blob/master/examples/shoyu_example.ipynb)

  * If you have your own data (or want to just focus on our experimental Raman spectra data) you can move right to step 2

# Step 2 - Run 'spectrafit'
Now that data has been defined and imported the next step is to [wrangle the data](https://en.wikipedia.org/wiki/Data_wrangling). To do this the following is done: 

**1. Import from other data source (example excel for experimental data)**
  * [Python notebook for importing spectra that are in a Microsoft Excel format](https://github.com/raman-noodles/Raman-noodles/blob/master/examples/import_excel.ipynb)

**2. Unit check** - Ensure sure units are the same throughout

**3. Baseline subtraction** - Used PeakUtils built in baseline function to perform polynomial fit baseline subtraction on NIST database spectra.
 * Future work includes making this tool more robust
 * Experimental data from the supercritical water gasification reactor is already baseline subtracted, as such, this was used for only the NIST IR spectra data

An example output to the user for the NIST Water IR spectra can be seen below: 

<img width="454" alt="Screen Shot 2019-03-20 at 3 38 44 PM" src="https://user-images.githubusercontent.com/40575244/54723924-492c6f00-4b26-11e9-9288-576ff415cca8.png">


**4. Curve fit and parameter description** - The LMFit package was utilized to identify 5 descriptors per peak in a mixture’s Raman signal including: location of the peak, peak height, and peak width. As a mixture has more peaks (components from decomposition) the amount of descriptors increases. For examples here was with a [Cauchy–Lorentz distribution](https://en.wikipedia.org/wiki/Cauchy_distribution) for the example in the Juypter notebook, but can also be easily changed for a [Gaussian distribution](https://en.wikipedia.org/wiki/Normal_distribution) and [Voigt distribution](https://en.wikipedia.org/wiki/Voigt_profile)

The Cauchy-Lorentz distribution follows the following equation:
<img width="336" alt="Screen Shot 2019-03-20 at 3 47 52 PM" src="https://user-images.githubusercontent.com/40575244/54724247-8e04d580-4b27-11e9-9c67-d74df7f2d3cc.png">

An example of this used for carbon can be seen below:

<img width="400" alt="Screen Shot 2019-03-20 at 3 58 28 PM" src="https://user-images.githubusercontent.com/40575244/54724744-9fe77800-4b29-11e9-9b6d-d36e922ece7c.png"> 


These steps are shown in the spectrafit_example juypter notebook. 
### [Link to the spectrafit Juypter Notebook](https://github.com/raman-noodles/Raman-noodles/blob/master/examples/spectrafit_example.ipynb)

# Step 3 - Run 'peakidentiffy'
Now the data has been uniformly formatted and 5 identifiers have been defined for each peak in the spectra. The final step is to identify the peaks. This is done currently by using the x-position (wavelength, cm^-1) of literature values for the component, and then comparing to what our `spectrafit` code has determined. Once components in a ‘testing’ dataset mixture are identified the next step is to take a ‘training’ dataset location and share with the user the Euclidean distance between the two datasets. For this software if a peak location is more then ±10 cm-1 from the literature values the confidence that the peak represents the compound is zero. This range was set from experimental considerations.

Below is an image example that is output to the user showing the peak identified in their spectra of CO2, and the literature values of where the peak should be.

### Full mixture spectra
<img width="500" alt="Screen Shot 2019-03-21 at 1 34 16 PM" src="https://user-images.githubusercontent.com/40575244/54783265-2bbadc00-4bde-11e9-9258-1c4da13ace00.png">

### Zoom in of full mixture spectra with peak distance shown
<img width="350" alt="Screen Shot 2019-03-21 at 1 31 18 PM" src="https://user-images.githubusercontent.com/40575244/54783081-b3541b00-4bdd-11e9-9f9b-fefcd0082654.png"> 

### [Link to the peakidentify Juypter Notebook](https://github.com/raman-noodles/Raman-noodles/blob/master/examples/peakidentify_example.ipynb)

# 💥 👏 
Now you are all set to sit at the table and consume all the Raman or Instant Raman (IR) -_pun intended_ - spectra data your heart (or stomach) desires! 🍜 