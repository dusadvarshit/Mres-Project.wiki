Comparing the naturally occurring networks with respect to randomized networks of same size and order is a good strategy to identify properties which are specific to the natural network from the properties which arise due to randomness in a large network of similar size.

MFG is constructed based upon 2 inputs: the Stoichiometric matrix (S) and a flux vector computed via FBA in specific conditions. By introducing randomness to any of these inputs random flux dependent graphs can be constructed.  2 kinds of randomization were attempted. The first randomization was randomization of fluxes where the flux vectors were randomized. To elaborate, first, the FBA solution was computed with the objective of biomass optimization. Thereafter, the flux vector was permuted using a Matlab’s random number generator such that the flux values were mapped to a reaction at random. Thus, the reaction-flux pairing was effectively randomized without changing the distribution of flux values. This analysis was repeated for all the 60 cell lines. 

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/Random_v.png)

The results of this analysis are shown above. While for the ordered pair of reaction and fluxes the number of important reactions (reactions with pagerank > minimum pagerank) was between 600-700, for randomized reaction-flux pairing for the same stoichiometric matrix the number was close to 300 in general. This means that the random networks do differ in properties compared to naturally occurring biological networks.

The second randomization was done by randomization of the stoichiometric matrix. Here, the metabolic connections for each reaction were randomized to formulate a new stoichiometric matrix. A flux balance solution was computed on this new matrix and by using the resulting solution a flux-dependent graph was computed. Similar to before, the number of important reactions were calculated based upon the minimum pagerank threshold. 

The results are shown in the figure below.

![](https://github.com/dusadvarshit/Mres-Project/blob/master/Data/Results/Final%20results/Random_s.png)

When the stoichiometric matrix was randomized the overall structure of the graph was dismantled and collapsed with important reaction lingering in the range of 10-20 compared to 600-700 in the native scenario. This again emphasizes the importance of a natural network compared to a random network of the same size.

Thus, the properties of a naturally occurring metabolic network are different from a random network and these differences are captured in the flux dependent graph construction.
