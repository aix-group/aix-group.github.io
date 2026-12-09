---
title: "Factual Knowledge in Language Models: Analyzing, Editing and Safeguarding"
last_modified_at: 2026-12-04T16:20:02-05:00
classes: wide
categories:
  - phd-thesis
tags:
  - nlp
---

On December 4th, 2026, Paul Youssef successfully defended his PhD thesis entitled _Factual Knowledge in Language Models: Analyzing, Editing and Safeguarding_.

Language models (LMs) are increasingly used, explicitly or implicitly, as knowledge bases. But how can we assess what these models actually know? How can we efficiently update outdated knowledge? And what risks arise when the knowledge of language models can be readily manipulated?

Paul's thesis addresses these questions along three dimensions: analyzing, editing, and safeguarding factual knowledge in language models.

**Analyzing and editing factual knowledge.** The first part of the thesis provides a comprehensive overview of methods and datasets for probing factual knowledge in LMs and investigates the consistency of their knowledge across inverse relations. For instance, does knowing that Rome is the capital of Italy also imply knowing that Italy has Rome as its capital? The thesis further introduces persuasion tokens, a method that makes in-context knowledge editing faster and computationally less expensive.

**Safeguarding language models against malicious factual edits.**  The ability to efficiently edit factual knowledge also raises concerns from an AI safety perspective. What if knowledge editing is used not to correct outdated facts but to deliberately introduce misinformation? In a position paper at ICML 2025, Paul and his co-authors draw attention to the largely overlooked safety risks of knowledge editing and call on the research community to develop countermeasures and secure the AI ecosystem.

A central contribution of Paul's thesis is the introduction of a new research task: knowledge edit detection. Rather than assessing whether a model's output is factually correct, the task asks whether the underlying knowledge originates from pre-training or has been introduced through subsequent editing. Building on this research direction, the thesis develops methods for detecting parameter-modifying and in-context knowledge edits, reversing in-context edits using reversal tokens, and tracing and reversing edits directly from the modified model weights.

The thesis thus takes two complementary perspectives on knowledge editing: as an opportunity to make language models more adaptable and as a potential threat to their reliability. Beyond identifying the associated safety risks, the thesis provides methods for detecting, understanding, and undoing malicious modifications of factual knowledge.

Congratulations, Paul!

![image-center](/assets/images/posts/Youssef2026-phd-defense.jpeg){: .align-center style="width: 50%"}



<i class="fa fa-user-group" style="color: #7a46eb;"></i>
Special thanks to Cass Zhixue Zhao (University of Sheffield, U.K) for serving as an examiner for this thesis. 


### Key Publications

<span class="cite-hidden">{% cite Youssef2026_eacl_persuasion-tokens-knowledge-edits %}</span>
<span class="cite-hidden">{% cite Youssef2026_iclr_tracing-and-reversing-edits%}</span>
<span class="cite-hidden">{% cite Youssef2025_naacl_detecting-knowledge-edits %}</span>
<span class="cite-hidden">{% cite Youssef2025b_naacl_reversing-in-context-edits %}</span>
<span class="cite-hidden">{% cite Youssef2025_icml_position-llm-editing-safetey-risk%}</span>
<span class="cite-hidden">{% cite Youssef2024_eacl_factual-coherency-PLMs %}</span>
<span class="cite-hidden">{% cite Youssef2023_emnlp_survey-probing %}</span>

{% bibliography --cited --group_by none --template bib %}