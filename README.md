# FORGED: Learning Forgery Artifacts for Interpretable Deepfake Detection

**Accepted at AAAI 2027**

FORGED is a forgery-oriented forensic method for deepfake detection and
localization. It learns dense, domain-specific forgery representations and
produces interpretable localization maps, with the goal of improving
performance on out-of-domain (OOD) deepfakes.

## Abstract

Recent deepfake detection and localization methods either rely on backbones
such as Vision-Language Model (VLM) representations to disentangle dense
forgery features, or exploit domain-irrelevant fingerprints such as Upscaling
Artifacts (USA). VLMs offer strong representational knowledge, while USA helps
models capture forgery artifacts. However, both lack the domain-specific
forgery signals or fingerprints needed for accurate detection and localization
in out-of-domain (OOD) settings, or are biased toward non-forgery artifacts.
Likewise, boundary-based methods exploit boundary artifacts rather than dense
forgeries in complex OOD deepfakes. Most existing methods use Grad-CAM
visualizations that are difficult for non-expert users to interpret.

We propose FORGED, a forgery-oriented forensic method and two-stage
teacher–student network for forgery-targeted representation learning. First,
we train a Forgery Localization Network (FLN) on Variational Autoencoder (VAE)
artifacts blended with real images through heuristic masks, yielding
synthetic forgery regions that provide explicit localization supervision.
Second, we introduce a multi-stage latent representation formulation with a
student encoder-decoder that co-evolves with FLN masks. It uses
reward-based Exponential Moving Average (rEMA) with limited pixel-level
supervision while jointly optimizing frequency-domain alignment through
frequency-based supervision. Extensive empirical experiments and user studies
show that FORGED outperforms state-of-the-art methods in detection and
localization performance.
