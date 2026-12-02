# SRSCv2.0
This repository accompanies the SRSCv2.0 paper and Zenodo database. It is intended to share how the supplementary material was obtained and provide the code needed to produce the plots in the paper.
This may be especially useful for anyone wishing to plot a Guedel-Benz relation showing the stars in the SRSC.

To run these notebooks you should download the files in the Zenodo. The only files not required are the Stokes I and Stokes V cutouts.

The files here are:
<ul>
    <li>Get_Gaia_Info.ipynb - the jupyter notebook demonstrating how the Gaia DR3, Gaia EDR3, and Gaia DPAC GSPhot information was downloaded and matched to the SRSC</li>
    <li>Get_Xray_info.ipynb - the jupyter notebook demonstrating how the eROSITA and ROSAT information was matched to the SRSC  </li>
  <li>Median_Radio.ipynb - the jupyter notebook showing how the summary of the radio flux densities and luminosities for each source was calculated</li>
  <li>Get_TARS_WISE_ScoCen.ipynb - the jupyter notebook showing how the TARS, WISE, and Sco-Cen matching was done </li>
  <li>Plotting.ipynb - the jupyter notebook showing how the plots in the paper were made</li>
</ul>

All of the notebooks require:
<ul>
  <li>numpy</li>
  <li>pandas</li>
  <li>astropy</li>
  <li>astroquery</li>
  <li>matplotib</li>
  <li>pygdsm</li>
  <li>skymapper</li>  
</ul>

Other required python packages for plotting.ipynb:
<ul>
  <li><a href="https://pypi.org/project/pygdsm/">pygdsm</a></li>
  <li><a href="https://pypi.org/project/skymapper/)">skymapper</a></li>
</ul>

All of the files required to make the plots (Plotting.ipynb) are already available in the Zenodo database. If you download the files, you do not need to run the other notebooks.
