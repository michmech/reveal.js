Language modelling
Predict the probability of something in human language, given some context 
Framed as "prediction" rather than "decision" or "recognition"

01
Predicting the next word
N-grams
Markov chains

02
How to build a POS tagger
Features -> POS tags, feature engineering
Rule-based: handcoding the rules
Statistical: machine-learning the rules
Perceptron: POS tagging, https://explosion.ai/blog/part-of-speech-pos-tagger-in-python
Machine-learning the weights
Accuracy

Machine learning
Supervised learning: input --> desired output
Training data: 80/10/10

A perceptron is a neuron
One perceptron for each POS

02a
Aside: What other types of neurons are there besides perceptrons?

03
Neural network: detecting sunglasses
Machine-learning the weights
Accuracy
Input layer - hidden layer(s) - output layer
Architectures of neural network and their learning algorithms: how many neurons, layers
Deep learning: many hidden layer
All the way to transformers: LLM

03a
Aside: what kinds of neural networks exist?

08
Word embeddings
Encoding semantic features as vectors
What that can be used for: finding similar words: distance, cosine distance
Vector space, with vectors "embedded" in it.
Dimensions
Machine-learning the vectors by predicting coocurrence, the weights then become the vector: word2vec
Finding similar words
King - Man + Woman = Queen

> In word2vec, a neural network learns the vector of a word by training itself
> to predict the occurrence of the word from neighbouring words
> or to predict the occurrence of neighbouring words from the word
> and the weights of the neural network then become the vector.

09
Sentence embeddings, document embeddings
For semantic search
One way: average word vectors
Another way: "analyse" the sentence somehow eg. using the "attention" trick of transformers/LLMs
