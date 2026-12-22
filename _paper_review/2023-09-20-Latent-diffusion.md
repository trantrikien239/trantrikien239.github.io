
---
title: "Latent Diffusion"
excerpt: "Computationally effective diffusion models"
classes: wide
---
---|---
Paper Title|High-Resolution Image Synthesis with Latent Diffusion Models
Informal Name|Latent Diffusion Model
Date|2022-04
Author|Robin Rombach, Andreas Blattmann, Dominik Lorenz, Patrick Esser, Bjorn Ommer
Link|[https://arxiv.org/pdf/2112.10752.pdf](https://arxiv.org/pdf/2112.10752.pdf)

# Paper summary
- Introduction
  - Diffusion models often wasting a lot computational power learning impeceptible details.
  - Training of diffusion models can be roughly divided into two stages: Perceptual conpression stage and Semantic compression stage.
  - The authors aims to train on a perceptually equivalent but computationally less expensive than the whole raw image.
- Methodology
  - The model architecture can be divided into 3 spaces: Pixel space, Latent space, and Prompt Space. Within Latent space, there are 3 processes in action: Diffusion process, Denoising process, and Conditioning with Unet-Prompt cross attention.
  ![Latent diffision architecture](/assets/images/latdif-architecture.png)
  - Pixel space is handled by an autoencoding model, this will help reduce the dimensionality for the diffusion/denoising process.
  - The prompt space is handled by multiple prompt encoding models
  - Within the diffusion space, diffusion and denoising processes works normally except for each layer of the Denoising Unet can pay attention to the prompt, thus using the prompt as condition to reconstruct the latent space.
- Experimental study
  - The author study model performance on the following tasks: Image generation, Conditional (prompt-based) Image generation, Image in-painting, Super resolution.
  - All tasks achieve positive results compared to peers.
  - Results show that working on the latent space greatly improve model performance (FID and Inception score) when the training budget is fixed (2M steps on an A100).
- Limitations
  - The use of LDMs can be questionable when high precision is required. This limitation is shown most clearly in the superresolution task.

# Paper Review
## Short Summary
The paper attempts to reduce superfluous computation during training and inference (sampling) by applying the diffusion model only on a latent space of the image. An autoencoding model was used to reduce the image space into a latent space, prompt encoders are also employed to enable denoising process conditioned by text/bounding box/etc. Experimental study was performed on the following tasks: Image generation, Conditional (prompt-based) Image generation, Image in-painting, Super resolution, they showed mostly positive or encouraging result, especially on the cost-effectiveness of working on a latent space instead of the image space.

## Strengths
- Novel ideas of working on a latent space to reduce computation
- Comprehensive experiments run on multiple tasks
- The pretrained model and the code was released, which is helpful for the research community

## Weaknesses
- Not enough experiment to justify/explain why the cross-attention based conditioning is better compared to other methods.
- Could work more on ablation study to explain different aspect of the model

## Reflection
Overall this is a cool, simple, yet effective ideas of reducing computational cost for the diffusion model.

## Most interesting thought/idea from reading this paper
- Since we already reduce the dimension from pixel space to latent space, is it really necessary to use a Unet for the denoising process? Will using a lossless architecture help with some of the problems they raised?
- What are the connection of this model with Stable Diffusion?