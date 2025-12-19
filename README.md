I intend to develop a RAG system powered by the Groq LLM. The system will support document ingestion from the frontend, allowing users to upload multiple file formats including PDF, Excel, and plain text files. Once the documents are uploaded, they will be parsed, chunked, embedded, and stored in a vector database to enable efficient semantic retrieval.

The application will be deployed and executed in Google Colab, with the user interface built using Gradio. Users will be able to submit natural language queries, and the system will retrieve the most relevant document chunks and generate precise, context-aware answers grounded strictly in the uploaded documents.

The Groq API key will be supplied dynamically through the frontend. A dedicated API key validation mechanism will be implemented, including a “Verify API Key” button, which will test connectivity to the Groq service and confirm the key’s validity before enabling document ingestion and question-answering functionality.
