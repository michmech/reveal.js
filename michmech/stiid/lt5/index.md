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

5. (LT3) Introduction to Natural Language Processing (NLP): tagging, parsing and more <!--{.element class="grey"}-->
6. (LT4) Introduction to language modelling: n-grams, neural networks, embeddings <!--{.element class="grey"}-->
7. <span class="hilite">**(LT5) Large Language Models (LLMs)**</span>

Multilingual software

8. (UI1) Understanding user interfaces: what designing a good user experience is about
9. (UI2) Software localisation and globalisation: the challenge of translating on-screen text
10. (IM3) Understanding Internet technology: how the Internet works under the hood
11. (UI3) Managing multilingual websites: pitfalls to avoid on the multilingual web

---
## Agenda for today
- What is "AI"?
- What is an LLM?
- Accessing and using LLMs 
- Describing LLMs
- What happens inside an LLM?
- Prompt engineering
- Beyond prompting
- Customizing an LLM
- LLMs: a problematic technology?  

---
## What is AI, anyway?
Making machines perform tasks that normally require human intelligence.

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
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM?
- Accessing and using LLMs 
- Describing LLMs
- What happens inside an LLM?
- Prompt engineering
- Beyond prompting
- Customizing an LLM
- LLMs: a problematic technology?  

---
## What is a Large Language Model?
- It's a neural network.
  - A subtype called *transformer*.
  - Its distinguishing property is *attention*.
  - Processes a sequence of token and predicts the next token.

---
## The attention mechanism
- The tokens (= "words") processed by an LLM are represented by *contextual embedings*.

> _She deposited money in the **bank**._  
> _They sat on the **bank** of the river._

How contextual embeddings are made:
1. You start with a normal (context-free) embedding of 'bank'.
2. You decide which other words to pay attention to.
3. You add some of their embeddings to the embedding of 'bank' 

---
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM? <!--{.element class="grey"}-->
- Accessing and using LLMs 
- Describing LLMs
- What happens inside an LLM?
- Prompt engineering
- Beyond prompting
- Customizing an LLM
- LLMs: a problematic technology?  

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
- The models you download are usually made smaller by *quantisation*.
  - The precision of the weights is decreased.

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
> He died on 2 May 1519 in Amboise, France.

</div>
<div class="column">

