“batmanOptions.txt” is a copy of the batman options from input.

“metabolitesList.csv” is a copy of the targeted metabolites from input.

“metabolitesListUsed.txt” is a copy of the targeted metabolite names which have multiplets in/near the ppm region specified in batmanOptions.txt and used in the fitting.

“multi_data.dat” is a copy of input “multi_data_user.csv” with extra information about the position of the listed metabolites, without the title line of “multi_data_user.csv”.

“MultipletsPpmShifts.txt” is an {_M_ x _n_} table containing the posterior means of multiplets ppm shift for _M_ multiplets as its rows. M is the sum of all multiplets in the fitted metabolites and n is the number of spectra analyzed.

“NMRdata.txt” is a copy of input NMR raw data.

“RelCon.txt” includes the means of relative concentrations for the processed spectra of targeted metabolites.

“RelConCreInt.txt” is the 95% credible intervals (2.5% and 97.5%) of the means of relative concentrations for the processed spectra of targeted metabolites.

“spectraTitle.txt” contains the title line of “multi_data_user.csv”.


“beta_i_rr_0.txt” keeps the estimated posterior mean of relative concentrations for the targeted metabolites of spectrum i.

“beta_sam_i_rr_0.txt” is a matrix {m x s} with each row containing the s posterior samples of the relative concentrations for one fitted metabolite of spectrum i. m is the total number of targeted metabolites. 

“delta_draw_mean_i.txt” is the posterior mean of targeted multiplets ppm shift from the pre-set ppm position value in “multi_data_user.csv” of spectrum i.

“delta_sam_i.txt” is a matrix {s x M} containing the posterior samples of M multiplets ppm shift. Every column corresponds the shift posterior samples of one multiplet for spectrum i. M is the sum of all multiplets in the targeted metabolites.

“L_i.txt” is a matrix {t x M} with each column as the template of one targeted metabolite for spectrum i before fitting. t is the number of data points in each spectrum.

“Lambda_sam_i_rr_0.txt” contains s posterior samples of  (a scalar global precision parameter) for spectrum i.

“metaFit_sam_i_rr_0.txt” contains a matrix {t x s} with s posterior samples of total metabolites fit during MCMC iterations in its columns for spectrum i, and t is the number of data points in each spectrum.

"metaIndFit_sam_i_rr_0.txt" is a matrix {t x {m x s} } containing s posterior samples of m individual metabolites fit in its columns for spectrum i, t is the number of data points in each spectrum. Every m columns are the m individual  metabolite fit samples for one posterior sample.

"metaTemp_i_rr_0.txt" is a matrix {t x m} containing the posterior means of m fitted metabolite templates in its columns (down sampled) after burn in for spectra i. t is the number of data points in each spectrum.

"metaTempHR_i_rr_0.txt" is a matrix {t x m} containing the posterior means of m fitted metabolite templates in its columns (without down sample) after burn in for spectra i. t is the number of data points (without down sample) in each spectrum.

"NMRdata_mod_i_.txt" is a matrix {t x 2} containing the input spectrum i in its original resolution. The first column is ppm value, and the second column is the ith spectrum intensity.

"specFit_i_rr_0.txt" is A matrix {t x 5} of BATMAN fit results with five columns as:
      [ppm;Originalspectrum;Metabolitesf it;Waveletfit;Overallsum] 
  of spectrum i.

"specFitHR_i_rr_0.txt" is a column vector {t x 1} of metabolite fit result in the original resolution for spectrum i. t is the number of data points (without down sample) in each spectrum.

"theta_sam_i_rr_0.txt" is a matrix {t x s} containing s samples of wavelet fit during MCMC iterations in its columns for spectrum i.

"specFit_i_to_j_.pdf" are the series of PDF files containing the plot of results of fitting. 2 fitting plots are in one file.