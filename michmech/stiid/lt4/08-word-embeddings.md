Words feel meaningful to us because we connect them with properties, situations and other words. A computer cannot begin with that intuition. A **word embedding** gives each word a position in a many-dimensional space, so that words used in similar ways tend to occupy nearby positions.

The simplest way to understand this is to build a tiny embedding by hand.

# 1 From semantic features to vectors

Imagine that we want to describe a few nouns using two semantic features: how **powerful** they are and where they fall on a simplified **female–male** scale. For *powerful*, **0** means not powerful and **5** means very powerful. On the female–male scale, **0** represents female and **5** represents male.

| Word | Powerful | Male/female |
| - | -: | -: |
| king | 4 | 5 |
| queen | 4 | 0 |
| man | 2 | 5 |
| woman | 2 | 0 |
| emperor | 5 | 5 |
| dog | 1 | 3 |

Each row is a **vector**: an ordered list of values describing one word. The vector for *king*, for example, records its scores for *powerful* and *male/female*, in that order.

This is only a teaching example. Real meanings are much richer, and deciding on the features and scores by hand is subjective. The female–male scale is deliberately simplified so that the vectors can be shown clearly in two dimensions. The table nevertheless demonstrates the central idea: a word can be represented by numerical coordinates.

# 2 Similar words in a vector space

We can imagine each feature as a direction, or **dimension**, in a space. Our example has two dimensions because it uses two features. The horizontal position represents *powerful*. The vertical position represents the female–male scale, running from female at the bottom to male at the top. Every word vector marks one point in this space. The word is therefore said to be **embedded** in the vector space.

![Word vectors using powerful and male female dimensions](library-file\:fde1_bGliZmlsZV9sMXA5bmtoVGN5dHo1UXZzQ1ctQUpR_FileDrive_b293e6fb64d081918f10db1becc9a820)

To find similar words, we compare their vectors. Vectors with similar values lie close together. In our example, *king* and *emperor* are close because both are powerful and male, although the emperor is slightly more powerful. *King* and *queen* have the same power score but are separated along the female–male dimension. *Dog* is less powerful and sits slightly toward the male end of that dimension.

You can think of the space as a map. On an ordinary map, nearby points are nearby places. In a word-vector space, nearby points are words with similar patterns of meaning or use. The **distance** between two vectors expresses how similar or different the words are.

# 3 Learning the vectors from language

Hand-made feature tables do not scale. A useful system may need vectors for hundreds of thousands of words, and human designers cannot reliably list every feature that matters.

Instead, a neural network can learn word vectors from a large collection of text. One influential approach is called **word2vec**. It is trained on a prediction task involving words that occur near one another.

For example, consider these fragments:

- “drink a cup of **tea**”

- “drink a cup of **coffee**”

- “hot **tea** with milk”

- “hot **coffee** with milk”

The words *tea* and *coffee* often appear in similar surroundings. During training, the network may try to predict a nearby word from the current word, or predict the current word from its surrounding words. Whenever its prediction is poor, the network adjusts its weights.

```mermaid
flowchart LR
    A["Words in a text"] --> B["Predict a word<br/>from its neighbours"]
    B --> C["Adjust network weights"]
    C --> D["Learned vector<br/>for each word"]
```

After many examples, the weights associated with a word become its vector. The dimensions are no longer hand-written labels such as *royal* or *powerful*. They are learned patterns distributed across many dimensions. An individual dimension may therefore be difficult to name, but the complete vector can still capture useful relationships.

The guiding principle is often summarised as: **words that occur in similar contexts tend to have similar meanings**. More precisely, the vectors capture similarity in language use. This can include topic, meaning, grammatical role and cultural associations present in the training text.

# 4 Finding similar words with learned embeddings

A trained word2vec model may give each word a vector with dozens or hundreds of dimensions. We cannot draw that space directly, but we can still measure distances inside it.

One option is ordinary straight-line distance: if two points are close in the space, their words are treated as similar.

A particularly common measure is based on the **angle** between two vectors. If two vectors point in almost the same direction, they have high **cosine similarity** and low **cosine distance**. If they point in very different directions, their cosine distance is larger.

The advantage of comparing direction is that it focuses on the pattern across the dimensions rather than simply on the overall size of the values. A model might therefore retrieve neighbours such as:

| Starting word | Possible nearby words |
| - | - |
| doctor | nurse, physician, surgeon |
| Paris | London, Rome, Berlin |
| walk | run, stroll, travel |
| violin | cello, piano, instrument |

These are plausible examples, not fixed answers. The neighbours depend on the training data, the model settings and the meaning of the word in its contexts.

# 5 Meaningful directions and vector arithmetic

Learned spaces sometimes contain consistent directions. For example, the change from *man* to *woman* may resemble the change from *king* to *queen*. If we begin with the vector for *king*, move away in the direction associated with *man*, and then move in the direction associated with *woman*, the nearest result may be *queen*.

> [!CALLOUT] 👑
>
> **Common shorthand:** king − man + woman → queen

Another classical example is:

> [!CALLOUT] 🌍
>
> **Common shorthand:** Paris − France + Italy → Rome

This does not mean that a model understands royalty, gender or geography in the human sense. Nor do these relationships work perfectly for every word. They show that regular patterns in language can become regular spatial patterns in an embedding.

# The main idea

A word embedding turns a word into a vector and places it in a multi-dimensional space. At first, we can imagine constructing the vector from hand-chosen semantic features. In practice, word2vec learns vectors automatically by training a neural network to predict word co-occurrences. Similar patterns of use produce nearby vectors, and distances—especially cosine distance—allow us to find related words. Some learned directions are regular enough to support approximate semantic analogies through vector arithmetic.

The result is a numerical representation of language that computers can compare and use, while still reflecting patterns that people can recognise as meaningful.
