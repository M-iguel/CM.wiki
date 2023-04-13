1. [What Is ContextMirror?](https://github.com/M-iguel/CM/wiki#what-is-contextmirror)  
1. [What Is ContextMirror For?](https://github.com/M-iguel/CM/wiki#what-is-contextmirror-for)  
1. [What Problem Does ContextMirror Solve?](https://github.com/M-iguel/CM/wiki#what-problem-does-contextmirror-solve)  
1. [How Does ContextMirror work?](https://github.com/M-iguel/CM/wiki/wiki#how-does-contextmirror-work)  

## **What Is ContextMirror?**  
...

## **What Is ContextMirror For?**  
...

## **What Problem Does ContextMirror Solve?**  
...

## **How Does ContextMirror work?**  
<div style="text-align: justify">
The ContextMirror method is depicted in the following figure. The 3-step pipeline starts with the calculation of an initial coevolutionary network containing the tree similarities of every protein pair in the input file. Second, an optimized measure of coevolution between each pair of proteins is obtained by comparing their patterns of coevolution with all of the other proteins. Finally,  the influence of third proteins on the coevolution of a given pair is evaluated.
<p align="center">
<img src='https://user-images.githubusercontent.com/73526976/231697200-54662c91-a07d-4ca3-9ed1-8fe1286f9d7c.jpg' width='678' height='550' >
</p>

### 1. All vs all tree similarities (Tree-tree correlation)

The starting point of ContextMirror is the computation of a network of pairwise tree similarities, that is, the similarity between all possible pairs of phylogenetic trees derived from a given set of proteins (e.g. E. coli’s proteome). To obtain these tree similarities, we use the MirrorTree approach. For each protein, an ortholog set is retrieved using the standard Blast Reciprocal Best Hit (RBH) approach with a cutoff e-value of 10-5, requiring an alignment of at least 70% of the query protein length, with a minimum 60% query coverage and at least a 30% of sequence identity. The forward Blast step is performed on the full NCBI’s non-redundant database, while the reverse Blast is performed against the original input set of sequences.


Protein pairs are then filtered to contain a minimum number of coinciding species of their ortholog sets, which in our benchmarking, is a minimum of 1000 common species. In the following step, paired multiple sequence alignments (MSAs), i.e. MSAs containing only sequences from the coinciding species between the two ortholog sets  are produced. Finally, a distance matrix is obtained from every MSA using the McLachlan amino acid residue homology matrix and the similarity between the two protein families is calculated as the Pearson’s linear correlation between the two matrices as follows:

$$ r = {\sum_{i=1}^{n} {(Ri-\overline{R})}^2 * {(Si-\overline{S})}^2  \ \over \sqrt{\sum_{i=1}^{n} (Ri-\overline{R})^2}*\sqrt{\sum_{i=1}^{n} (Si-\overline{S})^2}} $$

where n is the number of elements of the matrices, n=(N2 – N)/2, N is the number of sequences in the MSAs, Ri and Si are the pairwise distances between proteins in the first and second MSAs, respectively,, and R and S are the means of Ri and Si, respectively. 
Each correlation value r is considered significant based on a p-value cut-off of 10-5. As a result, a square matrix containing all tree-tree significant correlation values (raw tree similarities) is obtained.


### 2. All vs all coevolutionary profile similarities (Profile-profile correlation) 

If protein pairs are treated as independent interactors, a high rate of false positives is expected. To avoid that, the full matrix of coevolutionary information is used to evaluate the coherence of the coevolutionary signal between a pair of protein families. In other words, protein pairs will only be considered as interacting if the comparison of the coevolutionary contexts are similar, i.e., if their pattern of coevolution with other proteins is similar. To evaluate that, we calculate the Pearson correlation between the coevolutionary profiles of the trees. A coevolutionary profile is a vector containing the correlation between a protein and all other proteins in the input set, i.e., a specific row/column of the matrix that was generated in the first step (MirrorTree). The updated correlation coefficient r’ is then calculated  as follows:

$$ r'_{AB} = {\sum_{i=1}^{N} {(r_{Ai}-\overline{r_{Ai}})}^2 * {(r_{Bi}-\overline{r_{Bi}})}^2  \ \over \sqrt{\sum_{i=1}^{N} (r_{Ai}-\overline{r_{Ai}})^2}*\sqrt{\sum_{i=1}^{N} (r_{Bi}-\overline{r_{Bi}})^2}} $$

where N is the number of proteins with significant raw tree correlation (only proteins that are significantly correlated to both potential interactors in the pair are considered), rAi and rBi are elements of the coevolutionary profiles of A and B, respectively, and rAi and rBi  are the means of rAi and rBi.  Since this is done for all possible pairs of proteins, the result of this step is a NxN matrix where the correlation between all pairs of significantly correlated coevolutionary profiles is included (p-value ≤ 10-5).

### 3. Influence of all profiles in every profile-profile correlation (Partial correlation) 
In this step, it is analyzed if the coevolutionary signal between two proteins could be attributed to broad evolutionary tendencies involving many proteins. If correlation is not attributable to any other third protein, it means the signal is highly specific, providing a very strong indication of functional linkage. However, the components of protein complexes influence one another and therefore, patterns of third-protein influence will reveal relationships within these complexes.


To separate specific from general coevolution, the partial correlation coefficient between every pair of proteins and the rest of the proteome is calculated. The partial correlation coefficient between two proteins (A and B) given a third protein (N) is calculated as follows: 

$$ \rho_{AB.N} = {{r'_{AB} - r'_{AN} * r'_{BN}}  \ \over \sqrt{(1-r'_{AN}²)*(1-r'_{BN}²)}} $$

where ρ’AB.N is the partial correlation between the coevolutionary profiles of proteins A and B with  a constant coevolutionary profile of protein N, and r’AB, r’AN, and r’BN are the Pearson’s correlations between the coevolutionary profiles of proteins A and B, A and N, and B and N, respectively. In this step, only partial correlation with a p-value smaller or equal to 10-6 were considered significant. 
</div>