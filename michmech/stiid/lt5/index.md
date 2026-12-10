340088-1 VO Sprachtechnologien, Informations- und Interfacedesign  
Language technology lecture 4
# Large Language Models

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

5. (LT3) Introduction to Natural Language Processing (NLP): tagging, parsing and more 
6. (LT4) Introduction to language modelling: n-grams, neural networks, embeddings <!--{.element class="grey"}-->
7. <span class="hilite">**(LT5) Large Language Models (LLMs)**</span>

Multilingual software

8. (UI1) Understanding user interfaces: what designing a good user experience is about
9. (UI2) Software localisation and globalisation: the challenge of translating on-screen text
10. (IM3) Understanding Internet technology: how the Internet works under the hood
11. (UI3) Managing multilingual websites: pitfalls to avoid on the multilingual web

---
## What is AI, anyway?
- Making machines perform tasks that normally require human intelligence.

|Usually easier for computers|Usually easier for humans|
|:---|:---|
|performing calculations|recognising faces|
|searching databases for exact matches|understanding a text|
|remembering exact information and never forgetting it|moving through an unfamiliar room without stumbling|
|following explicit rules, no matter what|handling unexpected situations, adapting to new circumstances|

---
## Moravec’s paradox (Hans Moravec, 1980s)
- Tasks people consider intellectually difficult are easy to program.
- Tasks people perform almost automatically are difficult to program.

---
## AI is a moving target
Things that used to be considered AI
- Optical character recognition
- Route planning
- Automatic spelling correction 

> "Today, AI is whatever humans are good at and machines are or until recently were bad at."  
> – someone on Mastodon

---
## What is a Large Language Model?
- It's a neural network
	- A subtype called *transformer*
  - Its distinguishing property is *attention*.
	- Processes a sequence of token and predicts the next token

---
## The attention mechanism
- The tokens (= "words") processed by an LLM are represented by *contextual embedings*.

> _She deposited money in the bank._  
> _They sat on the bank of the river._

How contextual embeddings are made:
1. You start with a normal (context-free) embedding of 'bank'.
2. You decide which other words to pay attention to.
3. You add some of their embeddings to the embedding of 'bank' 

---
## Ways to use an LLM

<div class="column">

Hosted LLM on the Internet
- Interactively through a chatbot (eg. ChatGPT)
- Programmatically through an API

</div>
<div class="column">

Running an LLM locally
- Interactively through a chatbot
- Programmatically through an API

</div>

---
## Running an LLM locally
- Software to run an LLM locally:
	- [LM Studio](https://lmstudio.ai/)
	- [Ollama](https://ollama.com/)
- Where are models usually downloaded from:
	- [Hugging Face](https://huggingface.co/)

---
## Text output from an LLM
- Plain text
	- Often Markdown
- Structured output
	- Often JSON, constrained by a JSON Schema

---
## Text output from an LLM

<div class="column">

> Leonardo da Vinci was born on 15 April 1452 in Vinci, Italy.
> He was an painter, inventor and sculptor.
> he died on 2 May 1519 in Amboise, France.

</div>
<div class="column">

```
{
	"name": "Leonardo da Vinci",,
	"birth": {
		"date": "1452-04-15",
		"place": {
			"name": "Vinci",
			"countryCode": "ITA"
		}
	},
	"death": {
		"date": "1519-05-02",
		"place": {
			"name": "Amboise",
			"countryCode": "FRA"
		}
	}
}
```

</div>

---
## Describing the size and shape of an LLM
- Number of dimensions:
	- The embedding dimensions that represent each input token
	- Example: 4,096 dimensions
- Number of layers:
	- The layers or neurons in the neural network
	- Example: 48 layers
- Number of weights/parameters:
	- The connections/edges between the neurons
	- Example: 8 billion weights
- Context size
	- How large the input can be
	- 100,000s of tokens – millions of tokens 

The bigger the parameters, the more hardware resources you need.

---
## Context size
100,000s of tokens – millions of tokens  
How many pages of text is that?
- 1 token = 1 – 0.75 words
- deutsche Normseite = 1.500 words

---
## Achtung Terminologie!

|   | "Anglo" system | "Euro" system | 
|--:|:--             |:-             |
1,000,000 | million | Million |
1,000,000,000 | billion | Milliarde |
1,000,000,000,000 |trillion | Billion|
1,000,000,000,000,000 | quadrillion | Billiarde |

---
## CPU, GPU...
- CPU ("Central Processing Unit")
	- Has (relatively) slow access to its RAM (memory)
	- Memory size: 8GB+
- GPU ("Graphics Processing Unit")
	- Optimized for matrix operations (working with vectors)
	- Has fast access to its memory (Video RAM)
	- Macs have a unified memory (shared by CPU and GPU)
  - Thousands to tens of thousands of euros
- NPU ("Neural Processing Unit")

---
## How is a transformer built?
wie ein Transformer aufgebaut ist
text → tokens → vectors
	→ transformer NN (schwarze magie)
    	→ vectors → nächstes tokens → text vortsetzung
https://cohere.com/llmu/what-are-transformer-models
so it's basically a next-word predictor

## Tokenisation
die vorstufe zu vektoren sind tokens
https://platform.openai.com/tokenizer
jedes modell hat seinen eigenen tokenizer
1 wort == 1+ tokens
der trend geht hin zu grösseren tokens
if hosted, then you pay per token (bruchteile vom cent)

# LLs have no memory
modelle sind zustandslos, haben kein gedächtnis 
drei gedächtnisebenen:
- kurzzeit: kontext
- mittelfristig: caches, zusammenfasungen
- langfristig: datenbanken, vektorendatenbanken

## Context
kontext:
- system prompt
- verlauf des chats
- dokumente
- tool-ergenbisse

## Prompting
> Common prompting techniques for LLMs
prompting
prompt engineering
prompting techniques
aaking good questions
which language to prompt in?

## Stochasticity
Deterministic versus stochastic
Temperatur: wie kreativ bei der auswahl des nachsten tokens
1 = neutral
<1 = deterministischer
1+ = mehr randomisiert/kreativ

## Measuring performance
Language-specific benchmarks
eg. Gaelic: https://eist.ed.ac.uk/en/large-language-models

## Reasoning
> What Is Reasoning in an LLM?
Like internal monologue
Token burn

## Agents
> What is an AI agent?

## Tool calling
> How tool-calling works in an LLM

## Customizing a model
Training your own model: no.
Quantisation
Fine-tuning
	Einfach weiter trainieren
	catastrophic forgetting
RAG, TAG...
Few-shot learning

## RAG
> Retrieval-Augmented Generation (RAG)
dem modell zusatzliche info geben, im kontext

## Knowledge graphs
> Using knowledge graphs with LLM prompts

## Few-shot learning
> Few-shot learning in an LLM

## LLMs: a problematic technology?
> Issues surrounding large language models
