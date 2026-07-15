# Mini Latent Diffusion Model from Scratch

A simplified implementation of a Latent Diffusion Model using PyTorch.
This project focuses on understanding the core components of latent diffusion rather than reproducing the full-scale Stable Diffusion training process.

## Project Overview

Diffusion models normally perform the denoising process directly in pixel space, which can be computationally expensive.

This project first compresses images into a lower-dimensional latent representation using an autoencoder. A diffusion model is then trained to remove noise in this latent space. Finally, the decoder reconstructs generated images from the denoised latent representation.

## Objectives

* Understand the forward and reverse diffusion processes.
* Implement a convolutional autoencoder.
* Implement a simplified U-Net denoising network.
* Train diffusion in latent space.
* Generate images from random Gaussian noise.
* Run the complete experiment on Google Colab with limited GPU resources.

## Model Pipeline

```text
Input Image
    ↓
Encoder
    ↓
Latent Representation
    ↓
Add Gaussian Noise
    ↓
U-Net Noise Prediction
    ↓
Reverse Diffusion
    ↓
Denoised Latent
    ↓
Decoder
    ↓
Generated Image
```

## Main Components

### Autoencoder

The encoder compresses an input image into a smaller latent representation.
The decoder reconstructs the image from this latent representation.

### Forward Diffusion

Gaussian noise is gradually added to the latent representation according to a predefined noise schedule.

### U-Net Denoiser

The U-Net receives the noisy latent representation and the diffusion timestep. Its objective is to predict the noise that was added.

### Reverse Diffusion

Starting from random Gaussian noise, the model repeatedly removes predicted noise until a clean latent representation is obtained.

## Dataset

The experiment uses a small image dataset suitable for Google Colab.

* Image size: `[IMAGE_SIZE]`
* Number of training images: `[NUMBER_OF_IMAGES]`
* Training split: `[TRAINING_SPLIT]`
* Preprocessing: resize, tensor conversion and normalization

## Training Configuration

| Parameter       |               Value |
| --------------- | ------------------: |
| Batch size      |      `[BATCH_SIZE]` |
| Learning rate   |   `[LEARNING_RATE]` |
| Epochs          |          `[EPOCHS]` |
| Diffusion steps | `[DIFFUSION_STEPS]` |
| Optimizer       |                Adam |
| Framework       |             PyTorch |
| Environment     |        Google Colab |

## Results

The model successfully learned to:

* Compress and reconstruct input images.
* Predict noise in latent space.
* Generate samples through iterative reverse diffusion.

Add generated results here:

![Generated samples](images/generated_samples.png)

Add the training curve here:

![Training loss](images/loss_curve.png)

## How to Run

### Google Colab

Open the notebook:

```text
LDM_demo.ipynb
```

Select:

```text
Runtime → Change runtime type → T4 GPU
```

Then run all cells from top to bottom.

### Local Environment

Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/latent-diffusion-from-scratch.git
cd latent-diffusion-from-scratch
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook or training script.

## Project Structure

```text
.
├── README.md
├── requirements.txt
├── LDM_demo.ipynb
└── images
    ├── generated_samples.png
    └── loss_curve.png
```

## Limitations

* The model is trained on a small dataset.
* The architecture is significantly smaller than the original Latent Diffusion Model.
* This implementation does not include text conditioning.
* The generated image quality is limited by the training time and available GPU resources.

## References

* Rombach et al., “High-Resolution Image Synthesis with Latent Diffusion Models.”
* Ho et al., “Denoising Diffusion Probabilistic Models.”

## Author

`YOUR NAME`

AI Engineering Student interested in Computer Vision, Deep Learning and Generative AI.
