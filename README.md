# Google generative AI 5 days intensive agents course

* general agent arch ![alt text](images/agent_arch.png)

Primary tool types that google models are able to interact with

    * Extensions 
    * Functions
    * Data Stores

Extension: describes the task at hand to the agent. They provide a way for agents to perceive, interact, and influence the outside world in a myriad of ways. The selection and invocation of these Extensions is guided by the use of Examples, all of which are defined as part of the Extension configuration ![alt text](images/extension.png)
* example of extensions ![alt text](images/extensions_examples.png)

Functions
    
    * A model outputs a Function and its arguments, but doesn’t make a live API call.
    * Functions are executed on the client-side, while Extensions are executed on the agent-side

* example of functions ![alt text](image.png)

Data stores: allow developers to provide additional data in its original format to an agent,
eliminating the need for time-consuming data transformations, model retraining, or fine-
tuning (RAG)

![alt text](images/ds_rag.png)