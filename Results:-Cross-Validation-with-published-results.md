### # **Comparison: Experimental growth rates and response to drug treatment.**

To further distinguish between Nam and PRIME models, they were tested for two known properties of cancer. First, the biomass reaction flux was compared with an experimentally measured growth rate of cancer cell lines. Then, Spearman’s rank correlation was used to gauge the accuracy of predictions. The values of growth rate for NCI-60 were taken from NCI-60 database. For tissue, specific cancers growth rate, all the NCI-60 cell lines belonging to that tissue were averaged and compared with predictions from Nam models. The figure 9 (a & b) shows the results. While PRIME models show high correlation (0.69) with known experimental values the Nam models have a poor correlation (-0.9) with them.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Background/Biomass%20growth%20comparison.png)

In second check the effect of known cancer metabolic drugs was simulated on the GEMs by checking their impact on cancer growth. By blocking specific reactions these drugs should hurt the biomass growth of the cell lines and thus mimic the effect of the death of tumor cells. 14 different drugs were simulated on all cell lines in both groups of models (Figure 10(a)). 13 out of 14 are known and approved cancer cell drugs which are lethal to tumors. The additional drug allopurinol is provided as a supplement during chemotherapy but does not hurt the tumor cells itself. The control condition was no drug simulation where none of the enzymes in the model was inactivated. All drugs except pentostatin behave according to the expected behavior for PRIME models and inhibit severely the biomass reaction which is a proxy for a growth rate of cells. 

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Background/Cancer%20Drug%20Simulation_2.png)

For Nam models, only Pemetrexed and Mercaptopurine made any effect on biomass growth (Figure 10(b)). However, the results from both the analysis do not critically categorize either group of models as “good” or “bad” but judge them for their reliability to predict correct results without needing further constraining of the models. The Nam models may well provide valid results if constrained with biologically relevant flux bounds. However, this is outside of both the requirements as well as the scope of this study and have not been investigated further. All the further analysis was done with PRIME models.

**### Simulating the Warburg effect**
Till now, we studied GEMs for their topological properties and ability to correctly simulate biomass objective function. However, the needs of this study required to access an accurate steady-state flux distribution of all the other reactions as well. PRIME models have been verified to predict flux distributions which concord well with experimental values. Nonetheless, to ensure that all future flux distribution used in this study are generated under appropriate constraints we studied them to replicate the Warburg effect, in context of NCI-60 models, which was defined in original publications by Yizhak et al., (2014b) as follows:

_“In the presence of sufficient (but not infinite oxygen) with the objective of biomass maximization the minimum amount of Lactate secretion from cancer models will be greater than 0.”_

As a test case, we optimized all the PRIME models for maximum biomass and a steady state flux distribution was obtained. These models were then checked for their Lactate flux. Biologically, Lactate occurs as both D and L stereoisomers. But, L-Lactate is predominant in humans and D-Lactate occurs in sparing amounts (Kang, Lee & Kang, 2006). However, the flux distribution obtained post-FBA was analyzed. Almost half the cell lines showed a strong preference towards D-Lactate (blue bars) instead of L-Lactate (orange bars) in Figure 11(a). 

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Verification/Fix%20L%20Lactate.png)

Biologically, glucose can be metabolized into D-Lactate, but the regulatory control restricts the expression of enzymes (except for exceptional situations) and prevents its synthesis (Kang, Lee & Kang, 2006). However, GEMs lack this information and provide the best solution depending upon flux constraints. Therefore, if D-Lactate production was restricted in the models as a proxy for transcription control it should boost the L-Lactate production. This hypothesis was checked by restricting the D-Lactate flux to a very small value (0.005 mmol•gDw-1•hr-1) and models were again optimized for maximum biomass growth. In this case, all the cell lines showed a boost in L-Lactate production (Figure 11(b)).

After the discrepancy between D-Lactate and L-Lactate was solved, we tested the models for their sensitivity to oxygen (after fixing D-Lactate flux to 0.005 mmol•gDw-1•hr-1) with respect to capturing Warburg effect. 

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Background/BT-549%20Min%20Lactate%20production%20curve.jpg)

According to Yizhak et al, (2014a), an infinite amount of oxygen uptake will derail the observation of Lactate production in some of the flux solutions. Therefore, the threshold level of oxygen uptake below which the corresponding model will always secrete L-Lactate was identified. This was done by decreasing the amount of oxygen in steps from a very high value until the minimum amount of L-Lactate production (estimated using flux variability analysis) becomes positive. Apart from D-lactate secretion, glucose, and glutamine uptake were fixed to -5 mmol•gDw-1•hr-1 and -1 mmol•gDw-1•hr-1 respectively. These values were determined based on the published results of Yizhak et al, (2014a). There they claimed that most cell line models agree with Warburg effect under these constraints. The results for this analysis are shown in Fig 12 and 13. Figure 12 display the sensitivity analysis of minimum L-Lactate production with a change in oxygen in cell line BT-549. BT-549 produces no L-Lactate above oxygen uptake of -6 mmol•gDw-1•hr-1 Figure 13 shows the threshold level of oxygen for each of the cell line below which they guarantee the production of L-Lactate.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Background/All%20Cellines%20oxygen%20threshold_1.jpg)


