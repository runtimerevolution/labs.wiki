**LangChain** provides a standard interface  for interacting with a wide range of Large Language Models (LLMs).
  1. Offers a variety of classes and functions designed to simplify the process of creating and handling **prompts**.
  2. Incorporates **memory modules** that enable the management and alteration of past chat conversations.
  3. Has agents that can choose which tools to utilize based on user input.
  4. Uses indexes for organizing documents in a manner that facilitates effective interaction with LLMs.
  5. While using a single LLM may be sufficient for simpler tasks, LangChain provides a standard interface and some commonly used implementations for **chaining** LLMs together for more complex applications.
     1. **LLMChain**: combines llm and prompt
     2. **Simple Sequential Chain**: Single input/output
     3. **Sequential Chain**: takes in multiple chains, where the output of one chain is the input of the next chain
     4. **Router Chain**: decides which subchain it passes to (for example we have multiple prompts for each subject and the router then decides which one is better for each user input)
