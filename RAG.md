**1. Overview of RAG and Its Significance**

 Retrieval-Augmented Generation (RAG) is an innovative approach in natural language processing (NLP) that combines the strengths of information retrieval systems and generative language models. This hybrid model enhances the quality and relevance of generated content by incorporating relevant external information, rather than relying solely on pre-trained knowledge within the model.
 Traditional generative models like GPT are powerful in generating human-like text based on the patterns and data they were trained on. However, they have limitations, especially when dealing with specific, up-to-date, or rare information that wasn't included in their training data. On the other hand, information retrieval systems excel at fetching relevant documents or snippets from a large corpus of text, but they do not generate text or coherent responses on their own.
 **RAG** models leverage the retrieval component to fetch relevant information from a large corpus or knowledge base, and then use the generative component to integrate this information into coherent, contextually appropriate responses. This integration significantly enhances the accuracy and informativeness of the generated text, making RAG particularly useful for applications requiring up-to-date or highly specific information.

![image](https://github.com/runtimerevolution/labs/assets/112856862/e1d60d76-c543-418f-a9d6-f2fbc156181c)
Image from https://docs.llamaindex.ai/en/stable/getting_started/concepts/

**2. How RAG Differs from Standard LLMs**
 
 Standard LLMs (Large Language Models) generate text based solely on their training data and the prompts they receive. They do not have access to external databases or real-time information, which can lead to inaccuracies or outdated content. For instance, a standard LLM trained up until 2021 won't be able to provide information on events or developments that occurred after that time.
 In contrast, a RAG system dynamically incorporates relevant external information at the time of query. This means it can provide more accurate and current responses by pulling in real-time data or the latest information from a designated corpus. This retrieval step ensures that the generative process is informed by the most relevant and recent information available, thereby improving the quality and reliability of the output.

# Benefits of Combining Retrieval with Generation
1. **Improved Accuracy**: By accessing external sources, RAG systems can correct or update information that may be outdated or inaccurate in the generative model's training data.
2. **Enhanced Relevance**: Retrieval mechanisms ensure that the generated responses are directly relevant to the user's query, drawing on specific, contextual information from a large corpus.
3. **Scalability**: Instead of retraining a model to update its knowledge, a RAG system can dynamically access and use the latest data, making it easier to scale and keep up-to-date.
4. **Cost Efficiency**: Fine-tuning large models can be resource-intensive. Using a retrieval component can reduce the need for constant retraining by leveraging existing, relevant datasets.
5. **Flexibility**: RAG systems can be tailored to specific domains or applications by configuring the retrieval corpus accordingly, ensuring that the generative model is augmented with highly relevant information.
In summary, RAG represents a significant advancement in NLP by marrying the strengths of retrieval and generation. This hybrid approach addresses many of the limitations of standalone generative models, resulting in outputs that are more accurate, relevant, and up-to-date. As we delve deeper into the components and architecture of RAG systems, we'll explore how these benefits are realized in practical implementations.

# RAG Stages

  1. Loading
  2. Indexing
  3. Storing
  4. Querying
     A ****retriever**** defines how to efficiently retrieve relevant context from an index when given a query.

       **Semantic Similarity Search:** take the documents that are most similar to the query in the embedding space; you may miss out on diverse information.

       **Maximum Marginal Relevance (MMR):** we send a query in, and then we initially get back a set of responses, with 'fetch_k' being a param that we can control in order to determine how many responses we get. This is based solely on semantic similarity. From there, we then work with that smaller set of docs and optimize for not only the most relevant ones, based on semantic similarity, but also ones that are diverse. And from that set of docs, we choose a final 'k' to return to the user. 

       **SelfQuery:** useful when you get questions that aren't solely about the content that you want to look up semantically, but also include some mention of some metadata that you want to do a filter on. we use the LLM itself to split that original question into two separate things, a filter and a search term. (Most vector stores support a metadata filter)

       **Compression:** can be useful to really pull out only the most relevant bits of the retrieved passages. For example, when asking a question, you get back the whole document that was stored, even if only the first one or two sentences are the relevant parts. With compression, you can then run all those documents through a LLM and extract the most relevant segments and then pass only the most relevant segments into a final LLM call. This cames at the cost of making more calls to the LLM, but it's also really good for focusing the final answer on only the most important things.
  5. Evaluation

# RAG approaches

**Naive approach**

![image](https://github.com/runtimerevolution/labs/assets/112856862/dbe43ec5-c8e3-400c-b047-075a172a7608)

**Agent approach**

![image](https://github.com/runtimerevolution/labs/assets/112856862/e833ab3b-b597-4c76-87b2-8e5d29f05a39)

**Guardrails approach**

![image info](images/rag_guardrails.png)

**Knowledge graph approach**

![image info](images/rag_knowledge_graph.png)

Images from https://www.youtube.com/watch?v=twM_9CM_3RY

# Graph databases in a Retrieval Augmented Generation (RAG)

1. **Advantages of Graph Databases in RAG**:
   - **Context-Rich Data Storage**: Graph databases store information in nodes and edges, capturing relationships and links between data points. This additional context is valuable for RAG.
   - **Navigating Hierarchies**: Graph databases excel at representing hierarchical structures, making them suitable for scenarios where deep hierarchies need to be navigated.
   - **Hidden Connections**: Graph databases reveal hidden connections between items, which can enhance the quality of generated responses.
   - **Discovering Relationships**: Graph databases facilitate the discovery of relationships between items, aiding in generating relevant content.

2. **Use Cases for RAG with Graph Databases**:
   - **Recommendation Chatbot**:
     - Graph databases can power recommendation systems by modeling user-item interactions and capturing preferences.
     - The chatbot can provide personalized recommendations based on user queries.
     - Example: Suggesting relevant products to users based on their preferences<sup>11</sup>.
   - **AI-Augmented CRM (Customer Relationship Management)**:
     - Graph databases allow modeling complex customer relationships.
     - The chatbot can assist sales or support teams by providing context-aware responses about customer interactions.
     - Example: Understanding the history of interactions with a specific customer<sup>11</sup>.
   - **Behavior Analysis with Natural Language**:
     - Graph databases enable analyzing correlations between data points.
     - The chatbot can analyze customer behavior patterns using natural language queries.
     - Example: Identifying trends or anomalies in customer behavior based on textual descriptions<sup>11</sup>.

# Vector databases in a Retrieval Augmented Generation (RAG)

1. **Knowledge Expansion**:
   - **Scenario**: When you want to augment a large language model (LLM) with external data to improve contextuality and accuracy.
   - **Why?**: Vector databases allow efficient access to vast information, expanding the LLM's knowledge base.
   - **References**: ¹⁴

2. **Customer Support Chatbots**:
   - **Scenario**: Building chatbots that respond to customer queries.
   - **Why?**: Vector search retrieves relevant passages from a knowledge base, enhancing chatbot responses.
   - **References**: ⁵

3. **Research Literature Review**:
   - **Scenario**: Analyzing research papers to summarize developments in a field.
   - **Why?**: RAG can extract key themes from a literature database using vector search.
   - **References**: ⁵

4. **Text Summarization and Classification**:
   - **Scenario**: When summarizing or classifying text data.
   - **Why?**: Vector databases aid in retrieving relevant content for summarization or classification tasks.
   - **References**: ⁶

5. **Sentiment Analysis**:
   - **Scenario**: Analyzing sentiment in user-generated content.
   - **Why?**: Vector databases help retrieve relevant examples for sentiment analysis.
   - **References**: ⁶

# References

(1) "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" [Original paper on RAG by Facebook AI](https://arxiv.org/abs/2005.11401)

(2) "Retrieval-augmented Generation (RAG): A Comprehensive Guide" - This guide provides an in-depth look at RAG systems, explaining how they combine information retrieval with text generation. [Datastax Guide on RAG](https://www.datastax.com/guides/what-is-retrieval-augmented-generation)

(3) "RAG: How Retrieval Augmented Generation Systems Work" - This article discusses how RAG enhances generative AI and the key considerations for implementing RAG systems. [Willowtree on RAG](https://www.willowtreeapps.com/craft/retrieval-augmented-generation)

(4) "Evaluation of Retrieval-Augmented Generation: A Survey" - This survey paper provides a comprehensive evaluation of RAG systems and their impact on natural language processing. [Arxiv Survey on RAG](https://arxiv.org/abs/2405.07437)

(5) "What is RAG? - Retrieval-Augmented Generation Explained" - AWS explains the process of optimizing large language models with RAG by referencing an authoritative knowledge base. [AWS Explanation of RAG](https://aws.amazon.com/what-is/retrieval-augmented-generation/)

(6) "The Ultimate Guide to Retrieval-Augmented Generation (RAG)" - This guide explores how RAG combines retrieval-based and generation-based models to revolutionize natural language processing. [Pareto AI on RAG](https://pareto.ai/blog/retrieval-augmented-generation)
   
(7) "A Survey on Retrieval-Augmented Text Generation for Large Language Models" - This paper offers a detailed perspective on RAG from the retrieval viewpoint. [Read more](https://arxiv.org/abs/2404.10981).
   
(8) IBM Research Blog - An article explaining what RAG is and how it improves LLM-generated responses. [Read more](https://research.ibm.com/blog/retrieval-augmented-generation-RAG).

(9) Azure AI Search | Microsoft Learn - An overview of RAG and its integration with generative AI in the Azure platform. [Read more](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview).

(10) High-Level Concepts (RAG). (https://docs.llamaindex.ai/en/stable/getting_started/concepts/)

(11) RAG with a Graph database | OpenAI Cookbook.(https://cookbook.openai.com/examples/rag_with_graph_db)

(12) Improving RAG performance: Introducing GraphRAG - Lettria. (https://www.lettria.com/blogpost/improving-rag-performance-introducing-graphrag)

(13) Graph Data Models for RAG Applications - Graph Database & Analytics. (https://neo4j.com/developer-blog/graph-data-models-rag-applications/)

(14) Implementing Graph RAG with NebulaGraph. (https://www.nebula-graph.io/posts/implement_graph_rag_with_nebulagraph)