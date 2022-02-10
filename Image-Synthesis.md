# Image Synthesis With Deep Diffusion Probabilistic Models (DDPMs)

![Art](https://cdn.pixabay.com/photo/2017/11/20/02/00/fantasy-2964231_960_720.jpg)

## Background
Image synthesis is a hot topic in Machine Learning. It falls under a broader topic of generative modeling. Generative models learn the underlying data distribution so that we can synthesize new samples that seem real. For example, an image synthesis model trained on Van Gogh paintings will learn to create artworks that resemble Van Gogh's paintings.

Generative models can achieve really good results some of which may be able to fool the human eye. For example, [thispersondoesnotexist.com](https://thispersondoesnotexist.com/). 

## Benefits of DDPMs
Deep Diffusion Probabilistic Models are a new type of model that addresses the concerns of previous approaches. Some of the addressed concerns are:
 1. Mode coverage. Generative Adversarial Networks (GANs) do not cover all the modes of data distribution, especially in under-represented modes. For example, if the data had more images of white people than black the GAN may only generate white people. 
 2. Sample quality. Variational Auto-Encoders (VAEs), though they cover all modes of the data, their results lack vibrance and thus can easily be distinguished from real-world photos. 
 3. Training instability. GAN training is cumbersome as GANs are prone to instabilities. 

## How they work
Diffusion models are different from other existing approaches in that they sequentially generate samples from noise. In particular, DDPMs distort the data and turn it into noise, and then learn the reverse process. 

| ![Diffusion Process](https://lilianweng.github.io/lil-log/assets/images/DDPM.png) |
|:--:|
| <b>Image Credits - [lilianweng](https://lilianweng.github.io/lil-log/2021/07/11/diffusion-models.html)</b>|

## Results
Some of the results they have achieved 
| ![Results](https://raw.githubusercontent.com/hojonathanho/diffusion/master/resources/samples.png) |
|:--:|
| <b>Image Credits - [hojonathanho](https://github.com/hojonathanho/diffusion)</b>|
