---
title: "Inside LLMs: Contrastive Sentiment Generation (EACL'26)"
last_modified_at: 2026-06-12T20:51:00+01:00
classes: wide
categories:
  - publication
tags:
  - nlp
  - xai
---

_Can we understand and control how large language models change the sentiment of a text?_

Turning "This movie is surprisingly good" into "This movie is surprisingly bad" seems like a simple task. However, this requires a language model to selectively change certain parts of a text while preserving others. How do language models generate these contrastive texts internally?

In our paper published at EACL 2026, we investigate contrastive sentiment generation from a mechanistic interpretability perspective. By tracing information flow through the layers of large language models (LLMs), we uncover two competing mechanisms &ndash; a sentiment preservation mechanism, driven by specific attention heads that favor the original sentiment, and a sentiment transformation mechanism, in which attention heads and feed-forward layers combine information about the original text and the target sentiment.

Can we use these insights to improve contrastive generation? By intervening in individual attention heads, we steer the model towards the desired sentiment without retraining. On movie reviews, our intervention increases GPT-2's sentiment flip rate from below 50% to above 90%, while keeping changes to the original text small.

Our findings highlight how mechanistic interpretability can go beyond explaining model behavior and enable targeted interventions to improve it.

![Mechanistic interventions for contrastive sentiment generation](/assets/images/posts/Nguyen2026_eacl_contrastive-generation-mechanistic_teaser.png){: .align-center style="width: 50%"}

*Preserve or transform? Two competing mechanisms underlie contrastive sentiment generation in LLMs: one promotes the original sentiment (orange), while the other promotes the desired sentiment (purple). Identifying these mechanisms enables targeted interventions to steer model behavior.*
{: style="font-size: 0.8em; color: #777; text-align: center; margin-top: -0.5em;"}

### References

{% bibliography --query @*[key=Nguyen2026_eacl_contrastive-generation-mechanistic] --group_by none --template bib %}

<i class="fa fa-code" style="color: #7a46eb;"></i>
[Source code](https://github.com/bach1292/contrastive_generation_MI)