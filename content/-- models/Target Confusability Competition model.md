---
updated: 2026-12-19
aliases:
  - TCC
concept(s):
  - psychological similarity
project(s):
---
The target confusability competition (TCC) model combines the psychophysical measurement of similarity with signal-detection theory to predict behaviour across visual working memory and other cognitive tasks. 

The key idea is that working memory samples are drawn from latent representations centred on the stimulus value – when there are multiple items, the familiarity signal is drawn from each latent representation. The key idea is that the psychological distance between these latent representations (d') is scaled based on their psychological similarity (rather than all possible foils having equal distance from the target representation).

In this way, the TCC model allows for a small proportion responses where a person is highly confident (large distance between samples from latent representations) but incorrect (foil over a target response), which a high-threshold model (i.e. the all-or-nothing slot model does not explain easily). Thus, the TCC model argues against mixture models, guesses or low-precision responses – this is all captured by the psychophysical scaling of similarity.

One issue is that the TCC model requires an a-priori measure of psychological distance via an independent similarity measure. Is the representational geometry of the stimulus consistent during a perceptual task, similarity comparison task, and a working memory task? We suggest that this might not be the case exactly for orientation stimuli: [[Model-based evidence for task-dependent representations in psychological similarity and working memory|orientationModeling]].

Others have tried a synthetic version of the model – using an exponential scaling on physical stimulus distance – but these adjustments do not seem to provide a better fit to error distributions. The key remains whether we can infer the psychological distance ([[representational geometry|representational_geometry]]) within cognitive tasks.

[Brady Lab TCC Primer](https://bradylab.ucsd.edu/tcc/) 

--- 
#source/paper