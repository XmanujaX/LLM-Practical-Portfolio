# Final Reflection: Practical Knowledge and Skills Gained

**Student Name:** Hingurala Perera
**Module:** PUSL3205

## Introduction: The Shift from Theory to Application
At the beginning of this module, my understanding of Generative AI was mostly theoretical. Looking back now, I was thinking of Large Language Models as black boxes that somehow produced text. The practical sessions have been incredibly useful and have helped me understand a great deal more of how LLMs work. This portfolio is more than just a collection of codes. It shows the various means by which modern LLMs can be integrated into applications. It demonstrates examples of Architecture, Grounding and Ethical considerations of LLMs.

## Tracing the Learning Journey

**Lab 01 & 02: Foundations and Design**
In Lab 01, I built a sentiment analysis pipeline using TF-IDF and Logistic Regression. This approach achieved good accuracy, however, it reinforced my perception that traditional machine learning approaches to NLP lack the ability to ‘understand’ natural language. Moving on to Lab 02 (FocusMate), I learned how important human-centered design really is to the development of AI applications, and how delicate the balance is between numerous ethically fragile trade-offs when designing these applications. Reflecting on and considering users’ privacy, rights and preferences prior to writing a single line of code was a unique and valuable experience in applying ethical AI.

**Lab 03: Demystifying the Engine**
Constructing the TinyStories Transformer was the most difficult lab from a technical point of view. I had to work with some techniques I was not as familiar with like, attention mechanisms and tokenization. I realized how difficult some of the underlying functionalities of the API's I use really are. Seeing the output of the model was interesting. With the loss set to 1.13, the model produced text made of words but lost coherence almost immediately. This definitely illustrated the “scaling laws” showing that a model this small can’t achieve long range logical consistency.

**Lab 04: The Cost and Power of Adaptation**
I applied QLoRA to Qwen2.5-0.5B in Lab 04. Continuously repeating the word “user” by the base model demonstrates the need for model instruction fine-tuning. After a successful run of QLoRA, the loss dropped from 2.75 to 0.10. The model learned to respond in the format requested, but there are limits to what the model can learn with small datasets. It did not learn to respond factually correct. Given more, and larger datasets, fine-tuning may lead to better results. 

**Lab 05: Grounding and Context**
The RAG pipeline lab changed the game. With the help of LangChain and Ollama to run Llama 3.2, I resolved hallucination issues by providing context. I learned that model retrieval is of equal importance to generation. Local, open source models further demonstrated to me how companies can safely protect customer data and still implement large models.

**Lab 06: The Agentic Leap and Its Fragilities**
The last lab required a significant amount of autonomy from the LLM. The agent was designed to calculate things, remember user input using SQLite, and search through the university handbook. Having the agent do SQLite to remember user input was probably the coolest part of the lab. But, it was also the most frustrating and humbling lab. The agent had problems dealing with more complex command structures. Like using the Google Calendar API, it would repeatedly give a ‘Bad Request’ error because of improperly formatted date time parameters. This once again proved the concepts of “error propagation” and “operational hallucination.” Using those tools, and others, demonstrated agents are very flexible and powerful but to use them successfully strong guardrails are required.

## Key Challenges Overcome
I've found environmental dependencies to be one of the bigger challenges with this project, especially with the APIs I was integrating. Debugging the LangChain agent’s routing decisions meant I had to frequently check the console logs. It became clear how useful it was to employ the langchain-ollama tool to capture the intermediate steps to understand an agent’s decision (i.e. `[TOOL SELECTED]`, `[TOOL ARGUMENTS]`).

## Synthesis and Connection to the Final Report
Results from these labs directly informed my final report, in which I suggested an Agentic RAG system for a patient-facing healthcare symptom checker.

 I built the RAG classifier pipeline in lab 05, which allowed me to understand the latency and privacy trade-offs of using local models. I built the agent in lab 06, which demonstrated several failures of an LLM in tool orchestration. From these two lab experiences I was able to substantiate recommendations to implement hard-coded safety guardrails to prevent potential unsafe actions of the LLM in safety critical use cases.

## Conclusion
This module changed the way I engage with AI and has enabled me to build systems that incorporate Generative AI models. It is not as simple as training a model to generate text. There are many challenging aspects, such as creating systems that are grounded and safe. Through this course, I learned how to develop more responsible AI models using cutting edge techniques such as QLoRA and agentic memory.