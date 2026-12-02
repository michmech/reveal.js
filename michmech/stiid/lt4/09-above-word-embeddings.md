# From word embeddings to sentence and document embeddings

A word embedding represents the meaning of a word as a point in a multidimensional space. The same basic idea can be extended to larger pieces of text. An entire sentence, paragraph or document can also be represented by a single point in such a space.

## Combining word embeddings

One simple method is to combine the embeddings of all the words in a sentence. For example, the sentence:

> The child is playing in the garden.

contains embeddings for *child*, *playing*, *garden* and the other words. These can be blended into a single sentence embedding—a kind of summary of their combined meaning.

This works surprisingly well for some purposes, but it loses important information. The sentences:

> The dog chased the cat.  
> The cat chased the dog.

contain almost exactly the same words, but they describe different events. Simply blending their word embeddings may make the two sentences appear too similar.

## Creating a sentence embedding

Modern systems therefore consider the sentence as a whole. A language model processes the words in context, paying attention to their order and to the relationships between them. It then produces one embedding intended to represent the meaning of the complete sentence.

```mermaid
flowchart LR
    A["The cat chased the dog"] --> B["Language model"]
    B --> C["One sentence embedding"]
```

The model can be trained using examples of sentences that have similar or different meanings. For instance, these two sentences should receive nearby embeddings:

> The train was delayed.  
> The train arrived late.

This sentence should be placed farther away:

> The train arrived early.

Through many such examples, the model learns to place sentences with similar meanings close together in the embedding space—even when they use different words.

## Creating a document embedding

A short document can be processed in much the same way as a sentence. The model reads the complete text and creates one embedding that summarises its overall meaning.

Longer documents are more difficult. They may discuss several topics, and they may be too long for the model to process at once. A common solution is to divide the document into smaller chunks, such as paragraphs or sections. An embedding is created for each chunk, and these embeddings are then combined or stored separately.

```mermaid
flowchart TD
    A["Long document"] --> B["Introduction"]
    A --> C["Main section"]
    A --> D["Conclusion"]
    B --> E["Chunk embedding"]
    C --> F["Chunk embedding"]
    D --> G["Chunk embedding"]
```

Keeping separate chunk embeddings is often more useful than reducing the entire document to one point. If somebody asks a question about a small detail, a search system can find the relevant paragraph directly instead of merely identifying the document as generally related.

## What are these embeddings used for?

Sentence and document embeddings make it possible to compare texts by meaning rather than by matching exact words. They are commonly used to:

- find documents related to a search question
- identify similar or duplicate texts
- group documents by topic
- recommend related articles
- retrieve useful passages for a chatbot
- compare texts written in different languages

An embedding does not preserve every fact or every sentence in a document. It is better understood as a compact representation of meaning—one designed to make texts easy to compare and organise.