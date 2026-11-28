---
aliases:
  - representational_geometry
  - stimulus_anisotropies
project(s): orientationModeling
Created:
  - 2026-10-29 22:21
updated: 2026-11-16
---
The **representation** is a central component of theories in cognitive science and neuroscience. A recent trend has to been to try and understand a *representational geometry* or *topology* – a latent space where points reflect a particular item within a to-be-understood set, and the geometric distance between those items reflect their *psychological closeness*. The representational distances could then be used to predict cognitive phenomena, such as [[generalisation]] or categorisation.

Classic models of cognition (such as the Generalized Context Model (GCM)) would derive the psychological representation by taking similarity measures (e.g. ratings, judgments, comparisons) and using multidimensional scaling (MDS) to derive the representational geometry of the stimulus set. The distances in this representational geometry (scaled using an exponent) can then be used to model cognitive phenomena.

A recent trend has been to use machine learning classifiers to decode neuroimaging data; once the classifier is built, we can determine the representational geometry by computing the dissimilarity between neural patterns in each of the experimental conditions and using MDS to visualise the geometry (see representational similarity analysis; [[kriegeskorte_Representational_2013]]). Researchers conduct regression with various theoretical models of the (dis)similarity patterns to explain variance in the empirical result.

A key goal is [[representational alignment]]; matching the representational geometries across behaviour and the brain (or between different animal models or between humans and neural networks). The brain should be operating upon the same representational geometries to causally produce the behaviour. 

Some relevant projects:
* [[Model-based evidence for task-dependent representations in psychological similarity and working memory]]; where we build Bayesian computational models that infer the underlying representation from the cognitive task behaviour alone, and we show that similarity-based judgments and memory-based recall do not appear to share the same representational geometry.

--- 
#concept