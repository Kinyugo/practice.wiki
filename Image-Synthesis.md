# Image Synthesis With Deep Diffusion Probabilistic Models (DDPMs)
![Art](https://cdn.pixabay.com/photo/2017/11/20/02/00/fantasy-2964231_960_720.jpg)

Image synthesis is a hot topic in Machine Learning. It falls under a broader topic of generative modeling. Generative models learn the underlying data distribution so that we can synthesize new samples that seem real. For example, an image synthesis model trained on Van Gogh paintings will learn to create artworks that resemble Van Gogh's paintings.

Generative models can achieve really good results some of which may be able to fool the human eye. For example, [thispersondoesnotexist.com](https://thispersondoesnotexist.com/). 

Deep Diffusion Probabilistic Models are a new type of model that addresses the concerns of previous approaches. Some of the addressed concerns are:
 1. Mode coverage. Generative Adversarial Networks (GANs) do not cover all the modes data distribution especially in under-represented modes. For example, if the data had more images of white people than black the GAN may only generate white people. 
 2. Sample quality. Variational Auto-Encoders (VAEs), though they cover all modes of the data, their results lack vibrance and thus can easily be distinguished from real world photos. 
 3. Training instability. GAN training is cumbersome as GANs are prone to instabilities. 