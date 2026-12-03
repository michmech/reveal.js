340088-1 VO Sprachtechnologien, Informations- und Interfacedesign  
Language technology lecture 4
# Introduction to language modelling: n‑grams, neural networks, embeddings

---
## We are here
0. Introductory lecture <!--{.element class="grey"}-->

Foundational technologies

1. (LT1) How computers represent characters: ASCII, Unicode and everything in between <!--{.element class="grey"}-->
2. (LT2) Working with text: going above the level of character encoding <!--{.element class="grey"}-->
    <div>(LT2A) From spellcheckers to AI writing assistants</div>
3. (IM1) Formats for structuring text: from plain text to XML <!--{.element class="grey"}-->
4. (IM2) Managing data: XML, JSON, YAML, databases and knowledge graphs <!--{.element class="grey"}-->

A dive into NLP and AI

5. (LT3) Introduction to Natural Language Processing (NLP): tagging, parsing and more <!--{.element class="grey"}-->
6. <span class="hilite">**(LT4) Introduction to language modelling: n-grams, neural networks, embeddings**</span>
7. (LT5) Large Language Models (LLMs): understanding how they do what they do

Multilingual software

8. (UI1) Understanding user interfaces: what designing a good user experience is about
9. (UI2) Software localisation and globalisation: the challenge of translating on-screen text
10. (IM3) Understanding Internet technology: how the Internet works under the hood
11. (UI3) Managing multilingual websites: pitfalls to avoid on the multilingual web

---
Revision
## NLP tasks

<div class="column">

- Low-level tasks
  - Language indentification
  - Tokenisation
  - Lemmatisation
  - Part-of-speech tagging
  - Parsing
  - Co-reference resolution
  - Word-sense disambiguation

</div>
<div class="column">

- High-level tasks
  - Named entity recognition
  - Sentiment analysis
  - Topic modelling
  - Intent recognition
  - Hate speech detection
  - Spam detection
  - Bias detection

</div>

---
## Language modelling
- N-grams
- Neurons
- Neural networks
- Word embeddings

---
## Language modelling
- Predict the most likely something, given some context. Examples:
  
  |The context| |What's being predicted|
  |:-----|:-|:-----|
  |A few words at the end of an unfinished text|→|The next word|
  |The current word plus a few neighbouring words|→|The word's part-of-speech tag|
  |A product review|→|Its sentiment: positive/negative|
  |A prompt|→|A response to the prompt|

- Framed as *prediction* (of what a human would conclude) rather than *decision* or *recognition*.

---
Case study 1
## Building a next-word predictor
> I would like to drink...

---
## N-grams
> The cat sat on the mat.

- Unigrams:  
  `["the", "cat", "sat", "on", "the", "mat"]`
- Bigrams:  
  `["the cat", "cat sat", "sat on", "on the", "the mat"]`
- Trigrams:  
  `["the cat sat", "cat sat on", "sat on the", "on the mat"]`

---
## Counting n-grams

| Bigram | Number of occurrences |
|:---|---:|
| *drink coffee* | 850 |
| *drink tea* | 620 |
| *drink water* | 310 |
| *drink slowly* | 25 |

---
## Predicting the next word
> I would like to drink...

| Bigram | Number of occurrences |
|:---|---:|
| *drink coffee* | 850 |
| *drink tea* | 620 |
| *drink water* | 310 |
| *drink slowly* | 25 |

---
## N-gram language models
- Predict the next word from superficial patterns of co-occurrence.
- Know which words tend to occur together, do not know why.
- Do not carry out a deep analysis of what motivates the co-occurrence: syntax, meaning, intention...
- Often produce locally plausible sequences.
- May lose track of the larger meaning.

---
Case study 2
## Building a part-of-speech tagger
> **The** _determiner_ **small** _adjective_ **dog** _noun_ **barks** _verb_ **loudly** _adverb_

---
## Rule-based approach: writing the rules by hand

| Clue | Possible rule |
|:---|:---|
| The word is **the**, **a** or **an** | It's a determiner |
| The word ends in **-ly** | It's an adverb |
| The word ends in **-ed** | It's a verb |
| The previous word is a determiner | It's a noun or an adjective |
| The word is **can** and the previous tag is a pronoun | It's a verb |
| The word is **can** and the previous tag is a determiner | It's a noun |

> I **can** swim. → verb  
> The **can** fell. → noun
<!--{.element class="fragment"}-->

---
## Statistical approach: learning from tagged examples
You have:
- A corpus of manually POS-tagged sentences.
- A list of features that may or may not be useful as clues, such as:
    - the current word
    - its first letter
    - its final three letters
    - the previous and following words
    - the endings of nearby words
    - the two preceding predicted POS tags
    - combinations such as the preceding tag and the current word

---
## Learning to predict that a word is a verb

<div class="r-stack">
    <div style="background-color: #ffffff">
        <img src="perceptron-pos-tagger-00.svg" style="width: 75%"/>
    </div>
    <div class="fragment" style="background-color: #ffffff">
        <img src="perceptron-pos-tagger-01.svg" style="width: 75%"/>
    </div>
    <div class="fragment" style="background-color: #ffffff">
        <img src="perceptron-pos-tagger-02.svg" style="width: 75%"/>
    </div>
</div>

---
## What have we learned?
- **Feature engineering**
    - Deciding which features *may* be important
- **Machine learning**
    - Letting the machine figure out which features actually are important

---
## Machine learning
- Typically: from manually labelled training data ("gold standard"). 
- Happens in cycles ("epochs") until the accuracy stops improving.
- Accuracy will almost never be 100%.
- The result is a set of **weights**.

