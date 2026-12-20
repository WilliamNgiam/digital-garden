---
title: "Kriegeskorte et al. (2013) – Representational geometry: integrating cognition, computation, and the brain"
author(s): Kriegeskorte and Kievit
paper_doi: 10.1016/j.tics.2013.06.007
journal: Trends in Cognitive Sciences
citekey: kriegeskorte_Representational_2013
concept(s): ""
project(s): ""
aliases: kriegeskorte_Representational_2013
zotero-key: 4EPYVWCG
updated: 2026-12-20
---


## Paper Annotations


> [!finding] Key Finding · p. 401
> The population of neurons within an area is thought to jointly represent the content in what is called a neuronal population code [3]. It is the pattern of activity across neurons that represents the content.


> [!concept] Concept / Method · p. 401
> We can think of a brain region’s representation as a multidimensional space. The dimensions of the space correspond to the neurons, and a point corresponds to an activity pattern (i.e., each neuron’s activity provides the coordinate value for one of the dimensions). A visually perceived object, for example, will correspond to a point in the representational space of a given visual area. The set of all possible objects (or pieces of mental content) corresponds to a vast set of points in the space. It is the geometry of these points that defines the nature of the representation.


A useful definition of [[representational geometry]] in terms of neuron activity – however, there's no definition given to the metric space of the geometry. What defines the location of a particular object in a point in space, and how is the space defined?


> [!concept] Concept / Method · p. 401
> To characterize the geometry of a representation, we can compare the brain-activity patterns representing a set of stimuli (or, more generally, experimental conditions) to each other. The dissimilarity of two patterns corresponds to the distance between their points in the representational space. Having measured these distances, we can construct a matrix, the representational dissimilarity matrix (RDM), in which we can look up the representational distance (or dissimilarity) for each pair of stimuli (Figure 1). Intuitively, the RDM tells us which distinctions between stimuli the population code honors and which distinctions it disregards.


Definition of [[representational similarity analysis]]


> [!critique] Critique · p. 401
> Establishing these mappings can be difficult and generally requires a separate experimental data set


A problem that [[orientationModeling]] tries to address with similarity-based data and working memory recall. Do not know if this is possible with a neuroimaging; but perhaps can be informed by the geometry inferred from the cognitive behaviour.


> [!concept] Concept / Method · p. 402
> The conceptual function of the geometric model for understanding neuronal computation is independent of its original goal, and its successes and limitations, as a cognitive theory of similarity judgments and generalization behavior.


The geometric model of the similarity between neuronal population codes is not itself a cognitive theory of similarity judgments or generalisation. This gap between mathematical cognition and the neuroimaging model seems quite important.


> [!concept] Concept / Method · p. 402
> procedure by which we can arrange n items in a ddimensional space such that their distances in the space best reflect their dissimilarities (by different metric or nonmetric criteria). The technique can be used, for example, to attempt to recover the internal representational space (which is typically assumed to be Euclidean) from dissimilarity judgments. It is also useful for producing two-dimensional arrangements that best visualize the distances of the items in a higher dimensional space, such as a neuronal population code.


Useful definition of multidimensional scaling (MDS)


> [!finding] Key Finding · p. 403
> ![[imgs/zotlit-excerpt-ed1e844e59b24f1e63d51a622877eda5da446d707751066b3da6f0f834fa0ab1-3798e73ec5da6e5ac89de648467390b6794562dbbc39fde9bfbb16e78a6c5e32.webp]]


Linking representational geometries to the RDMs.


> [!finding] Key Finding · p. 405
> For example, Hegde ́ and Van Essen found that considering the population representational geometry revealed clearer distinctions between early visual areas than single-cell selectivity measures [32]. Neuronal population response patterns elicited by symbols and visual patterns showed clustering according to complexity categories in V2 and V4, but not in V1


> [!finding] Key Finding · p. 405
> In the domain of color, a human fMRI study [38] showed that the representational geometry in V4, but not V1–3, reflects perceptual color space, although color decoding was most accurate in V1 (Figure 2B).


Representational geometry of color in V4 -- perceptual color space. But what about the memory space?


> [!finding] Key Finding · p. 405
> ![[imgs/zotlit-excerpt-4cf6ce31122c818e3e236666ded1c964942ade675739ec9c7751c75b08d560be-23080e8789fdee7e3194f484614ae15ec35a27b2df9aa5005547fd8df616c9a8.webp]]


Representational geometry of colors from human fMRI. V4 appears most circular (Brouwer and Heeger)


> [!finding] Key Finding · p. 406
> Most recent work uses similarity ratings to compare to the brain; but similarity ratings are not the basis for a specific cognition (or at least we think it ought not assumed to be)


> [!finding] Key Finding · p. 407
> Human ventral–temporal representational distances closely match human dissimilarity judgments [11,40, 41,54], which exhibit the same major categorical divisions and a similar within-category structure.


> [!finding] Key Finding · p. 408
> Polyn et al. showed that the category-specific patterns arising during encoding of faces, locations, and objects are reinstated in a subsequent free-recall phase [89].


> [!finding] Key Finding · p. 408
> A more recent study by Xue et al. investigated the encoding process and found that more precise perceptual reinstatement of representations during encoding predicted better memory [90]. Interestingly, the precision of perceptual reinstatement of representations has also been associated with conscious representation [91].


> [!finding] Key Finding · p. 409
> The field is in an early phase in which finding that a model explains significant variance (of neuronal or voxel responses or response pattern dissimilarities) is considered an advance. This is a low bar. The theoretical advance is not always substantial, because a great number of qualitatively different models may capture some component of the representation.


Producing combinations of theoretical RDMs that explain variance in the empirical RDMs is not necessarily a substantive theoretical advance!


> [!question] Question · p. 410
> How are representational geometries transformed across stages of processing in vision


Such as from perception into working memory


> [!question] Question · p. 410
> How do learning and expertise affect representational geometry?


> [!question] Question · p. 410
> What mathematical concepts of topology and geometry might be useful for understanding neuronal population codes (e.g., nonEuclidean or nonmetric geometries)?


Procrustes distances? non-metric MDS transformations?


> [!question] Question · p. 410
> The geometric model of similarity judgments and generalization behavior can help us understand neuronal population codes. Does the same hold true for feature-, analogy-, and transformationbased similarity models?


Something missing from this is that human similarity judgments are non-metric themselves (Tversky; GCM). We do not have clear cognitive models of this, and use the judgments as proxies for psychological distances.
