Large Language Models
It's a neural network
- a subtype called transformer
  - its distinguishing property is attention (more about that later)

Often described as AI. But what is AI?
anything humans are good at and machines were until recently bad at
difficulty of task for machines versus humans
Moravec paradox https://en.wikipedia.org/wiki/Moravec%27s_paradox
AI effect https://en.wikipedia.org/wiki/AI_effect

wie ein Transformer aufgebaut ist
text → tokens → vectors
	→ transformer NN (schwarze magie)
    	→ vectors → nächstes tokens → text vortsetzung
https://cohere.com/llmu/what-are-transformer-models
so it's basically a next-word predictor

Tokenisation
die vorstufe zu vektoren sind tokens
https://platform.openai.com/tokenizer
jedes modell hat seinen eigenen tokenizer
1 wort == 1+ tokens
der trend geht hin zu grösseren tokens
if hosted, then you pay per token (bruchteile vom cent)

Attention
https://cohere.com/llmu/what-is-attention-in-language-models
an improvement on our n-gram next-word predictor from last week

