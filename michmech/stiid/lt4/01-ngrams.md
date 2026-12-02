# N-grams and next-word prediction

An **n-gram** is a sequence of items that occur next to one another in a text. The items are usually words, although they can also be characters.

Consider this sentence:

> The cat sat on the mat.

We can divide it into sequences of different lengths:

| Type | Length | Examples |
|---|---:|---|
| unigram | one word | *the*, *cat*, *sat* |
| bigram | two words | *the cat*, *cat sat*, *sat on* |
| trigram | three words | *the cat sat*, *cat sat on*, *sat on the* |

The letter **n** simply represents the number of items in each sequence. A bigram is therefore a two-gram, while a trigram is a three-gram.

## Counting n-grams in a corpus

A **corpus** is a large collection of texts. It might contain newspaper articles, books, websites, transcripts of conversations or documents from a particular subject area.

We can extract all the n-grams from a corpus and count how frequently each one occurs. Imagine that we find the following bigrams:

| Bigram | Number of occurrences |
|---|---:|
| *drink coffee* | 850 |
| *drink tea* | 620 |
| *drink water* | 310 |
| *drink slowly* | 25 |

These counts tell us something about how words are normally used. For example, the word *drink* is followed by *coffee* much more frequently than by *slowly*.

Larger corpora generally provide more useful statistics. However, the choice of corpus also matters. A corpus of medical documents will contain different patterns from a corpus of informal conversations.

## Building a next-word predictor

N-gram statistics can be used to predict the next word in a sentence. Suppose someone enters:

> I would like to drink …

The predictor searches its corpus for sequences beginning with these words—or, more commonly, with the last one or two words. It then examines what usually comes next:

```mermaid
flowchart LR
    A["drink"] -->|most frequent| B["coffee"]
    A -->|frequent| C["tea"]
    A -->|less frequent| D["water"]
    A -->|rare| E["slowly"]
```

Because *drink coffee* was the most frequent bigram in our imaginary corpus, the predictor might suggest **coffee** first. It could also offer **tea** and **water** as alternatives.

A trigram predictor considers two preceding words rather than one. After *drink some*, it might suggest *water*, while after *drink my*, it might suggest *coffee*. Looking at more context can improve the prediction, but longer n-grams occur less frequently. The predictor may not have encountered a particular long sequence before.

After choosing a word, the process can be repeated:

> I would like to → **drink** → **some** → **coffee**

In this way, an n-gram predictor can generate an entire sentence one word at a time. It does not need to understand the sentence in the way a person does. It simply follows patterns found in the corpus.

## N-grams as a Markov chain

This kind of predictor is an example of a **Markov chain**. A Markov chain predicts what is likely to happen next by looking at the current situation—or at a limited amount of recent history—and observing what has usually followed it in the past.

In an n-gram language model, the “current situation” consists of the most recent word or words. The model predicts the next word from superficial patterns of co-occurrence. It does not carry out a deep analysis of what motivates those patterns, such as syntax, meaning, intention or knowledge of the world.

As a result, it can often produce locally plausible sequences, but it may lose track of the larger meaning. It knows which words tend to occur together, but it does not necessarily know why.