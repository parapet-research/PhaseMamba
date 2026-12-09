---
stats:
  - value: "93.8%"
    label: "Cholec80 accuracy"
  - value: "83.7%"
    label: "AutoLaparo accuracy"
  - value: "3.7 ms"
    label: "Temporal module runtime"
    note: "At 3,000 frames"
---

<!-- <section class="abstract" aria-labelledby="overview" markdown="1"> -->

## Abstract {#overview}

Online surgical phase recognition aims to identify temporal segments in long surgical videos under real-time constraints. Unlike generic action recognition, it faces challenges such as redundancy, noisy frames, abrupt transitions, and low inter-class variability. We propose PhaseMamba, a two-stage framework that progressively learns from short clips to full procedures. Stage 1 pretrains a local phase learner to capture fine-grained temporal patterns and transitions, while Stage 2 integrates these representations to train an end-to-end model for efficient online inference. Both stages leverage Mamba-based architectures for scalable long-sequence modeling. A phase-order refinement strategy is introduced to further improve robustness under low-confidence predictions. Experiments on Cholec80 and AutoLaparo demonstrate state-of-the-art performance.

## Method {#method}

PhaseMamba is a two-stage framework that progressively learns from short surgical clips to full procedures. It combines transition-aware local representations with long-range temporal modelling for online surgical phase recognition.

{% include figure.html
   src="figures/phasemamba-method.png"
   alt="PhaseMamba architecture showing short-clip phase and transition pretraining, gated fusion with frame features, forward Mamba recognition, and phase-order refinement."
   caption="**PhaseMamba architecture.** The local phase learner supplies transition-aware features to the online recognition model."
   width="page"
   pad="true" %}

### Stage 1: Learning Local Phase and Transition Patterns

The first stage learns fine-grained temporal patterns from short video clips. Frame-level visual features are processed by a temporal convolution module and bidirectional Mamba blocks, followed by two prediction heads that jointly learn surgical phase classification and phase-transition detection.

$$
\mathcal{L}_{\mathrm{total}}
= \mathcal{L}_{\mathrm{phase}} + \lambda\mathcal{L}_{\mathrm{transition}}
$$

The training objective combines weighted cross-entropy for phase classification with binary cross-entropy for transition detection, using a transition loss weight of 0.3. This joint supervision encourages the local learner to capture both phase-specific information and changes between phases, producing transition-aware features for the second stage.

### Stage 2: Online Phase Recognition

The second stage integrates the learned local representations with frame-level visual features to recognise phases across full surgical procedures. The pretrained local feature extractor is frozen, and a gated fusion mechanism adaptively combines the two feature streams.

At time $$t$$, $$f^{(t)}$$ and $$p^{(t)}$$ denote the projected frame-level and local features, respectively. The learned gate $$g^{(t)}$$ controls how much each contributes to the fused representation.

$$
\begin{aligned}
g^{(t)} &= \sigma\!\left(\mathrm{Linear}_{\mathrm{gate}}([f^{(t)} \mathbin{\|} p^{(t)}])\right) \\
F_{\mathrm{fused}}^{(t)} &= \mathrm{ReLU}\!\left(g^{(t)}\odot f^{(t)} + (1-g^{(t)})\odot p^{(t)}\right)
\end{aligned}
$$

The fused representations are processed by a temporal convolution module and forward-only Mamba blocks, followed by a phase prediction head. This combines local transition information with long-range temporal context. During online inference, local features are extracted from windows containing only current and past frames, ensuring that predictions do not depend on future observations.

### Phase-Order Refinement

To improve temporal consistency, PhaseMamba refines low-confidence predictions using phase-transition priors estimated from the training data. These priors capture observed transitions between surgical phases and help suppress implausible phase changes caused by noisy or ambiguous frames.

The prior $$P_{\mathrm{trans}}(i,j)$$ is estimated by counting consecutive pairs of phases $$i$$ and $$j$$ and applying Laplace smoothing. Here $$N$$ is the number of phases and $$\lambda$$ is the smoothing factor.

$$
P_{\mathrm{trans}}(i,j)
= \frac{\mathrm{count}(i\to j)+\lambda}{\sum_k \mathrm{count}(i\to k)+\lambda N}
$$

When a low-confidence prediction proposes a phase change, each candidate phase $$j$$ is scored using the model probability $$p_t(j)$$ and the prior from the previously emitted phase $$\hat{y}_{t-1}$$. The highest-scoring phase is selected, with $$\alpha$$ controlling the strength of the prior.

$$
s_t(j) = \log p_t(j) + \alpha \log P_{\mathrm{trans}}(\hat{y}_{t-1},j)
$$

Refinement is applied only to the current prediction, preserving the causal nature of online recognition.

## Results {#results}

PhaseMamba achieves 85.2% Jaccard on Cholec80 and 67.4% on AutoLaparo. On AutoLaparo, this is a 7.5 percentage-point increase over SKiT (59.9%).

| Benchmark | Accuracy (%) | Precision (%) | Recall (%) | Jaccard (%) |
|:----------|-------------:|--------------:|-----------:|------------:|
| Cholec80 | 93.8 ± 6.7 | 93.0 | 91.2 | 85.2 |
| AutoLaparo | 83.7 ± 6.6 | 88.2 | 75.0 | 67.4 |

Accuracy is reported as mean ± standard deviation. Results are from Tables 1 and 2 of the paper.
{: .caption}

{% include figure.html
   src="figures/phasemamba-results.png"
   alt="Two t-SNE plots compare raw LoViT and fused features. A timeline shows an example where phase-order refinement corrects low-confidence phase predictions."
   caption="**Qualitative results on Cholec80.** Fused features improve phase separation, and phase-order refinement corrects erroneous transitions in the example timeline."
   width="page"
   pad="true" %}

## Ablations {#ablations}

Phase-order refinement improves Cholec80 accuracy and Jaccard, with a small decrease in recall.

| Cholec80 configuration | Accuracy (%) | Precision (%) | Recall (%) | Jaccard (%) |
|:-----------------------|-------------:|--------------:|-----------:|------------:|
| Without refinement | 92.2 ± 7.3 | 91.1 | 91.8 | 84.2 |
| With refinement | 93.8 ± 6.7 | 93.0 | 91.2 | 85.2 |
