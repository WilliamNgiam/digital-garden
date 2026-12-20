---
updated: 2026-12-03
aliases:
  - projected normal
  - proj_norm
project(s):
concept(s):
  - "[[representational geometry]]"
---

### Projected isotropic normal distribution

Suppose the representational geometry for all colours lie in a 2-D space, such that the latent representation for each stimulus ($i$) is a circular Gaussian centred on a particular co-ordinate ($x, y$). So, the average vector to a particular stimulus can be denoted as:
$$\boldsymbol{\mu_i} = (\mu_{x,i} , \mu_{y,i})^T$$
A sample from the latent representation (circular Gaussian) with some variability ($\sigma^2$) would then be:
$$\mathbf{z}\sim \mathcal{N}_{2}(\mathcal{\mu }_{i},\sigma ^{2}\mathbf{I})$$
To then convert that sample ($\boldsymbol{z}$) to an angle point on the unit circle (denoted by a vector) – $\mathbf{v} \in S^1$ 
$$\mathbf{v}=\frac{\mathbf{z}}{\|{}\mathbf{z}\|{}}=(\cos{\theta },\sin {\theta })^{T}\in S^{1}$$

---
- Colours positioned farther from the origin subtend a narrower angle from the origin (0, 0), producing tight, low-variance hue reports. Colours closer to the origin produce broad, heavy-tailed error distributions.
- The Euclidean distance $\Vert{}\boldsymbol{\mu}_i - \boldsymbol{\mu}_j\Vert{}$ between two colours in the 2D latent space governs how strongly their Gaussian clouds overlap, directly determining pairwise confusability and swap/similarity gradients.

![[color_rep_geom_voronoi.png]]
*Inferred representational geometries of colour in a working memory task using the Tomic and Bays (2024) dataset. Each dot (prototype) is the colour shown in the task, placed within a wedge that it subtends on the unit circle in a Voronoi-cell like depiction. The elliptical circles around each prototype dot is the model posterior for its location. The dotted circles around the one olive prototype indicate MAP value for sigma for set-size 3 and 6. On the left is a memory + swap mixture model; on the right is a memory + swap + guess mixture model (known as the 3-component model in the working memory literature)*

On each trial ($t$), a particular item is recalled from working memory ($s$). The latent representation for $s$ is $\mathbf{z}_t\sim \mathcal{N}_{2}(\mathcal{\mu }_{s},\sigma ^{2}_k\mathbf{I})$ - a circular projection centred on the prototype in the 2-D space ($\boldsymbol{\mu_i} = (x_s, y_s)$). The responded angle is the sector (wedge in the above image) that contains the internal angle of the sample (i.e. the sample snaps on to the angle bin on the unit circle).

Thus, the determine representation is defined by:
* The angle of the prototype – sets the boundaries on the unit circle.
* The radii of the prototype form the origin – determines stimulus anisotropies in precision. The further out from the unit circle, the more precise; the closer within, the less precise.

--- 
Potentially useful: [Cremers, Mulder, and Klugkist (2017) - Circular interpretation of regression coefficients](https://doi.org/10.1111/bmsp.12108)

--- 
#concept