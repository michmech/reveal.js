# Building a Simple Part-of-Speech Tagger

A part-of-speech tagger labels each word in a sentence according to its grammatical role:

> **The** _determiner_ **small** _adjective_ **dog** _noun_ **barks** _verb_ **loudly** _adverb_

How can a computer decide which label to use? We can either write the decision rules ourselves or allow a machine-learning system to learn from examples.

## Approach 1: Writing the Rules by Hand

A simple tagger can look for superficial clues about each word. For example:

| Clue | Possible rule |
|---|---|
| The word is **the**, **a** or **an** | label it as a determiner |
| The word ends in **-ly** | label it as an adverb |
| The word ends in **-ed** | label it as a verb |
| The previous word is a determiner | the current word may be a noun or adjective |
| The previous tag is a pronoun | **can** is probably a verb |
| The previous tag is a determiner | **can** is probably a noun |

The last two rules help distinguish between these sentences:

> I **can** swim. → verb  
> The **can** fell. → noun

The tagger could process a sentence from left to right. When it reaches a word, it might consider:

- the identity of the word
- its beginning or ending
- whether it contains digits or a capital letter
- the preceding and following words
- the tags already assigned to preceding words

These clues are useful, but they are unreliable. Not every word ending in **-ly** is an adverb: **friendly** is usually an adjective. Not every word ending in **-ed** is functioning as a verb: in **an experienced teacher**, the word **experienced** acts like an adjective.

Rules also interact. Their author must decide which rule takes priority, anticipate numerous exceptions and continually add new rules. Even then, a rule set written for newspaper articles may perform badly on conversations, social-media posts or specialised texts.

## Approach 2: Learning from Tagged Examples

Matthew Honnibal’s tagger follows a different approach. It learns from a corpus in which humans have already labelled every word with its correct part of speech. During training, the tagger hides each label, tries to predict it and then compares its prediction with the correct answer. [Explosion](https://explosion.ai/blog/part-of-speech-pos-tagger-in-python)

The human author still has an important job: deciding which kinds of clues—or **features**—the tagger should examine. The features used in the article include:

- the current word
- its first letter
- its final three letters
- the previous and following words
- the endings of nearby words
- the two preceding predicted POS tags
- combinations such as the preceding tag and the current word

Words are converted to lower case, while years and other numbers receive special representations. The tagger also memorises frequent words that almost always have the same tag. This allows many easy cases to be handled immediately. [Explosion](https://explosion.ai/blog/part-of-speech-pos-tagger-in-python)

The human chooses which features are available, but does not write rules saying exactly how they should be combined. The machine-learning algorithm learns how much importance—or **weight**—to give each feature.

```mermaid
flowchart LR
    A["Tagged example"] --> B["Extract features"]
    B --> C["Predict a POS"]
    C --> D{"Correct?"}
    D -->|No| E["Adjust feature weights"]
    D -->|Yes| F["Continue"]
    E --> F
```

Suppose the tagger incorrectly labels **walked** as a noun. It increases the influence of features that support the correct verb label and reduces the influence of features that supported the incorrect noun label. It repeats this process over the training corpus several times, seeing the sentences in different orders. Finally, it averages the weights learned during training, which makes the resulting tagger more stable. [Explosion](https://explosion.ai/blog/part-of-speech-pos-tagger-in-python)

When tagging new text, the system moves from left to right and commits to one tag at a time. Earlier predictions therefore become clues for later predictions. This is fast, but an early error can sometimes influence the words that follow.

## The Perceptron

Behind each POS prediction is a simple machine-learning device called a **perceptron**, an early type of artificial neuron.

Each active feature supplies an input: perhaps *the word ends in -ed*, *the previous word is the*, or *the preceding tag is a pronoun*. The perceptron gives these inputs different weights and combines them into a score. In a POS tagger, scores are produced for the possible tags, and the tag with the strongest score wins.

The human therefore decides **what evidence the tagger is allowed to inspect**. By learning from correctly tagged examples, the perceptron decides **how strongly each piece of evidence should influence the result**.