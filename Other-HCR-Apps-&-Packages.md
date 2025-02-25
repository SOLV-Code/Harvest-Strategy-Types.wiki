## Salmon-specific Tools

### Pacific Salmon SR Escapement Goal Analyses

*Citation*: Hamazaki, T. 2025. [Shiny app for Pacific salmon escapement goal analyses](https://hamachan.shinyapps.io/Spawner_Recruit_Bayes/)

This app focuses on Bayesian spawner-recruit model fits, but includes an option for forward simulation using the estimated population parameters. For the harvest control rule, users can specify an (1) escapement goal range, (2) whether managers aim for the bottom, middle, or top of the EG range, (3) minimum allowable catch to have a fishery, and (4) maximum capacity of the fishery.





### *SalmonMSE* R Package

*Citation*: Huynh Q (2025). [salmonMSE: Salmonid Management Strategy Evaluation](https://docs.salmonmse.com/). R package version 0.0.0.9000. 

This R package is part of the [OpenMSE](https://openmse.com/) family of R packages. It implements salmon-specific types of operating models (e.g., hatchery releases). Users can specify values for two separate fisheries: (1) fixed harvest rate for pre-terminal fisheries, and (2) fixed harvest rate for terminal fisheries, and also turn a mark-selective fishery on or off.


## Other Species Tools

### MSE Game for East Pacific Ocean Bigeye Tuna

*Citation*: Valero and Punt (2022) [MSE Game for East Pacific Ocean Bigeye Tuna](https://valeromaspez.shinyapps.io/tunamse_epo_eng/)

App developed as an educational tool for teaching aspects of MSE. The app includes 4 types of harvest control rule: (1) constant catch, (2) constant exploitation rate, (3) threshold exploitation rate, where ER increases to a cap, and (4) empirical trend, where users specify a gradual change from the recent trend.



### South Pacific Albacore Tuna (SPAMPLE)

*Citation*: Pacific Community (2023) [SPAMPLE](https://ofp-sam.shinyapps.io/spample/)

App to explore simulation results for 12 alternative harvest control rules. Users can't change any settings, but can interactively explore the results. HCR shapes are complex non-linear multipliers on either catch or effort, responding to changes in the ratio of current biomass over unfished biomass.


### New England Groundfish HCR

*Citation*: 
* Full report: Mazur, M., Cadrin, S., Jesse, J. & Kerr, L. 2021. [Evaluation of Alternative Harvest Control Rules for New England Groundfish.](https://s3.amazonaws.com/nefmc.org/1aii_Summary_HCR_Evaluation_Report.pdf)
* App: Jerelle (2021) [New England Groundfish HCR App](https://jjesse.shinyapps.io/hcr_app/)

App to explore simulation results for groundfish fisheries. Users can't change any settings, but can interactively explore the results. 4 types of HCR were tested: 
(1) Ramped: fishing mortality increases with increasing stock size until it hits a cap
(2) Stepped: fishing mortality switches from a lower fixed rate to a higher fixed rate at some stock size
(3) Probabilistic: fishing mortality decreases with stock size, accounting for uncertain estimates
(4) Ramped with constraint: like (1), but with a constraint on how much fishing mortality can change from one year to the next


## Generic Tools



### Reference Point Calculator

*Citation*:
* Paper: Huynh et al. (2023). [Reference Point Calculator (RPC): A Shiny app for exploration of limit reference points for fisheries management](https://doi.org/10.21105/joss.05418). Journal of Open Source Software, 8(86), 5418. 
* App: Blue Matter Science (2021): [RPC Reference Point Calculator 0.4.2](https://shiny.bluematterscience.com/app/rpc)

This app is a shiny front end for the [OpenMSE](https://openmse.com/) family of R packages, which also includes *SalmonMSY*([above](https://github.com/SOLV-Code/Harvest-Strategy-Types/wiki/Other-HCR-Apps-&-Packages#salmonmse-r-package)). Users can select one of the existing operating models (hake, herring, lobster rockfish, and many more) or generate and load a custom operating model. 

Harvest control rule options are: (1) fixed fishing mortality, (2) fixed catch, (3) or a custom HCR specified with 2 points on a plot of fishing mortality vs. biomass, both expressed as ratios relative to biological reference points (e.g., F/Fmsy vs SSB/SSBmsy).


### Amazing Management Procedures expLoration Engine (AMPLE)

*Citation*: OFP SPC MSE Team. Amazing Management Procedures expLoration Engine. Version 1.0.0 

Suite of 3 apps for exploring a generic HCR (either constant catch or threshold catch) and testing forward projections under alternative productivity assumptions.

* Introduction to HCR ([Vignette](https://cran.r-project.org/web/packages/AMPLE/vignettes/intro_hcr.html),[App](https://ofp-sam.shinyapps.io/AMPLE-intro-hcr/))
* Measuring Performance ([Vignette](https://cran.r-project.org/web/packages/AMPLE/vignettes/measuring_performance.html), [App](https://ofp-sam.shinyapps.io/AMPLE-measuring-performance/))
* Comparing Performance ([Vignette](https://cran.r-project.org/web/packages/AMPLE/vignettes/comparing_performance.html), [App](https://ofp-sam.shinyapps.io/AMPLE-comparing-performance/))
