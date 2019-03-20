# Introduction
To walk you through the full Raman Noodle suite of tools and show the robustness of the tools applied to Raman **and** Infrared spectra we built tools that can take generic, in this case open source Infrared spectra from the NIST WebBook database and perform analysis. 
  * Regarding the use case of experimental data we have included in the repository with an example data set of (open source) experimental Raman spectra data collected from a supercritical water gasification reactor.

The following steps outlines how to go through the tools we've created and how they link together. The user interface for these individual tools is in linked Juypter notebooks that are linked along with the step they are associated with.

# Step 1 - Run 'shoyu'
  * NOTE: shoyu is a cleaver pun on the Raman Noodles theme of our software - (for "show you") - and in case you don't know, shoyu is the Japanese name for soy sauce - [Link to Wikipedia Soy Sauce Page](https://en.wikipedia.org/wiki/Soy_sauce)

The shoyu Juypter notebook is the starting point. It will walk you through (using markdown and inline comments) the set up the environment for using the NIST wrapper and will download IR data and combine component spectra to create a theoretical mixture of components.
### [Link to the shoyu Juypter Notebook](https://github.com/raman-noodles/Raman-noodles/blob/master/examples/shoyu_example.ipynb)

  * If you have your own data (or want to just focus on our experimental Raman spectra data) you can move right to step 2

# Step 2 - Run 'spectrafit'
Now that data has been defined and imported the next step is to [wrangle the data](https://en.wikipedia.org/wiki/Data_wrangling). To do this the following is done: 
1. Import from other data source (example excel for experimental data)
  * [Python notebook for importing spectra that are in a Microsoft Excel format](https://github.com/raman-noodles/Raman-noodles/blob/master/examples/import_excel.ipynb)

2. Unit check - make sure units are the same

2. Baseline subtraction
 * The baseline subtraction method was a polynomial function
 * Future work includes making this tool more robust
 * Experimental data from the supercritical water gasification reactor is already baseline subtracted, as such, this was used for only the NIST IR spectra data

3. Curve fit and parameter description
  * PeakUtils was used for this with a [Cauchy–Lorentz distribution](https://en.wikipedia.org/wiki/Cauchy_distribution) for the example in the Juypter notebook, but can also be easily changed for a [Gaussian distribution](https://en.wikipedia.org/wiki/Normal_distribution) and [Voigt distribution](https://en.wikipedia.org/wiki/Voigt_profile)

These steps are shown in the spectrafit_example juypter notebook. 
### [Link to the spectrafit Juypter Notebook](https://github.com/raman-noodles/Raman-noodles/blob/master/examples/spectrafit_example.ipynb)

# Step 3 - Run 'peakidentiffy'
Now the data has been uniformly formatted and 
