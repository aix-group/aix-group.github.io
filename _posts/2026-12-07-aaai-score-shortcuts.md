---
title: "Mitigating Shortcut Learning (AAAI'27)"
last_modified_at: 2026-12-07T10:20:02-05:00
classes: wide
categories:
  - publication
tags:
  - computer vision
  - representation learning
  - xai
---


_Can we teach neural networks what not to look at?_

Machine learning models often achieve high predictive accuracy by exploiting spurious correlations. For instance, a skin cancer classifier might predict a lesion to be benign simply because the image contains a colored calibration patch. Existing approaches to mitigating such shortcuts typically require extensive annotations or representative counterexamples &ndash; both of which are rarely available in practice.

In our paper accepted at AAAI 2027, we propose SCORE (Spurious Contribution Regularization), an explainability-driven approach to shortcut mitigation. Instead of searching for samples on which the model fails, we inspect samples for which the model is particularly confident. Using Layer-wise Relevance Propagation and minimal human feedback, we identify a small set of spurious-positive samples &ndash; instances where the model relies on irrelevant features for its prediction. We then identify the neurons responsible for shortcut learning and penalize their contributions during fine-tuning.

Our experiments on natural and medical images demonstrate that SCORE improves robustness even when entire subgroups are absent from the training data. This highlights how explainable AI can not only reveal flawed model behavior but also actively correct it.

![LRP heatmaps before and after shortcut mitigation](/assets/images/posts/Le2027_aaai_score-teaser.png){: .align-center style="width: 70%"}

*Right for the right reasons. Heatmaps highlight the image regions relevant to the model's prediction. Unlike the baseline (top) and GroupDRO (middle), SCORE (bottom) reduces reliance on irrelevant artifacts and focuses on diagnostically relevant features.*
{: style="font-size: 0.8em; color: #777; text-align: center; margin-top: -0.5em;"}


### References

{% bibliography --file preprints.bib --query @*[eprint=2605.13340] --group_by none --template bib %}

<i class="fa fa-user-group" style="color: #7a46eb;"></i>
Work in collaboration with Gemma Roig, Goethe University Frankfurt and Sari Saba-Sadiya, Constructor University Bremen.