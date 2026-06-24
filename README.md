# PRODIGY_GA_04 - Image-to-Image Translation with Pix2Pix cGAN

## Objective

The objective of this project is to implement an Image-to-Image Translation model using Pix2Pix, a Conditional Generative Adversarial Network (cGAN). The model learns a mapping between paired input and target images and generates realistic output images from the given input.

## Project Overview

Pix2Pix is a deep learning framework based on Conditional GANs that performs image-to-image translation. Unlike traditional GANs that generate images from random noise, Pix2Pix uses paired datasets where each input image has a corresponding target image.

In this project, the Pix2Pix model was trained on the Facades Dataset to translate building facade labels into realistic building photographs.

## Dataset

**Dataset Used:** Facades Dataset

The dataset contains paired images:

* Input Image: Building facade labels
* Target Image: Real building photographs

The model learns the relationship between these paired images during training.

## Technologies Used

* Python
* TensorFlow
* Pix2Pix (Conditional GAN)
* Google Colab
* NumPy
* Matplotlib

## Model Architecture

### Generator

* Based on U-Net Architecture
* Converts facade labels into realistic building images
* Uses skip connections to preserve important image details

### Discriminator

* Based on PatchGAN
* Classifies generated images as real or fake
* Helps improve image quality during training

## Project Workflow

1. Load and preprocess the Facades dataset.
2. Build the Pix2Pix Generator (U-Net).
3. Build the Pix2Pix Discriminator (PatchGAN).
4. Train the model on paired facade images.
5. Generate translated images using the trained model.
6. Visualize and evaluate the generated outputs.

## Results

The Pix2Pix model successfully learned the mapping between facade labels and real building images.

### Training Output

During the initial stages of training, the generated images appeared noisy. As training progressed, the model gradually learned building structures, windows, and facade patterns.

### Generated Output

After training, the generated images resembled realistic building facades and demonstrated successful image-to-image translation.

## Files Included

* Task_04_Pix2Pix_Image_Translation.ipynb
* training_output.png
* generated_output.png
* README.md

## Applications of Pix2Pix

* Sketch to Image Generation
* Image Colorization
* Satellite-to-Map Translation
* Medical Image Enhancement
* Semantic Image Synthesis
* Building Facade Generation

## Learning Outcomes

Through this project, I learned:

* Fundamentals of Generative Adversarial Networks (GANs)
* Conditional GANs (cGANs)
* Pix2Pix Architecture
* U-Net Generator Design
* PatchGAN Discriminator
* Image-to-Image Translation
* Deep Learning using TensorFlow
* GPU-based Training in Google Colab

## Conclusion

This project demonstrates the power of Conditional GANs in image-to-image translation tasks. Pix2Pix successfully learns mappings between paired images and generates realistic outputs, making it a valuable technique for various computer vision and image synthesis applications.
