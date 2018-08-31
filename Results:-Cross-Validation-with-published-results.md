Since our network graph constructions depend heavily upon flux balance solutions, we felt it was wise to examine the range of constraints under which the models will reflect known cancer behavior. For this end, we revisited the published study which used the same set of NCI-60 GEMs to confirm the Warburg effect and its role in metastasis.
Warburg effect, in the context of NCI-60 models, was defined as follows:

`“In the presence of sufficient (but not infinite oxygen) with the objective of biomass maximization the minimum amount of Lactate secretion from cancer models will be greater than 0.”`

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/BT-549%20Min%20Lactate%20production%20curve.jpg)

From the results discussed in the previous section, it was evident that an important constraint for observing L-Lactate secretion was limiting the D-Lactate secretion. Yizhak et al, in their work with these models, characterized >1000 different conditions with biomass maximization as an objective where they recorded different level of lactate secretion for each cell line. However, they did not provide the exact details of their simulations and provided a general result which prompted us to verify this phenomenon in a narrow “constraints of our interest”.  

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/All%20Cellines%20oxygen%20threshold_1.jpg)

From the previous study, we could conclude that D-glucose uptake of 5 mmol/gDw-hr and glutamine uptake of 1 mmol/gDw-hr should be able to produce Lactate in sufficient but not infinite oxygen.
Here, we try to infer what would constitute as infinite oxygen for each cell line. The results can be summarized by the above figures:

In the above 2 figures, it can be observed very well that different cell lines have a different threshold for observing the “compulsion” of the Warburg effect. This also acts as another level of a check for genome-scale models and their correspondence with known phenotypes as a function of their environmental constraints.

There was another level of check done to identify the utility of the NCI-60 genome-scale models with respect to real phenotype.

Known cancer metabolic drugs were simulated on the genome-scale models. These metabolic drugs are known to inhibit enzymatic reactions by either mimicking the structural properties of known metabolites or by inactivating the enzymes. By blocking these specific reactions they hurt the biomass growth of the cell lines and thus mimic the effect of the death of tumor cells. 14 different drugs were simulated on all 60 cancer cell lines. 13 out of 14 are known and approved cancer cell drugs which are lethal to tumors. The additional drug allopurinol is provided as a supplement during chemotherapy but does not hurt the tumor cells itself. The control condition was no drug simulation where none of the enzymes in the model was inactivated. All drugs except pentostatin behave according to the expected behavior and inhibit severely the biomass reaction which is a proxy for the growth rate of cells.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/Cancer%20Drug%20Simulations.png)

By being able to simulate growth inhibitory effect of known metabolic drugs, the validity of the model was confirmed once again. All 60 cell lines were simulated but for the sake of brevity only 6 cell lines have been represented.