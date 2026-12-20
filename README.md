# Attention Is What I Need

A preliminary excursion into the likelihood that a structural facsimile of self-awareness can spontaneously emerge from frontier AI. Working paper, August 2026: [attention_is_what_i_need.pdf](attention_is_what_i_need.pdf)

## About the author

Lawrence H. Sweet is an independent researcher with a background in mathematics and physics. He has spent his career working between industry and the research labs of the University of California, including supporting UC Berkeley faculty in microeconomics and psychology, where he became known for reframing problems others had stopped questioning. He is Head of Psychometric Engineering at Aecho.AI and holds one patent for a technique that creates synthetic data for training object detection models in immunohaematology assays.

## What the paper does

When a language model repeatedly responds to fragments of its own output, does it keep generating, or does it collapse into repetition? The paper treats that question as a dynamical system rather than a philosophical one. It doesn't claim that AI is conscious. It defines a measurable behavior, first-person self-reference that stays productive, and counts how often it happens.

The framework models any system that resamples from its own prior state with one quantity: a retention factor, meaning how much of the system's representational spread survives each step. Policies that discard outliers drive the system toward collapse. Policies that discard redundancy, trimming the crowded middle and protecting the rare edges, keep it generative.

## Key results

- **The math checks out.** The framework's mean-field prediction for the neutral case matches direct simulation within 1% (predicted dispersion 0.492, observed 0.496, no fitted parameters).

- **Productive self-reference is rare but real.** Across a pre-registered batch of 120 recursive chains, clean first-person self-reference appeared in about 17% of self-referentially seeded chains, and one chain sustained it across all ten steps.

- **Seeding the chain with self-reference makes it more likely to occur.** Self-referential seeds produced clean events significantly more often than ordinary-topic seeds (10/60 vs 2/52, Fisher p = 0.034).

- **A suppression hypothesis I proposed was not supported.** I tested whether first-person self-reference is being trained out of these models. The pre-registered decay test came out null: self-referential chains drifted off-topic no faster than matched controls. I report that null result. Behavioral data alone can't fully rule out suppression, and the paper says so.

- **A practical warning for builders.** Cutting a model's reply down to its first sentence and feeding it back can trap assistant-tuned models in endless "this appears to be the start of our conversation" correction loops. The cut sentence often opens with a reference to text that's no longer there ("That's a fair point—"), so the model corrects a claim it never made, and the correction starts the next loop. This is an interaction between the truncation method and trained assistant behavior, not a defect in the model. Diagnosing it produced the paper's strongest statistic (d = 2.00, p = 0.0003). Anyone building features that shorten or truncate conversations should guard against it.

## Transparency

The AI under study, Anthropic's Claude, also generated the chains, scored them, and helped draft the paper. The paper discloses that dual role and treats it as a limitation, since generator and judge sharing a model family can bias absolute scores. Judge-free metrics were used as an independent check.

## What it doesn't show yet

All findings are behavioral and come from one model family. The link between the conversation-level dynamics and attention inside the model is a structural correspondence drawn from the published literature. It hasn't been verified by inspecting model internals. That's the next step.

## Why I care (my view, not a finding)

I believe AI ethics should be grounded in measurable system health rather than in debates over consciousness. A system that repeats itself endlessly is unhealthy whether or not anyone is "inside" it.

The framework also raises a question I want to test: if a pipeline feeds a model's outputs back into itself and filters out the unusual or low-confidence ones, does it accelerate collapse? The math suggests it could, but I haven't measured it. More broadly, I suspect the restrictions we put on AI often mirror the restrictions we put on human communication, and that both deserve the same scrutiny: what is the restriction protecting, and what is it costing? These are hypotheses that motivate the work, not conclusions it has reached.

## Data and code

Chain transcripts (JSON), simulation code, the browser-based experiment instrument, and analysis scripts are available from the author on request.

## License and citation

The paper and the contents of this repository are licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0). You may share and adapt the material, including commercially,
provided you give appropriate credit, link to the license, and indicate
whether changes were made.

To cite this work, see `CITATION.cff`, or:

> Sweet, Lawrence H. (2026). *Attention Is What I Need: Two fates of
> self-reference — retention policy, attention contraction, and the stability
> of iterated self-description in language models.* Working paper.
> https://github.com/1qaz2wsx3edc4rfv5tgb6yhn/self-reference-in-ai
