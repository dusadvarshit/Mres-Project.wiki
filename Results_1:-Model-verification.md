This page will contain results from model verification. In particular importance of Lactate verification results.

_`M-files used: Loop_for_graph_and_pagerank.m, Loop_over_cancer_models.m, MFG_cancer.m, PFG_cancer.m, getStochastic.m, pagerank.m, Export2excel.m`_

**Background:** The genome-scale models in use for cancer were developed by Eytan Ruppin's lab (Tel Aviv University) who works on complex network systems. They developed genome scale models of metabolic networks for all 60 cell lines present in NCI-60 cancer cell line panel. However, these cell lines were created using an automated strategy (applying an algorithm, PRIME, which they developed) on previously published Human metabolic model RECON1 and did not pass through a manual model curation step. Model curation is an important step to ensure that simulated results are as close to reality in the range of assumptions they are simulated. But, before that, we have to understand the nuances of their model. Therefore, I attempted to replicate one of their primary result which is also a well known biological phenomenon i.e excessive lactate secretion despite aerobic conditions (Warburg effect). 

Lactate is biologically found in 2 stereoisomeric versions: L-Lactate and D-Lactate. The L and D nomenclature comes from organic chemistry which depends upon the spatial organization of a functional group around chiral carbon and the direction in which they scatter light. They can have different physical properties and thus can alter the way they interact in the metabolic pathway. Biologically, L-Lactate is predominant in humans and also in most cancers. Also, we know that the simulations by Ruppin Lab point to L-lactate because they confirmed their results with experimental evidence. 

However, my original simulation of Flux balance analysis showed quite contrasting results. The result of the distribution of lactate secretion between L and D stereoisomer can be found in the figure below.

![Figure 1](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Lactate%20Verification.png)

As it can be seen that in both aerobic and anaerobic condition the L and D lactate is distributed almost evenly among the cell lines. Even distribution here means nearly half the cell line produces either L-Lactate or D-Lactate exclusively or in very high amount than the other. The validity of this "control" result is very important before we can move to more unknown analysis because the reliability of the Metabolic flux graphs in our project results hinges strongly upon the accuracy of both the stoichiometric matrix and the flux vector predictions. The stoichiometric matrix S is generally constant once set in the model but the flux vector changes as the function of constraints set upon it in the form of lower and upper bounds. 
 ### Bounds ---> Flux vector ----> Metabolic Flux graph ---> Network analysis

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Yizhak%20Optimization.png)
![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Simulate%20Warbug%20supplementary.png)

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Fix%20L%20Lactate.png)


![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Comparison%20with%20Jain.png)