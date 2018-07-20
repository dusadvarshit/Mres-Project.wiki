MFG is a novel graph development algorithm to analyze metabolic networks on a genome scale. 
All units for constraints and fluxes in genome-scale models are in mmol/gDw-hr. The characterization was done in 5 different conditions:

•	Standard: D-Glucose: -5, L-Glutamine: -1, D-Lactate release: 0.05

•	noDLactate Constraint: D-Glucose: -5, L-Glutamine: -1

•	Methotrexate: Standard + Dihydrofolate reductase knockout

•	SDH Knockout: Standard + Succinate Dehydrogenase knockout.

•	FH Knockout: Standard + Fumarate Hydratase knockout.

•	Experimentally measured fluxes as constraints: Explained below

Jain et al, 201258 did an exhaustive study where they measured the metabolic uptake and secretion fluxes for >200 metabolites for all the cell lines in the NCI-60 panel. They provided the real values of exchange fluxes which could be directly plugged as the constraints for computing fluxes via FBA. 
Only 3 metabolites were used as the constraints. The reason for it was that they were key reactions (glucose uptake, glutamine uptake, lactate secretion) and effectively limits the flux over other reactions. Also, these fluxes are one of the most readily available fluxes during any metabolite study. 

The flux for cancer cell lines is measured in fmol/cell/hr but the genome-scale models are prepared with the unit of mmol/gDW/hr. Nilsson and Nielson, 201737 has suggested a conversion factor which is used to convert experimental measurements to GEM supported units. The conversion factor is averaged over for all cell lines.
After the development of the graph, all the nodes were ranked using pagerank algorithm to identify their relative importance in the network. Thereafter, various properties of reaction nodes were characterized as a function of their flux, and pagerank.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/BT-549%20Common%20nodes%20in%20conditions.jpg)

The figure above shows that in different conditions there is an asymmetry between which reactions are considered as important. For each condition, sets of top 10, 50 and 100 reactions based upon pagerank were identified. Thereafter, 3 common sets corresponding to top 10, 50 and 100 reactions were created. The elements in each common set were as follows:

Top 10: Intersection of top 10 nodes in all 5 conditions 
Top 50: Intersection of top 50 nodes in all 5 conditions 
Top 100: Intersection of top 100 nodes in all 5 conditions 
The results imply that only 3 reactions showed up as common in the top 10 across all 5 conditions, 27 for top 50 and 56 for top 100. This means that MFG can extract features which are context dependent. 

**Flux vs Pagerank dependency **

MFG is a directional, and weighted graph. The weights are derived from the sharing of metabolites between 2 reactions which are determined by the fluxes. Therefore, the weights are proportional upon fluxes. The pagerank is further dependent upon the weights and degree of each node. Thus, calculation of pagerank always has a positive contribution from the flux through the reaction. Therefore, it is worthwhile to identify what is the level of dependency of pagerank upon flux.
Pearson correlation test was done between the absolute fluxes and the pagerank of each node and the correlation coefficient was calculated for each condition.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/Flux_vs_pagerank.jpg)

In all the five simulation conditions and real data integration, the pagerank vs flux plot shows the same characteristic and displays very similar value in a narrow range of Pearson correlation coefficient (~0.72-0.77). The high value of the Pearson coefficient recommends that there is a strong linear dependency of flux with pagerank. However, the dependency is not perfect and pagerank estimation can provide additional complementary information about the network which flux alone will fail to capture. The figure displayed above belongs to only one cell line (BT-549) which is used as a representative for the NCI-60 panel. 

The results are highly similar for all the 60 cell lines in the NCI-60 panel.
A box plot of the R2 (Pearson correlation coefficient) has been generated to present the results when compiled over all the 60 cell lines in the NCI-60 panel. Overall, the 6 box plots can be divided into 3 pairs such as: {Standard & NoDLactate constraint}, {SDH knockout and FH knockout} and {Methotrexate and Real Data}.
The methotrexate induced simulation (dihydrofolate reductase knockout) and the real data integration seems to have a weaker correlation and wider spread on average with respect to other 4 conditions.  

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/boxplot_Flux_vs_pagerank.jpg)

**Pagerank percentile comparison**

The absolute value of pagerank is difficult to compare across conditions as it is impacted by a number of reactions which are active in that condition. Therefore, a more meaningful way to compare reactions across conditions is to correlate the percentile of each reaction based upon their pagerank score. This helps to identify if in 2 conditions there has been a change in the relative importance of the reaction.

