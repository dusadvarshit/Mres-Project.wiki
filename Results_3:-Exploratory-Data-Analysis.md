`M-files: Check_PFG_similarity.m, flux_pagerank_comparison.m, PFG_cancer.m, Loop_for_PFG_and_pagerank.m`

**Probabilistic Flux graph analysis:**
It was worth noting if the probabilistic flux graph analysis can provide any additional insights into the metabolic properties of the graph. As we suspected from visual inspection that perhaps the stoichiometric matrix developed in all the NCI-60 cell lines are perhaps same. Therefore, we decided to construct probabilistic flux graph for each of the cell lines and compare against each other. The results are represented in the figure below.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/PFG%20similarity.png)

As it can be seen, the probabilistic flux graph for each of the cell line is identical with remaining 59 cell lines. This implies that all the cell lines have same probabilistic flux graph which in turn implicates that all the cell lines have same stoichiometric matrices. This, in turn, put an end to further inquiry on PFG as we know that it is PFG is static and does not change depending on flux vector and if it is same for all cell lines then it provides no value in distinguishing one cancer from another.

**Pagerank Percentile Comparison**
Pagerank is being used as the centrality measure to have a normalized comparison for the importance of reaction nodes both within the graph and across different graphs. Pagerank can further be categorized by percentile to develop an even better metric of universal comparison. By sensing the change in the percentile of pagerank one can evaluate how the importance of a particular reaction has changed. 

In the figure below the comparison in the change of percentile of pageranks of "important reactions" between the aerobic and anaerobic condition of cell line BT-549 (breast cancer) has been made. The "important reactions" are defined as the same way from model randomization results i.e. the reactions having PageRank higher than minimum PageRank.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/Pagerank%20Percentile%20comparison.png)

It can be observed in the figure that a large number of reactions have same PageRank percentile in both aerobic and anaerobic conditions but there are numerous other reactions where the PageRank is starkly different in both the situations. 
These reactions are of high interest as they can provide some insight into metabolic differences occurring between both the scenarios. The reactions which lie on the axis are particularly interesting because they mean that in one condition the PageRank percentile is zero and in other situation, it is non zero (and at least >20). 

`However, what still remains is the puzzling matter is how to quantitatively evaluate any differences lying between these conditions.`

**Pagerank percentile change Vs Absloute Flux difference**

In the "important reactions" (as described above) change in absolute flux and change in PageRank percentile was plotted against each other. The idea was to compare if change in percentile indeed gives more information than just change in fluxes. If it does then how much of that information is valuable and what insights can be derived from it.

The results are plotted in the figure below.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/Pagerank%20percentile%20vs%20absolute%20flux%20difference%20(BT-549).png)

It can indeed be observed that there is more variation in the level of PageRank percentile then there is a change in absolute fluxes. In fact, it can be seen that at a given value of the absolute change in flux there is a spectrum of change in PageRank values. Alternatively put, it means that for the same change in flux values different reactions go through different changes in PageRank. This is worth investigating further into.

`However, the question still remains how to analyze these changes in a "useful" manner which provides valuable biological insights.`

**Relative Pagerank difference with Relative Flux difference**
Absolute flux difference may not always be the best metric because all reactions in the model are not similarly constrained. Therefore a relative measure is important. Also, PageRank percentile has one drawback. For percentile metric to be practically useful we have to ignore "nonimportant reactions" even if they are "unimportant" in only one of the situation. However, this may not be the case always as one reaction may be thoroughly "unimportant" in one situation and important in other but for sake of plotting relevant graphs, we have to ignore both of them. However, while using the relative measure for PageRank and flux we can ensure that no data point is ignored.

`The formula for relative measures are: `
`V_diff = (v_aerobic-v_anaerobic)/(v_aerobic+v_anaerobic)`
`page_rank_diff = (page_rank_aerobic-page_rank_anaerobic)/(page_rank_aerobic + page_rank_anaerobic). `

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/PageRank%20vs%20flux%20difference%20(BT-549).png)

The results for this comparison can be observed in the figure above. It is worth noting that there is clustering of pagerank at few flux differences. It is understood from the definition of v_diff that a large number of reactions will have v_diff = {0,1,-1} as some have zero flux in both, flux only in aerobic and flux only in anaerobic conditions. However, it is worth noting that despite same flux change there is a huge spectrum in pagerank difference. While for v_diff = 0 (PageRank change is almost clustered around zero (expectedly)), for v_diff = {1,-1 and ~0.6} the pagerank can take many different values. This is not completely surprising because pagerank is dependent on both flux value as well as the stoichiometric matrix. 

`It is worth noting how and why these reactions differ from each other and what valuable information they contain. However, it is yet unclear how to classify and utilize this information.`

**Understanding the fluxes around v_diff = 0.6**
The v_diff = {1,-1} have predictable meaning i.e. some reactions have non zero flux in either aerobic or anaerobic conditions. It was worth exploring what is the relation of fluxes between the aerobic and anaerobic condition for v_diff = 0.6 (the flux difference around which there is very high clustering). To understand this a scatter plot is plotted for the aerobic and anaerobic fluxes for reaction having v_diff = 0.6

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/Clustering%20Information%20fluxes.png)

Surprisingly, these values lie on exactly a straight line with no outliers. This is confounding as for why the fluxes are in an exact ratio. Could this simply be an artifact from flux balance analysis? However, why only these reactions and this phenomenon around v_diff = 0.6 is visible in other cell lines too? Again how to classify these reactions in a meaningful connection to cancer is worth investigating!

**Understanding the pagerank around v_diff = 0.6**
Similar to above figure, the pagerank of the reactions with v_diff = 0.6 in both aerobic and anaerobic condition was plotted in the figure below. With obvious expectations, this graph has a number of outliers outside of main trend line. What can more be said from this graph is unclear?

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/Clustering%20Information%20pagerank.png)

**Reactions having an inverse correlation between pagerank difference and flux difference**
In the table below, the reactions belonging to the second quadrant (anticlockwise rotation) from figure "Relative flux difference vs Relative pagerank difference". 
It implies that the pagerank of a reaction increased from aerobic to anaerobic condition while its flux decreased from aerobic to the anaerobic condition.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Exploratory%20Analysis/Inverse%20correlated%20reactions%20(2nd%20quadrant).png)

These reactions and similarly reactions from fourth quadrant needs further analysis. The reactions from fourth quadrant are not mentioned because the table was too big to be captured here.