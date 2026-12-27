RAG: Retrieva augmente generation

Technique for improving LLM outputs by integrating data retrieved from external sources.

Improving factual recall:
- Deliver more precise and contextually relevant responses

No need to extensive retraining of the model.

User query --> Retrieve relevant data --> Augmented prompt (query + similar docs) --> Generate answer --> Response

Technique named: In Context learning.

Context window size:
- Number of token limit
- Per-token price
    - Long context --> Higher API costs
- Longer completion/inference times
- Lost in the middle
    - Content in the middle may be overlooked

Why is data prep important? 
Poor quality model output: inaccurate, incomplete, or biased daa leads to misleading or incorrect responses.

Inefficient retrieval: Poorly prepared data would decrease the accuracy and precision of retrieving relevant information from knowledge base.

Chunking strategies:
- Fixes size chunking: Divide by a spescific number of tokens

Semantic chunking: 
- Chunk by sentence / paragraph/secitom
    - Leeverage punctuation ('.' or '\n')