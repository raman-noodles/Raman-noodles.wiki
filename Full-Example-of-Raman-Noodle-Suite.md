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
1. X

2. Y 

This is outlined in steps in the spectrafit_example juypter notebook. 
### [LInk to the spectrafit Juypter Notebook](https://github.com/raman-noodles/Raman-noodles/blob/master/examples/spectrafit_example.ipynb)