```
{
  "name": "Leonardo da Vinci",
  "professions": [
    "painter",
    "inventor",
    "sculptor"
  ],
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
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM? <!--{.element class="grey"}-->
- Accessing and using LLMs <!--{.element class="grey"}-->
- Describing LLMs
- What happens inside an LLM?
- Prompt engineering
- Beyond prompting
- Customizing an LLM
- LLMs: a problematic technology?  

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

The bigger these numbers, the more hardware resources you need.

---
## Context size
- 100,000s of tokens – millions of tokens
- How many pages of text is that?
  - 1 token = 1 – 0.75 words
  - 1 deutsche Normseite ~= 1.500 characters ~= 250 words
  - therefore: 400 pages – thousands of pages
- Very long context
  - → high token burn
  - → potential *position bias*.

---
## Achtung!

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
- GPU ("Graphics Processing Unit", "graphics card")
  - Optimized for matrix operations (working with vectors)
  - Has fast access to its memory (Video RAM)
  - Macs have a unified memory (shared by CPU and GPU)
  - Thousands to tens of thousands of euros
- NPU ("Neural Processing Unit")

---
## Measuring LLM performance
![](scoreboard.png) <!--{.element style="width: 75%"}-->

From: https://eist.ed.ac.uk/en/large-language-models

---
## Stochasticity
- **Deterministic**
  - Same input → same output
- **Random**
  - Same input → randomly different output
- **Stochastic**
  - Same input → random but similar output

LLMs are stochastic.

---
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM? <!--{.element class="grey"}-->
- Accessing and using LLMs <!--{.element class="grey"}-->
- Describing LLMs <!--{.element class="grey"}-->
- What happens inside an LLM?
- Prompt engineering
- Beyond prompting
- Customizing an LLM
- LLMs: a problematic technology?  

---
## How is a transformer built?
1. input text
2. tokens
3. vectors
4. **transformer**
5. vector
6. next token

---
## Tokenisation
- One word = one or more tokens
- Each model tokenizes differently
  - Example: https://platform.openai.com/tokenizer

In a hosted LLM, you pay per token (fractions of a cent)
- Input tokens
  - Example: $1 per million tokens
- Output tokens (incl. reasoning tokens)
  - Example: $5 per million tokens

---
## LLM "memory"
- An LLM is *stateless*
  - Does not remember anything from each prompt-response interaction
- How they simulate *statefulness*:
  - Include the entire chat history in the context
    - Chatbots always do this.
  - Include a summary of previous chats in the context
    - Some chatbots probably do this.
  - Store revelant facts from previous chats in an external database
    - Give the LLM a tool through which it can query the database if it decides it needs to.

---
## Things context can contain
- System prompt
- User prompt
- Chat history
- Documents, images, files...
- Tool results

All of this is tokenised and has to fit in the context window. 

---
## LLM misbehaviour
- Prompt injection
- Hallucinations

---
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM? <!--{.element class="grey"}-->
- Accessing and using LLMs <!--{.element class="grey"}-->
- Describing LLMs <!--{.element class="grey"}-->
- What happens inside an LLM? <!--{.element class="grey"}-->
- Prompt engineering
- Beyond prompting
- Customizing an LLM
- LLMs: a problematic technology?  

---
## Prompting
- A **prompt**
  - The instruction or question you give to a LLM.
- **Prompt engineering**
  - Designing your prompt so that the model is more likely to produce a useful answer.

---
## 1. Give a clear and specific instruction

Vague prompts leave many decisions to the model.

**Vague prompt:**

> Write something about renewable energy.

**More specific prompt:**

> Write a two-paragraph introduction to renewable energy for secondary-school students. Explain solar and wind power in simple language.

The second prompt identifies the topic, audience, length and level of detail.

---
## 2. Provide relevant context

An LLM cannot automatically know the background to your request. Supplying the necessary context helps it interpret the task correctly.

> I am organising a one-day conference for university lecturers. Write a friendly email reminding the speakers to submit their slides. The deadline is Friday.

If you want the model to work with a particular text or set of facts, include that material in the prompt or attach it as a document.

---
## 3. Specify the desired format

You can describe how the answer should be organised.

> Summarise this report in five bullet points. Then list three recommended actions in a table with the columns “Action”, “Cost” and “Expected benefit”.

Possible formats include paragraphs, lists, tables, dialogues, lesson plans, email messages and step-by-step instructions.

---
## 4. Assign a role or perspective

Giving the model a role can help establish an appropriate vocabulary, focus and tone.

> Act as a museum guide. Explain this painting to visitors who know very little about art history.

A role does not give the model genuine professional qualifications. Asking it to “act as a doctor” does not make its medical advice reliable.

---
## 5. Give examples

If the required style or format is difficult to describe, demonstrate it. This is sometimes called **few-shot prompting**.

> Rewrite the sentences in plain English.
> 
> Example: “We anticipate precipitation” → “We expect rain.”  
> Example: “Please indicate your preferred option” → “Tell us which option you prefer.”
> 
> Now rewrite: “The meeting will commence at approximately noon.”

Examples are particularly useful for classification, translation, editing and consistently formatted output.

---
## 6. Ask for minimalistic output

> Translate the following sentence from English into Swedish:  
> “The meeting will commence at approximately noon.”  
> Output the translated sentence only.

---
## 7. Refine the result through conversation

The first answer does not have to be final. You can give feedback such as:

- make it shorter;
- use a less formal tone;
- explain the second point more clearly;
- replace the technical terms with everyday language;
- keep the structure, but add an example.

This iterative approach is often more effective than trying to create one enormous, perfect prompt.

---
## Which language should you prompt in?
Rule of thumb:
- English for factual stuff.
- In-language for language work. 

---
## Temperature
- A setting available in some LLMs
- How creative (= random) the selection of the next token should be
  - 1 = neutral
  - <1 = more deteministic
  - 1+ = more random/creative

---
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM? <!--{.element class="grey"}-->
- Accessing and using LLMs <!--{.element class="grey"}-->
- Describing LLMs <!--{.element class="grey"}-->
- What happens inside an LLM? <!--{.element class="grey"}-->
- Prompt engineering <!--{.element class="grey"}-->
- Beyond prompting
- Customizing an LLM
- LLMs: a problematic technology?  

---
## Reasoning
- A feature of some LLMs
- The LLM generate intermediate text to "prompt itself"
- Like a person's internal monologue
- Warning: this burns tokens!

<div class="column">

> **What is the capital of Ireland?**  
> Dublin.

</div>
<div class="column">

> **A meeting starts at three o’clock and lasts ninety minutes. When does it finish?**  
> The meeting starts at three. Ninety minutes is one hour and thirty minutes. One hour after three is four, and another thirty minutes makes half past four.

</div>

---
## Tool calling
1. **The user makes a request.**  
    For example: “What meetings do I have tomorrow?”
2. **The model selects a suitable tool.**  
    It recognises that it needs access to a calendar rather than relying on its general knowledge.
3. **The model calls the tool and gets its result.**  
    A calendar service retrieves the relevant events and returns the results.
4. **The model interprets the results.**  
    It turns the calendar data into a clear, natural-language answer for the user.

---
## Model Context Protocol (MCP)
- A standardised way (an "API") of making *tools* available to an LLM.
- You build an LLM-friendly tool by making it available as an *MCP server*.

---
## Agents

<div class="column">

- Chatbot:
  - Responds to a prompt.
  - Each prompt-response interaction is short.
  - Has no long-term memory.

</div>
<div class="column">

- Agent:
  - Plans its own steps to achieve a goal.
    - The steps may involve tool calling or interaction with a human.
  - Typically runs for a long time and/or in a loop.
  - Can have some form of memory to keep track of earlier actions, information retrieved, and progress.

</div>

---
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM? <!--{.element class="grey"}-->
- Accessing and using LLMs <!--{.element class="grey"}-->
- Describing LLMs <!--{.element class="grey"}-->
- What happens inside an LLM? <!--{.element class="grey"}-->
- Prompt engineering <!--{.element class="grey"}-->
- Beyond prompting <!--{.element class="grey"}-->
- Customizing an LLM
- LLMs: a problematic technology?  

---
## Customizing an LLM
- Training your own
  - Not for you unless you have a data centre in your garage.
- Fine-tuning
  - Continues the training with more data
  - Can lead to *catastrophic forgetting* of previously learned stuff.
- Retrieval-Augmented Generation (RAG)
	- RAG from knowledge graphs
- Few-shot learning

---
## Retrieval-Augmented Generation (RAG)
Adding into the context some externally retrieved info the model needs.

Example
1. A university has a database containing its regulations, course descriptions and student handbooks.
2. A student asks a chatbot: “How many credits do I need to graduate?”.
3. **Either:** the system finds\* relevant passages and adds them into the LLM's prompt.  
  **Or:** the LLM decides to call a tool*\* to find the relevant passages, and adds them into its own context.
4. The LLM formulates an answer.

\* Typically with the help of *document embeddings*.  
\** Typically through the MCP protocol.

---
## RAG from knowledge graphs
![](marie-curie.png) <!--{.element style="width: 75%"}-->

---
## Few-shot learning

System prompt:
> **Comment:** The staff were extremely helpful.  
> **Classification:** Positive
> 
> **Comment:** The parcel arrived three days late.  
> **Classification:** Negative
> 
> **Comment:** The shop closes at six o’clock.  
> **Classification:** Neutral

User prompt:
> **Comment:** The product works much better than I expected.  
> **Classification:**

---
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM? <!--{.element class="grey"}-->
- Accessing and using LLMs <!--{.element class="grey"}-->
- Describing LLMs <!--{.element class="grey"}-->
- What happens inside an LLM? <!--{.element class="grey"}-->
- Prompt engineering <!--{.element class="grey"}-->
- Beyond prompting <!--{.element class="grey"}-->
- Customizing an LLM <!--{.element class="grey"}-->
- LLMs: a problematic technology?  

---
## LLMs: a problematic technology?
- Ethical issues
- Economic issues
- Environmental issues
- Copyright issues

---
## Ethical issues
- LLMs may reproduce stereotypes, prejudices and factual errors found in their training data.
- Their answers can sound confident even when they are incorrect.
- They can be used to create misinformation, impersonate people or produce convincing fraudulent messages.

---
## Economic issues
- LLMs may reduce demand for existing jobs or change what workers are expected to do.
- The benefits may also be distributed unevenly.
  - Only a small number of well-funded companies can afford the computing infrastructure.

---
## Environmental issues
- Training and operating LLMs requires powerful data centres.
  - These consume electricity and require cooling.  
    → Carbon emissions.
    → Water consumption.
- A single request has a relatively small impact.
  - But millions of people making requests every day  
    → significant combined demand.

---
## Copyright issues
- LLMs are trained on books, websites, images and other copyrighted works.
  - There is an ongoing debate about whether using this material requires permission or payment.
- Who — if anyone — owns content created by a machine?

---
## Responsible use of LLMs
- Don't use an LLM when another too will do. Examples:
  - Internet search
  - Calculation
  - Translation (?)
- Disclose your use of LLM

---
## Agenda for today
- What is "AI"? <!--{.element class="grey"}-->
- What is an LLM? <!--{.element class="grey"}-->
- Accessing and using LLMs <!--{.element class="grey"}-->
- Describing LLMs <!--{.element class="grey"}-->
- What happens inside an LLM? <!--{.element class="grey"}-->
- Prompt engineering <!--{.element class="grey"}-->
- Beyond prompting <!--{.element class="grey"}-->
- Customizing an LLM <!--{.element class="grey"}-->
- LLMs: a problematic technology? <!--{.element class="grey"}-->

---
## Recommended reading
'Developing AI literacy for translation'  
https://paperhive.org/documents/items/jpQw4KNpFOw
- Chapter 6: Understanding LLMs
- Chapter 12: Prompting

![book cover](dal.png)

---
## Recommended reading
‘Künstliche Intelligenz verstehen: Eine spielerische Einführung’  
https://www.rheinwerk-verlag.de/kuenstliche-intelligenz-verstehen-eine-spielerische-einfuehrung/
- Subchapter 14.8: Transformers

![book cover](../lt4/kiv.png)

---
## Recommended reading
- Cohere LLM University  
  https://cohere.com/llmu

- IBM Guide to AI  
  https://www.ibm.com/think/topics/ai-guide

---
## That’s it, see you next week!