Most reactions have zero flux when estimated from flux balance simulations. These zero flux reactions end up being isolated nodes in metabolic flux graphs. All the isolated nodes have equal pagerank which is also the minimum pagerank among all the reactions. On average, less than 10% of the total number of nodes have non zero flux or at least 1 edge. This means that during percentile calculation of pagerank, the minimum pagerank dominates the percentile calculations and all the “important” reactions end up in the top 1 percentile. This, in turn, makes their usefulness rather limited. Therefore, before pagerank calculation, all the zero flux reactions were removed and then percentile was calculated for the rest of the reactions based on their percentile.

Thereafter, the percentile based comparison was carried out between 5 conditions with the standard condition as the reference. However, the comparison is impossible for reactions which are not common to a smaller subset of important reactions in different conditions. Therefore, only the common reactions belonging to standard and the other conditions were compared. The figure 16 below shows the comparison.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/Pagerank_percentile_comparison.jpg)

While most of the reactions’ percentile are almost similar but then there are certain outliers. These outliers are the key point of interest as they are conserved nodes between the two reactions but are ranked differently in two conditions. The correlation between pagerank in 2 conditions is computed by the Pearson correlation test and is parametrized by Pearson coefficient (R2 in each subplot of figures).

In figure 17 below, the results are compiled over all the 60 cell lines in all the 5 conditions with respect to standard and presented in a box plot.

From the figure 17, it is obvious that methotrexate induced DHFR knockout causes heavier disruptions in the cell lines and has the widest spread amongst all conditions.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/-boxplot_pagerank_percentile.jpg)

**Subsystem level Comparisons**

In the previous section, the reaction nodes were studied based upon their individual flux and pagerank characteristics. Though reaction level analysis resolves information about the network in finer details, it is difficult to infer meaningful knowledge from the same. A more useful classification is of reactions is to annotate them with their respective pathways or subsystems. Subsystem level analysis can be easily connected to broader metabolic properties of cancer like biosynthesis, energy production, and metastasis. 

Here, the cell line BT-549 is evaluated at the subsystem level by 2 different criteria: 
(a) **Activation of subsystem:** For a subsystem, the ratio of the number of reactions having non zero flux to the total number of reactions in the subsystem is called its activation level.
(b) **Cumulative pagerank of subsystem:** The net sum of pagerank of reactions belonging to a subsystem. Only reactions having non zero flux was considered to avoid double counting of the same reaction.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/Subsystem_activation_all.png)

In figure 18 above, it is obvious that numerous pathways suffer complete shutdown in case of methotrexate-induced Dihydrofolate reductase (DHFR) knockout when compared to standard conditions. This is reasonable given the knowledge that DHFR inhibition effectively constraints the cancer biomass reaction to 0 i.e. killing it. As a metabolic intertwined process, the biomass production cannot be zero unless the reactions and by extension the subsystems to which they belong have zero flux or activity. Only the subsystems which undergo a change ≥ 05% have been annotated. The annotation is done in the numerical format where each number represents a subsystem. The numbers are also the cardinal ranking of subsystems based upon alphabetical order such that ‘Alanine and Aspartate metabolism’ has number 2 and ‘Vitamin D’ has number 98. The ambiguity for 1: Undefined and 99: beta alanine happens due to Matlab interpretation of characters. Undefined was simply ‘ ‘ or blank and thus was assigned the first rank in alphabetical ordering. ‘beta-Alanine metabolism’ was the only one beginning with a small case instead of the capital case which led to its assignment to the last rank in alphabetical ordering. The exact dictionary of cardinality and subsystem names is provided in Table 2 below.

The other 2 subplots on the right represent substrate activation comparison between Succinate Dehydrogenase knockout vs Fumarate Hydratase knockout (top) and Standard vs Real data (Bottom). It can be observed that at the subsystem level both the comparative cases are quite similar. For the rare subsystems like {33, 27} & {88, 91} (Fig top-right) where one pathway is only active in one condition, those subsystems have activity ≤ 20%. These subsystems may have been active because the reactions involve a metabolite which is perhaps connected to other more active pathways and do not tell much about the metabolic property of cells in the given condition.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/Subsystem_pagerank_all.png)

A second characterization was done evaluating cumulative pagerank at a subsystem level. The larger plot on the left in figure 19 is the comparison for cell line BT-549 in standard and DHFR knockout simulation. The annotated values are chosen because they had an absolute difference in values ≥ 0.002 between 2 conditions. The values are congested towards the lower range and in general, have fewer differences in two conditions with respect to the activity of subsystems. The similar behavior can be observed for SDH vs FH knockouts and standard vs real data.

It can be inferred that pagerank analysis provides more useful information compared to flux at reaction level but the activity of subsystems based on flux tends to capitulate more useful behavior at subsystems level.