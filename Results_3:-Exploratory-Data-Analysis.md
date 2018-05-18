`M-files: Check_PFG_similarity.m, flux_pagerank_comparison.m, PFG_cancer.m, Loop_for_PFG_and_pagerank.m`

**Probabilistic Flux graph analysis:**
It was worth noting if the probabilistic flux graph analysis can provide any additional insights into the metabolic properties of the graph. As we suspected from visual inspection that perhaps the stoichiometric matrix developed in all the NCI-60 cell lines are perhaps same. Therefore, we decided to construct probabilistic flux graph for each of the cell lines and compare against each other. The results are represented in the figure below.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/PFG%20similarity.png)

As it can be seen, the probabilistic flux graph for each of the cell line is identical with remaining 59 cell lines. This implies that all the cell lines have same probabilistic flux graph which in turn implicates that all the cell lines have same stoichiometric matrices. This, in turn, put an end to further inquiry on PFG as we know that it is PFG is static and does not change depending on flux vector and if it is same for all cell lines then it provides no value in distinguishing one cancer from another.

**Pagerank Percentile Comparison**
Pagerank is being used as the centrality measure to have a normalized comparison for the importance of reaction nodes both within the graph and across different graphs. Pagerank can further be categorized by percentile to develop an even better metric of universal comparison. By sensing the change in the percentile of pagerank one can evaluate how the importance of a particular reaction has changed. 

In the figure below the comparison in the change of percentile of pageranks of "important reactions" between the aerobic and anaerobic condition of cell line BT-549 (breast cancer) has been made. The "important reactions" are defined as the same way from model randomization results i.e. the reactions having PageRank higher than minimum PageRank.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/Pagerank%20Percentile%20comparison.png)

It can be observed in the figure that a large number of reactions have same pagerank percentile in both aerobic and anerobic conditions but there are numerous other reactions where the pagerank is starkly different in both the situations. 



![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/Pagerank%20percentile%20vs%20absolute%20flux%20difference%20(BT-549).png)