# FE_dilute_nectar_ecophys
Code to complement manuscript entitled "Foraging plasticity and physiological adaptations enable hummingbirds to subsist on dilute nectars"
Authors: Rosalee L. Elting, Anusha Shankar, Catherine Graham, Holger Beck, Alejandro Rico-Guevara* and Donald R. Powers* 
(* denotes co-last authors)

# Code Directory
1_code : folder housing all code to process initial raw data files held in Dryad repository (link)
  0_data_onboarding.Rmd: load data and format across sites
  0_functions.Rmd: Functions to process load cell signals, and correct for drift from load cells, most updated version for this 
  0_lc_drift_functions.Rmd: Functions to truncate files into first and second 30 minute intervals con compare consumption rates
  1_sea_cons_3060min_comp.Rmd: code to run comparisons of Seattle birds (RUHU and ANNA) first and second 30-minute intervals of consumption 
  2_confidence_intervals.Rmd: Code to generate confidence intervals of consumption, and proportion of plants under nectar dilution threshold (and which species most represented)
  2_energy_budget.Rmd: Modeling of active hours at different site nectar concentrations
  2_phylogenetic_peak.Rmd: Test for phylogenetic signal in peak feeding rate and concentration where it occurs
  2_plant_diversity.Rmd: Summary of plant diversity at site and estimates of sampling percentage
  2_summary_tables.Rmd: code to generate summary tables 
  4_activity_nectar_models_Bayes.Rmd: Bayesian modeling of Models 1 and 2 from paper
  4_ms_viz.Rmd: Code to generate manuscript figures
  4_stats.Rmd: statistical tests reported in manuscript
  4_fig_s6_concfinder.Rmd: frequentist version of means used in later Bayesian version
  4_correlated_stats: testing for correlation in hemisphere, body mass, torpor use, migratory status, elevation and ecological role
  mfr_ms_code.Rmd
  4_mfr_phylo.Rmd: alternative phylogentic code with figures
