# MoE-Quantization-Research

Scripts and methodologies for extreme low-bit (IQ2_S) asymmetric quantization of 300B+ MoE architectures using ROCm.

Research and implementation of IQ2_S (2.5-bit) asymmetric quantization for 300B-600B Mixture-of-Experts (MoE) models. Optimized for AMD ROCm to leverage 192GB VRAM capacity on single-node MI300X deployments. Focus on protecting MLA projection and MoE routing layers to maintain perplexity and context awareness in ultra-low bitrates.
 

The "Problem": Standard H100 (80GB) requires an expensive 8-GPU node + high latency for a 300-600B+ model.

The "AMD Solution": MI300X (192GB) can potentially fit a 300-600B+ surgically-quantized model on a single chip or a 2-chip pair, slashing costs by 75% and reducing inter-GPU communication latency.
