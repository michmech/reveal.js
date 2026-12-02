# Classifying images with a neural network

Imagine that we want a computer to distinguish between two kinds of black-and-white photographs:

- a person wearing sunglasses
- a person not wearing sunglasses

## 1. Turning an image into numbers

First, we reduce each photograph to a small, pixelated black-and-white image. Every pixel is represented by a number between **0 and 1**:

- **0** means completely white
- **1** means completely black
- values between 0 and 1 represent shades of grey

We then take the rows of pixels and place them one after another in a single long row. In this way, the whole image becomes a list of numbers that the neural network can process.

```text
Pixelated image                 Pixels placed in a row

0.1  0.2  0.1  0.0
0.2  0.9  0.9  0.2       →     0.1, 0.2, 0.1, 0.0, 0.2, 0.9, 0.9, 0.2, 0.3, 1.0, 1.0, 0.3 ...
0.3  1.0  1.0  0.3             
0.1  0.4  0.4  0.1
```

The pixels always appear in the same order, so a particular input always corresponds to the same position in the image.

## 2. The structure of the network

The neural network has three layers:

1. The **input layer** contains one input for every pixel.
2. The **hidden layer** contains neurons that combine information from different parts of the image.
3. The **output layer** contains one neuron representing the final decision.

```mermaid
flowchart LR
    A["Input layer<br>one input per pixel"] --> B["Hidden layer<br>combines visual features"]
    B --> C["Output neuron<br>sunglasses or no sunglasses"]
```

The output neuron produces a value between 0 and 1. A value close to 1 can mean that the network believes the person is wearing sunglasses. A value close to 0 can mean that it believes the person is not.

## 3. Making a decision

Every connection between neurons has a **weight**. These weights determine how strongly one neuron influences another.

Some combinations of dark pixels around the eyes may provide evidence for sunglasses. Dark pixels elsewhere—such as in the hair or background—may be less useful. Through its weights, the network learns which patterns should influence its decision.

The answer is not guaranteed to be correct. For example, the network might mistake shadows around the eyes for sunglasses. Its output therefore represents a prediction made with a certain level of confidence and accuracy.

## 4. Training the network

To train the network, we need many example images that have already been labelled **“sunglasses”** or **“no sunglasses.”**

At first, the weights are set to random values, so the network’s predictions are mostly unreliable. We give it a training image, allow it to make a prediction and compare that prediction with the correct label.

If the prediction is wrong, information about the error is sent backwards through the network. This process is called **backpropagation**. The weights are adjusted slightly so that the network is more likely to give the correct answer next time.

```mermaid
flowchart TD
    A["Show a labelled image"] --> B["Network makes a prediction"]
    B --> C["Compare it with the correct label"]
    C --> D["Send the error backwards"]
    D --> E["Adjust the weights"]
    E --> A
```

This process is repeated with many training images, often several times. Gradually, the weights become better at recognising the pixel patterns associated with sunglasses. Training continues until the network reaches a satisfactory level of accuracy on images it has not previously seen.