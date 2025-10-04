# RAG-Chatbot-With-dark-mode-UI
A Streamlit-based RAG Chatbot with dark mode UI, powered by SentenceTransformers + FAISS, supporting knowledge base uploads, semantic search, and chat history management.

This an AI-powered Retrieval-Augmented Generation (RAG) chatbot built with Streamlit, SentenceTransformers, and FAISS. The app allows users to upload a custom knowledge base (text file), encode it into vector embeddings, and query it interactively.

The chatbot retrieves the most relevant facts from the knowledge base for any given question, helping users quickly find insights from their documents. The app also features a dark mode UI, chat history management, and downloadable conversations.

✨ Key Features:

📂 Knowledge Base Upload: Upload .txt files as a custom knowledge base

🔍 Semantic Search: Retrieves top relevant facts using FAISS + SentenceTransformers

📝 Chat History: Maintains session chat history with options to clear, reset, or download

🎨 Dark Mode UI: Modern and clean user interface with custom CSS styling

🚀 Lightweight RAG Prototype: Fast and efficient for small-scale document retrieval

🛠 Libraries / Tools Used:

Streamlit → For building the interactive user interface

SentenceTransformers (all-MiniLM-L6-v2) → For generating embeddings

FAISS → For similarity search and retrieval

NumPy → For vector handling

io → For exporting chat history

📌 Use Cases:

Rapid prototyping of RAG-based chatbots

Exploring semantic search with FAISS

Creating personalized Q&A bots from custom knowledge bases

Educational projects for NLP and information retrieval
