# endee-ai-rag-chatbot
This project builds an **AI chatbot using the RAG approach** to give accurate answers. It uses **vector embeddings and semantic search** to retrieve relevant information from a knowledge base before generating responses. **Endee.io vector database** enables fast similarity search and improves response accuracy.

### File Explanation

**app.py**  
Main chatbot program that accepts user queries and retrieves relevant knowledge using vector similarity search.

**ingest.py**  
Script used to convert text data into vector embeddings.

**requirements.txt**  
Contains required Python libraries.

**knowledge.txt**  
Knowledge base containing text information used by the chatbot.

---

## Technologies Used

- Python
- Sentence Transformers
- Vector Embeddings
- Semantic Search
- Retrieval Augmented Generation (RAG)

---

## System Workflow

1. User enters a question
2. The question is converted into an embedding vector
3. Stored document embeddings are compared
4. The most relevant document is retrieved
5. The chatbot returns the relevant information

---

## Installation and Setup

### 1 Clone the Repository
