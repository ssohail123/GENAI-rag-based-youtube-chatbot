# RAG Pipeline with LangChain and FAISS

This project demonstrates a Retrieval-Augmented Generation (RAG) pipeline using LangChain, OpenAI, and FAISS. Below is a step-by-step explanation of the approach and the reasoning behind each component.

## 1. Loading the Text (Loader)
I used a loader to fetch the transcript from a YouTube video. The loader is responsible for extracting raw text data, which serves as the foundation for all downstream processing. In this case, the `youtube-transcript-api` was used to programmatically retrieve the transcript, ensuring the process is automated and reproducible.

## 2. Splitting the Text (RecursiveCharacterTextSplitter)
The transcript is often lengthy and unstructured. To make it manageable and suitable for embedding, I used the `RecursiveCharacterTextSplitter` from LangChain. This tool splits the text into overlapping chunks, preserving context and ensuring that each chunk is of a reasonable size for embedding. This is crucial for effective retrieval and downstream LLM processing.

## 3. Generating Embeddings
For each text chunk, I generated vector embeddings using OpenAI's embedding models. Embeddings are dense vector representations that capture the semantic meaning of text, enabling efficient similarity search and retrieval.

## 4. Storing Embeddings (FAISS)
I used FAISS (Facebook AI Similarity Search) as the vector store to index and store the embeddings. FAISS is highly efficient for similarity search, allowing fast retrieval of relevant chunks given a query. This is essential for scalable and performant RAG systems.

## 5. Retrieval (VectorStoreRetriever)
To answer user queries, I used the FAISS vector store as a retriever. Given a question, the retriever finds the most relevant text chunks by comparing the query embedding to the stored embeddings. This step ensures that only the most contextually relevant information is passed to the LLM.

## 6. Prompt Engineering (PromptTemplate)
I used a `PromptTemplate` to structure the input to the LLM. The template ensures that the retrieved context and the user question are presented in a clear, consistent format, guiding the LLM to answer only from the provided context and to admit when the context is insufficient.

## 7. Chains and RunnableParallel
The core of the pipeline is built using LangChain's chain abstraction. I used `RunnableParallel` to orchestrate the workflow:
- **First chain:** Receives the user question and retrieves relevant documents from the vector store.
- **Second chain:** Combines the user question and the retrieved documents, formats them using the prompt template, and sends them to the LLM for answer generation.
- **Parser:** The output from the LLM is parsed for clarity and presentation.

This modular, parallel approach allows for flexible, maintainable, and scalable RAG pipelines. By separating retrieval, prompt construction, and generation, each component can be improved or swapped independently.

## 8. Main Chain: Orchestrating the Full Pipeline
After using `RunnableParallel` to retrieve context and pass the question, I constructed a `main_chain` that sequences the following steps:

- The output from `parallel_chain` (which includes both the user question and the formatted context) is sent to the `PromptTemplate` to structure the input for the LLM.
- The prompt is then passed to the LLM (e.g., OpenAI's GPT model) to generate an answer based on the provided context and question.
- The raw output from the LLM is parsed using a `StrOutputParser` for clarity and usability.

This final chain ensures that the workflow is modular and that each step (retrieval, prompt construction, answer generation, and parsing) is clearly separated. This design makes the pipeline easy to maintain, debug, and extend.

**Summary of the main_chain:**
- Receives outputs from `RunnableParallel` (context + question)
- Formats them with a prompt
- Sends to the LLM for answer generation
- Parses the LLM output for the final result

This approach enables robust, context-aware, and accurate responses in the RAG pipeline.

---


This design ensures accurate, context-aware answers and a robust, extensible RAG system.
