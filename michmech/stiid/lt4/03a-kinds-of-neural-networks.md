## What kinds of neural networks exist?

A neural network is a computer system made up of many small processing units called *artificial neurons*. These neurons receive information, transform it and pass it to other neurons. Neural networks come in several forms, each suited to different kinds of data and tasks.

### Feedforward neural networks

This is the simplest common type. Information travels in one direction: from the input, through one or more hidden layers, to the output. Feedforward networks can classify data or predict a value—for example, whether an email is spam or how much a house might cost.

A network with many hidden layers is often called a *deep neural network*. The word *deep* therefore refers mainly to the number of layers.

### Convolutional neural networks

Convolutional neural networks, or CNNs, are especially good at recognising local patterns. In an image, these might be edges, shapes or parts of objects. Early layers may detect simple lines, while later layers combine them into more complex patterns such as eyes, faces or cars.

CNNs are widely used for image recognition, although they can also process audio and other data with a spatial structure.

### Recurrent neural networks

Recurrent neural networks, or RNNs, are designed for sequences. They process items one after another while retaining some information about what came before. This makes them suitable for text, speech and time-series data.

Special forms such as LSTMs were developed to help recurrent networks remember information over longer sequences. RNNs were once widely used in language technology, but they have now often been replaced by transformers.

### Transformers

Transformers process the relationships between different parts of a sequence using a mechanism called *attention*. When processing a sentence, a transformer can consider which other words are most relevant to each word, even if they are far apart.

Transformers form the basis of most modern large language models. They are also used for images, audio, video and combinations of several types of data.

### Autoencoders

An autoencoder learns to compress information and then reconstruct it. It has two main parts: an encoder creates a compact representation of the input, and a decoder tries to recreate the original data from that representation.

Autoencoders can be used to reduce the size of data, remove noise, detect unusual examples or generate new material.

### Generative adversarial networks

A generative adversarial network, or GAN, contains two networks that compete with each other. One network generates artificial examples, such as faces, while the other tries to distinguish generated examples from real ones. Through this competition, the generator gradually improves.

GANs can produce convincing images, although training them can be difficult.

### Diffusion models

Diffusion models learn to generate data by reversing a gradual process of adding noise. To create an image, for example, the model starts with random visual noise and repeatedly turns it into a more organised picture.

Many modern image-generation systems use diffusion models because they can create detailed and varied results.

### Graph neural networks

Graph neural networks process information organised as a network of connected items. These items might be people in a social network, cities connected by roads, words linked in a knowledge graph or atoms joined in a molecule.

They learn not only from the individual items but also from the relationships between them.

These categories are not completely separate. A single system may combine several kinds of neural network. The most useful distinction is therefore not simply what a network is called, but what kind of data it processes and what task it has been designed to perform.