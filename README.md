# Conditional Generative Models for Handwritten CAPTCHAs

Trains a Conditional GAN and a Conditional Diffusion Model on MNIST to generate synthetic handwritten digits, then compares them using FID and a downstream classifier test.

## Run order

1. 00_data_preparation.ipynb - downloads MNIST, visualizes a batch
2. 01_cGAN_training.ipynb - trains the cGAN, shows generated digit grid
3. 02_diffusion_training.ipynb - trains the diffusion model, samples digits
4. 03_evaluation.ipynb - FID comparison, real vs cGAN vs diffusion grid, downstream classifier test

## Results

- cGAN FID: 225.24
- Diffusion FID: 55.17
- Classifier trained on cGAN data: 36.4% test accuracy
- Classifier trained on diffusion data: 29.7% test accuracy

Diffusion produced more realistic and consistent samples overall based on FID and visual comparison.

Data and checkpoint files are excluded from the repo since they're large and easy to regenerate by running the notebooks in order.
