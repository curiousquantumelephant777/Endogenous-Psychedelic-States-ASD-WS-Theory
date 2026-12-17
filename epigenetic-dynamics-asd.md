## $\color{#8154A8}{\text{🧬✨ Exploring Epigenetic Markers of Aging and Neoteny in ASD Using the Pellegrini Lab's Epigenetic Pacemaker Tool}}$

### Introduction
One direction I would like to explore is how the epigenetic age in ASD may differ from controls. I am curious to apply Matteo Pellegrini's/Collin Farrell's epigenetic pacemaker tool to GEO datasets.

### Hypothesis
I hypothesize that autistic phenotypes will show a significantly different epigenetic age than controls. One idea is they could show lower epigenetic age compared to controls, because neoteny is prevalent in some autistic phenotypes. However, an alternative hypothesis is that they may show higher epigenetic ages due to altered methylation pathways and oxidative stress sensitivity (and cumulative experiences of systemic sensory stress may influence this increased epigenetic age).

### Computational Methods
To investigate this, I first tried out Matteo Pellegrini's Epigenetic Pacemaker in a Colab notebook (installing using `! pip install EpigeneticPacemaker`).

### Preliminary Results

I applied the Epigenetic Pacemaker algorithm to two publicly available GEO DNA methylation datasets: GSE53162, containing postmortem prefrontal cortex samples, and GSE131706, containing samples from the subventricular zone of the lateral ventricles.

---

<figure>
  <img src="https://github.com/curiousquantumelephant777/Endogenous-Psychedelic-States-ASD-WS-Theory/blob/main/images/Epigenetic%20Pacemaker%20GSE131706.png" alt="Diagram" width="600">
  <figcaption><em>Figure 1. Epigenetic Pacemaker model applied to postmortem subventricular zone methylation data (GSE131706, n = 17 controls, n = 17 ASD cases). Predicted epigenetic state is plotted against chronological age using a model fitted on the top 100 age-correlated CpGs in controls (dashed green trendline).</em></figcaption>
</figure>

---

In the prefrontal cortex dataset, the predicted epigenetic state appeared elevated relative to the control trajectory in several autism samples. In the subventricular zone dataset, several autism observations appeared below the control trajectory, suggesting that the relationship between chronological age and predicted epigenetic state may differ between brain regions.

These preliminary observations motivate further investigation into potential tissue-specific differences in epigenetic aging and developmental methylation patterns in autism. Given the limited sample sizes and exploratory nature of this analysis, these patterns should not be interpreted as evidence of accelerated or decelerated biological aging.

This is exciting to me because this extends beyond toy models to implementing pipelines analyzing GEO methylation expression data. I'm really excited about the prospect of applying this to sequencing data I help collect from neurodivergent phenotypes and healthy controls of all ages in graduate school.

### Future Directions
I've been curious about the nuances of different neurodevelopmental conditions. I want to try this analysis on comparing I had an interesting conversation with a genetics professor the other day, and we discussed Rett syndrome (a more extreme form of neurodivergence). I'm curious about extending the epigenetic pacemaker analysis to other neurodevelopmental disorders, particularly Rett syndrome and Williams syndrome (WS). I hypothesize the epigenetic age will be higher in WS, because they tend to show higher aging rates.

### References
1. <a id="ref1"></a>Snir, S., & Pellegrini, M. (2018). An epigenetic pacemaker is detected via a fast conditional expectation maximization algorithm. Epigenetics, 10, 695–706. https://github.com/NuttyLogic/EpigeneticPacemaker
2. <a id="ref2"></a>Pellegrini, M., & Farrell, C. (n.d.). Pellegrini Laboratory. UCLA Department of Molecular, Cell, and Developmental Biology. https://www.pellegrini.mcdb.ucla.edu/
3. <a id="ref3"></a>Okazaki, S., Kimura, R., Otsuka, I., Tomiwa, K., Funabiki, Y., Hagiwara, M., Murai, T., & Hishimoto, A. (2022). Epigenetic aging in Williams syndrome. Journal of Child Psychology and Psychiatry, 63(12), 1553–1562. https://doi.org/10.1111/jcpp.13613

