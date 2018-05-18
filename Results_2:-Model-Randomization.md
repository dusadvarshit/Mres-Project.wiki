`M-files: randomize_EKVX.m, randomize_S.m, randomize_model.m, Export2excel_random.m`

**Goal:** To identify how the construction of metabolic flux graph changes when the genome-scale model features (S and v) are randomized.
**Null Hypothesis:** The MFG algorithm should produce a network graph on randomization which is almost identical in network structure which we observe when we simulate real biological phenomenon.

There were two kinds of randomization which were attempted: Randomization of flux vector after Flux balance analysis and randomization of the stoichiometric matrix before flux balance analysis. 

**Randomization of Flux vector**
The flux balance analysis was applied on all the genome-scale models of NCI-60 cancer cells. FBA provides an optimum solution to flux vector (v) in the response of desired objective function. In physical terms, the value of each element in the vector corresponds to the flux of reaction where row in flux vector is equivalent to column in stoichiometric matrix. 

The entries in flux vector were permuted among themselves such that reactions are now paired with a flux value which is different from what they got after FBA analysis. After this all the reactions were passed through MFG algorithm to develop a network graph and pagerank was applied to identify the importance of each of the reactions. In general, large number of reactions have same pagerank owing to the fact that they have very poor utility in the entire network. We compare the number of reactions which have higher pagerank than this minimum pagerank and compare in the randomized and non-randomized situation. 

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Randomization/Randomization_flux.png)

In the figure above comparison for both aerobic and anaerobic condition has been made. In both the cases "number of important reactions" were computed based on the idea that how many reactions have pagerank higher than the minimum pagerank observed. In both aerobic and anaerobic conditions for all the cell line this value lies between 600-700. However, for each of those cell lines, the number of important reactions was almost half the number (~300). Furthermore, the number of reactions which end up being common are approximately ~50. This confirms both the fact that the dependency of the network is not only dependent on the flux vector but if the vector is arbitrarily chosen and does not accurately reflect the real world properties then the network structure is significantly different then the one with more realistic one. In the figure above each flux vector was only randomized once for each of those cells lines. We wondered if randomizing the same flux would give different results and if some of those results would be very identical to FBA generated flux vector.

For this, we chose a cell line randomly (EKVX) and randomized its flux vector 100 different times. For each of those randomized fluxes, the MFG was constructed and the pagerank was computed. The similar metric of number of important reaction was applied and results are summarized in figure below.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Randomization/EKVX_randomization.png)

As it can be seen that each of those 100 randomizations has a property similar to above figure. For each of those 100 randomizations the number of important reactions ~300 and common reactions ~50. This seems to reiterate the notion that any flux vector will not generate a biologically meaningful network. The flux vector should be an accurate description of reality as suggested by flux balance analysis solutions. 

**Why the number is conserved around 300?** This may perhaps be a statistical nature of how these genome scale models have been constructed. It is worth noting that all the NCI-60 cell lines have same stoichiometric matrix and only differs on the bounds placed on them. This remarkable similarity might be the reason behind this statistical conservation in the results. However, the maths for the same needs to be worked out.

**Randomization of Stoichiometric matrix**
Similar to above, this time the stoichiometric matrix was randomized. We randomized the entries in each of the columns (reactions) such that all reactions are artificially modified and may no longer be representation of biological network. This process was repeated everytime for each of the cell lines and thus ensuring each cell line had their reactions modified in a different fashion than the same reaction in any of the other cell lines. Then the flux balance analysis was conducted similarly and metabolic flux graphs were created. Similar to previous analysis, the number of important reactions in the network were calculated. 

The results are summarized in figure below.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Model%20Randomization/Randomization_S.png)

As it can be seen that the randomizing stoichiometry has disastrous consequences for network. While in non randomized network the number of important reactions ~600-700 in both aerobic and anaerobic conditions, the number of important reactions in randomized versions of the respective cell lines are approximately <50. This shows that metabolic flux graph is dependent on both realistic stoichiometry and flux solutions and will not generate similar results for any matrix and a vector with same number of variables but lacking any biological interpretations.
