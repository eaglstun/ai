+++
title = "GAN"
summary = "Two networks trained as rivals: one forges fake images, the other tries to catch the fakes, until the forger gets good enough to fool it."
category = "Architectures"
related = ["latent-space"]
plain = "Forger vs. detective. One AI fakes convincing images, another tries to spot the fakes, and they train against each other until the forger gets so good the detective can't tell - and that's when you get realistic generated pictures."
image = "/glossary-img/gan.webp"
image_alt = "A Victorian wood-engraving: a forger at an easel painting a convincing counterfeit while a monocled inspector leans in to scrutinise it - a duel of faking and detecting."
tags = ["gan", "machine-learning", "image-generation", "latent-space", "training"]
semantic_id = "v2:NuhjwSQx8400g7HEW3oZRbz915L4ZFNt"
+++
**GAN** (Generative Adversarial Network) is a type of generative [machine learning](/glossary/machine-learning/) model,
introduced by Ian Goodfellow and colleagues in 2014, built from two neural networks set
against each other. The **generator** starts from a random vector in [latent space](/glossary/latent-space/) and
tries to produce realistic fakes (say, images). The **discriminator** is shown a mix of real
and fake samples and tries to tell them apart. They train as rivals (the generator keeps
getting better at fooling the discriminator while the discriminator keeps getting better at
catching it) until, ideally, the fakes are indistinguishable from the real thing. GANs drove
an era of photorealistic face generation (StyleGAN) and image-to-image translation, but
they're notoriously finicky to train (a common failure is _mode collapse_, where the
generator churns out the same few outputs). For general image generation they've largely been
overtaken by diffusion models, though they still shine where fast, one-shot sampling matters.
