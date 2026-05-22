🤖 Context-Aware Chatbot Using RAG
An advanced, production-grade conversational agent that implements Retrieval-Augmented Generation (RAG). Powered by LangChain, ChromaDB, and Google Gemini 2.5 Flash, this chatbot retains conversational context while dynamically retrieving facts from a local document knowledge base. It utilizes local BGE embeddings to ensure data processing and indexing happen entirely offline.

✨ Key Features
Context-Aware Dialogue: Remembers conversational history using structured memory buffers to maintain multi-turn, coherent dialogue.

Local Feature Extraction: Uses a local BGE embedding model—requiring zero external API calls for document tokenization and vector indexing.

Flexible Ingestion System: Native support for parsing, chunking, and indexing both PDF and TXT files.

Polished User Interface: Bundled with an interactive, lightweight UI built with Streamlit for live testing.

🏗️ Project Structure
The codebase is highly modularized, keeping source orchestration, configuration files, and local databases distinctly isolated:

Plaintext
├── app.py                      # Main application script and Streamlit UI layout
├── document_processor.py       # Custom pipeline for file ingestion and text splitting
├── vector_store.py             # ChromaDB vector store wrapper utilizing BGE embeddings
├── rag_chain.py                # Conversational RAG pipeline built with LangChain & Gemini
├── saving_embedding_model.py   # Utility script to download and cache weights locally
│
├── knowledge_base/             # Input directory (Drop your PDFs and TXT files here)
├── local_bge_model/            # Auto-generated directory containing local embedding weights
└── chroma_db/                  # Auto-generated directory housing the persistent vector database
🧠 System Architecture Overview
Plaintext
[Raw Documents] ➔ [Text Chunking] ➔ [Local BGE Model] ➔ [ChromaDB Vector Store]
                                                                  ↓ (Retrieves Context)
[User Query] + [Chat History Buffer] ➔ [LangChain Orchestrator] ➔ [Gemini 2.5 Flash] ➔ [Response]
Ingestion & Embedding: Source documentation is parsed into distinct chunks, converted into vector representations using the local BGE model, and persisted inside a vector index.

Context-Aware Retrieval: When a query is made, the engine reviews conversational history, reframes the intent if necessary, and extracts the top matching document vectors.

Synthesis: The retrieved text and full dialogue context are injected into a highly optimized system prompt and passed to Gemini 2.5 Flash to synthesize an accurate, hallucination-free response.

🚀 Step-by-Step Setup & Usage
1. Installation & Environment Configuration
Clone this repository and install all fundamental dependencies:

Bash
git clone https://github.com/your-username/context-aware-rag-chatbot.git
cd context-aware-rag-chatbot
pip install -r requirements.txt
Create a .env file in the root directory of your project to securely store your credentials:

Code snippet
GOOGLE_API_KEY=your_actual_api_key_here
🔑 Note: You can secure a free API key directly from Google AI Studio.

2. Cache the Local Embedding Weights
Execute the one-time optimization script to pull and initialize the text-embedding model into your local runtime:

Bash
python saving_embedding_model.py
Once this script finishes, the model runs completely offline inside the local_bge_model/ directory.

3. Load Your Knowledge Base
Move any domain-specific data files (e.g., product wikis, research papers, internal docs) in .pdf or .txt format straight into the knowledge_base/ folder.

4. Deploy the UI App
Launch the Streamlit interface:

Bash
streamlit run app.py
Your default web browser will automatically open to http://localhost:8501, connecting you directly to the chatbot.
