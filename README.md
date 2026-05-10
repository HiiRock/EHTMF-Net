<div align="center">
    <h2>
        ROV vision-informed underwater crack detection in hydraulic structures via explicit-cue-guided frequency-gradient dual-domain awareness
    </h2>
</div>

# Introduction
Reliable underwater crack detection remains highly challenging, as light scattering and absorption in water severely hinder visual clarity. Existing deep learning methods often underutilize frequency and gradient cues in underwater images, limiting their ability to represent fine crack structures. This paper thus proposes an explicit-cue-guided hierarchical Transformer-multilayer perceptron (MLP) fusion network (EHTMF-Net) tailored for underwater crack segmentation in hydraulic structures. This network follows an encoder-decoder architecture for multi-level feature extraction and fusion, which incorporates a hierarchically structured Transformer encoder, augmented by a local detail perception module dedicated to capturing fine-grained spatial structures, together with a concise MLP-based decoder. To further boost underwater crack perception, two specialized cue-guided feature representation modules are designed: frequency-domain wavelet decomposition block (FDWDB) and gradient-aware boundary refinement block (GABRB). Guided by explicitly extracted frequency cues, the FDWDB integrates fixed Haar wavelet decomposition with learnable cross-band fusion and feature refinement to suppress underwater background interference while preserving crack-related structures. Subsequently, the GABRB transforms responses obtained using Sobel operators into a channel-wise spatial boundary attention map via a trainable mapping, utilizing gated modulation to selectively enhance crack-boundary responses degraded by underwater scattering. Extensive experiments on real-world underwater datasets show that EHTMF-Net outperforms state-of-the-art segmentation methods in accuracy, achieving an intersection over union (IoU) of 78.04% (±0.17%), an F1-Score of 86.93% (±0.13%), a Matthews correlation coefficient of 86.82% (±0.13%), and a mean IoU of 88.46% (±0.09%), with 30.60 million parameters, a computational cost of 28.42 billion floating-point operations, and an inference speed of 54.50 frames per second.


## 🙏 Acknowledgments

This project is deeply built upon and depends on the **[OpenMMLab MMSegmentation](https://github.com/open-mmlab/mmsegmentation)** framework.