---
## Training data
- 80% for training
- 10% for validation
- 10% for testing

---
<div class="column">

## Rule-based language models
- Writing the rules by hand
- Advantages:
    - Human-interpretable rules
    - Nearly 100% accuracy in narrow domains
- Disadvantages:
    - Low accuracy on real-world content

</div>
<div class="column">

## Statistical language models
- Letting the machine figure it out
- Disadvantages:
    - Human-uninterpretable weights
    - Never quite 100% accurate
- Advantages:
    - Scales well to real-world content

</div>

---
## A neuron
![](perceptron-pos-tagger-02.svg) <!--{.element style="width: 75%"}-->

---
## A neuron
![](neuron.jpg) <!--{.element style="width: 75%"}-->

---
## A neuron
![](perceptron.svg)

---
## A neural network
![](neural-network.png) <!--{.element style="width: 55%"}-->

---
Case study 3
## Classifying images

![](sunglasses.png) <!--{.element style="width: 50%"}-->

---
## Image pixels as input to a neural network
```text
Pixelated image                 Pixels placed in a row

0.1  0.2  0.1  0.0
0.2  0.9  0.9  0.2       →     0.1, 0.2, 0.1, 0.0, 0.2, 0.9, 0.9, 0.2, 0.3, 1.0, 1.0, 0.3 ...
0.3  1.0  1.0  0.3             
0.1  0.4  0.4  0.1
```

---
## Image classification neural network
![](sunglasses.svg) <!--{.element style="width: 75%"}-->

---
## Training the network
You have:
- A dataset of manually labelled images
- A neural network with with randomly intialised weights

Repeat until performance stops improving:
1. Make a prediction
2. Was the prediction correct?
    - Yes: Great.
    - No: Adjust the weights.

---
## Architectures of neural networks
- Feedforward neural networks (= our image classifier)  
    .  
    .  
    .  
    .  
- Transformers (= LLMs)

---
## Deep learning
A neural network is generally called deep if it has more than one hidden layer.
- Small networks: 2–5 hidden layers  
- Many practical models: 5–50 hidden layers  
- Large image or language models: dozens or hundreds of layers
Also, “layer” can be counted differently across architectures.

---
## How many neurons?

<div class="column">

Large Language Models
- Hundreds of thousands to several million neurons
- Billions or hundreds of billions of connections

</div>
<div class="column">

Human brain
- 86 billion neurons
- 100 trillion connections

</div>

---
Case study 4
## Finding similar words

---
## From semantic features to vectors

| Word | How powerful? | Male/female? |
| :- | :- | :- |
| king | 4 | 2 |
| queen | 4 | 0 |
| man | 2 | 2 |
| woman | 2 | 0 |
| emperor | 5 | 2 |
| dog | 1 | 1 |

---
## From semantic features to vectors
![](medieval.png) <!--{.element style="width: 75%"}-->

---
## Vectors, vector spaces, embeddings
- You have an *n*-dimensional space.
- Every word is *embedded* as a point in this space
    - Alternatively, as a *vector* going from the origin to that point
- Word similarity is measured by *distance* between the points/vectors
    - Simple straight-line distance
    - Cosine of the angle between the vectors
        - 0 = distant
        - 1 = similar

---
## The distributional hypothesis
Words that occur in similar contexts tend to have similar meanings
> - “drink a cup of **tea**”
> - “drink a cup of **coffee**”
> - “hot **tea** with milk”
> - “hot **coffee** with milk”

---
## word2vec
1. Train a neural network to predict the occurence of a word, given some context
2. The weights of the neural network become the word's vector.
    - Vectors typically have hundreds of dimensions.
    - The dimensions do not have human-interpretable meanings.

---
## Vector arithmetic
- king − man + woman → queen
- Paris − France + Italy → Rome

---
## Sentence embeddings
Finding similar sentences
- Similar:
    > The train was delayed.  
    > The train arrived late.
- Distant:
    > The train arrived early.

---
## Document embeddings
Finding similar (parts of) documents

![](document-embeddings.png) <!--{.element style="width: 75%"}-->

---
## Multilingual embeddings
- Words/sentences/documents from many languages are mapped into a single shared vector space.
- Semantically similar words/sentences/documents sit close together regardless of language.

---
## Language modelling
- N-grams
- Neurons
- Neural networks
- Word embeddings

---
## Recommended reading

‘Künstliche Intelligenz verstehen: Eine spielerische Einführung’  
https://www.rheinwerk-verlag.de/kuenstliche-intelligenz-verstehen-eine-spielerische-einfuehrung/
- Chapter 2 'Texte bauen mit Markow'
- Chapter 10 'Neuronale Netze'
- Subchapter 14.3 'Worteinbettungen'

![book cover](kiv.png)

---
## Recommended reading

‘Machine translation for everyone’   
https://langsci-press.org/catalog/book/342
- Chapter 7 'How neural machine translation works'

![book cover](dorothy.png)

---
## Recommended reading

- Michael Nielsen (2015) 'Neural Networks and Deep Learning'  
  https://nielsensdeeplearningbook.org/book/  
  especially chapter 1 for an introduction to neural networks

- 'The Artificial Intelligence Wiki'  
  https://wiki.pathmind.com/

- Lena Voita's NLP Course  
  https://lena-voita.github.io/nlp_course  
  sections on 'Word Embeddings' and 'Language Modeling' (n-grams, neural networks)

---
## That’s it, see you next week!
