# MoE-Quantization-Research
Research and implementation of IQ2_S (2.5-bit) asymmetric quantization for 300B-600B Mixture-of-Experts (MoE) models. Optimized for AMD ROCm to leverage 192GB VRAM capacity on single-node MI300X deployments. Focus on protecting MLA projection and MoE routing layers to maintain perplexity and context awareness in ultra-low bitrates.
