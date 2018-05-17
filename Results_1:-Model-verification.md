This page will contain results from model verification. In particular importance of Lactate verification results.

_`M-files used: Loop_for_graph_and_pagerank.m, Loop_over_cancer_models.m, MFG_cancer.m, PFG_cancer.m, getStochastic.m, pagerank.m, Export2excel.m`_

**Background:** The genome-scale models in use for cancer were developed by Eytan Ruppin's lab (Tel Aviv University) who works on complex network systems. They developed genome-scale models of metabolic networks for all 60 cell lines present in NCI-60 cancer cell line panel. However, these cell lines were created using an automated strategy (applying an algorithm, PRIME, which they developed) on previously published Human metabolic model RECON1 and did not pass through a manual model curation step. Model curation is an important step to ensure that simulated results are as close to reality in the range of assumptions they are simulated. But, before that, we have to understand the nuances of their model. Therefore, I attempted to replicate one of their primary result which is also a well known biological phenomenon i.e excessive lactate secretion despite aerobic conditions (Warburg effect). 

Lactate is biologically found in 2 stereoisomeric versions: L-Lactate and D-Lactate. The L and D nomenclature comes from organic chemistry which depends upon the spatial organization of a functional group around chiral carbon and the direction in which they scatter light. They can have different physical properties and thus can alter the way they interact in the metabolic pathway. Biologically, L-Lactate is predominant in humans and also in most cancers. Also, we know that the simulations by Ruppin Lab point to L-lactate because they confirmed their results with experimental evidence. 

However, my original simulation of Flux balance analysis showed quite contrasting results. The result of the distribution of lactate secretion between L and D stereoisomer can be found in the figure below.

![Figure 1](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Lactate%20Verification.png)

As it can be seen that in both aerobic and anaerobic condition the L and D lactate is distributed almost evenly among the cell lines. Even distribution here means nearly half the cell line produces either L-Lactate or D-Lactate exclusively or in very high amount than the other. The validity of this "control" result is very important before we can move to more unknown analysis because the reliability of the Metabolic flux graphs in our project results hinges strongly upon the accuracy of both the stoichiometric matrix and the flux vector predictions. The stoichiometric matrix S is generally constant once set in the model but the flux vector changes as the function of constraints set upon it in the form of lower and upper bounds. 
 ### Bounds ---> Flux vector ----> Metabolic Flux graph ---> Network analysis

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Yizhak%20Optimization.png)

I consulted the original publication again on more details about their simulation strategy to understand better what their method was. Using the supplementary data provided I inferred the approximate constraints which have been put upon the cancer models to generate those results. The original strategy used by the authors is explained in the figure above and my results on attempting to replicate their simulations.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Simulate%20Warbug%20supplementary.png)

As it can be seen from the above figure that the discrepancy between L-Lactate and D-Lactate cannot be resolved even using these updated conditions. I have detailed possible reasons based on my interpretation of the matter that why these results may have differed

`There are 3 possible reasons for this deviation in the results from our results from the published results.`

`1. An inherent inaccuracy in the model itself. (Possible though means disastrous consequences for us)`

`2. I simulated the media and environment condition inaccurately. (Very possible though either we have to inquire from Ruppin lab the exact constraints they used or identify experimental realistic constraints ourselves).`

`3. The results show only one of the extreme boundary condition of the constrained space and random sampling across will give the same results. `

     `3a> The original published results had their fluxes being averaged over 1000 samplings from the constrained space of solutions.`

    `3b> My results have not been produced after random sampling. It is known that not doing random sampling provides gives inaccurate results. However, I have been yet unable to utilize the sampling function in COBRA toolbox due to some dependency error. Also, the original authors used a different method out of COBRA for all their analysis. Can the results vary because of them we yet do not know?`

I attempted another strategy to find a workaround this issue. Since we know for sure L-Lactate is predominantly present in almost all cancer cells due to Warburg effect. Therefore, I decided to constraint the L-Lactate production itself. The value used for fixing the L-Lactate was estimated using "Flux Variability analysis" where the maximum and minimum possible secretion of Lactate under the maximized biomass production. The results from this simulation are presented below.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Fix%20L%20Lactate.png)

As it can be seen that when L-Lactate is fixed as a constraint then D-Lactate is completely removed from the picture. This can mean that we can perhaps add fixing L-Lactate among our list of environmental constraints on the model to improve its accuracy to the real-world scenario.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Comparison%20with%20Jain.png)

In 2012, a research group from Broad Institute, MIT published a finding in which they measured the metabolic influx and outflux of >100 different metabolites in all the NCI-60 cell lines. However, our results were not aligned with their results as well. This brings forth the question of the "proper conditions" for simulations. Also the unit in which the measured fluxes were reported and the COBRA toolbox deals are different. In these units, a "factor of gram dry weight has to be known". Unfortunately, this is not a universal constant and differ from the cell line. Due to lack of publication grounded in both genome-scale analysis and metabolomics community this factor for NCI-60 cell line is not easily accessible.
