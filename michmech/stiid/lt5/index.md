## Large Language Models
> Transformers and attention
It's a neural network
- a subtype called transformer
  - its distinguishing property is attention (more about that later)

## What is AI, anyway?
> What Is Artificial Intelligence?
Often described as AI. But what is AI?
anything humans are good at and machines were until recently bad at
difficulty of task for machines versus humans
Moravec paradox https://en.wikipedia.org/wiki/Moravec%27s_paradox
AI effect https://en.wikipedia.org/wiki/AI_effect

## How and where you use a LLM
> Three ways to use a large language model
online chatbot 
	prompt > answer
API
	structured data
all of the above: using someone else's model, tokens
run locally
	open-weight (the weights of the NN)

## Describing LLMs
> Describing the size and shape of an LLM
number of parameters = number of knoten/nodes im NN
NN = knoten und kanten, nodes and edges
jeder knoten hat ein gewicht (das wird beim training eingestellt)
je mehr parameter, desto mehr ressourcen brauche ich zum rennen

## Context size
kontextfester:
130,000 token – eine million tokens
wieviel seiten text ist das?
    1 token = 1 bis 0.75 wörter
    deutsche normseite = 1.500 wörter
achtung: million, billion: EN ≠ DE

## CPU, GPU...
CPU: has slow access to its RAM (faster than disk, but still slow)
GPU (“grafikkarte”): has fast access to its videoRAM
	- matrixoperation, vektorberechnung
    - size of vRAM
    - bandwidth of the vRAM <--> processor connection
	Macs have a unified memory (shared by CPU and GPU)
    Thousands to tens of thousands of euros
NPU: noch mehr optimalisiert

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

## Temperature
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
