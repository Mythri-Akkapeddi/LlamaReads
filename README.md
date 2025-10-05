LlamaReads

A tiny Retrieval-Augmented Generation (RAG) demo using LangChain, Ollama, and Llama 2 to answer questions from a PDF.

Built on LangChain with Ollama's local models, this mini-project embeds PDF content and lets you ask questions against it using Llama 2.


Features

Embed documents using `nomic-embed-text`
Ask questions using `llama2` via Ollama
PDF reading with `PyPDFLoader`
Powered by LangChain’s Runnable system
Uses an in-memory vector store (`DocArrayInMemorySearch`)


Installation

1. Clone the repo

git clone https://github.com/Mythri-Akkapeddi/LlamaReads.git
cd LlamaReads

3. Set up virtual environment

python3 -m venv venv
source venv/bin/activate

3. Install dependencies

pip install -r requirements.txt


Usage

1. Manually place the PDF (e.g., here I've used PRODUCTION_SYSTEMS_IN_AI.pdf) in the project folder.
(It’s gitignored, so it isn't tracked or uploaded.)

2. Run the notebook:
   jupyter notebook rag_demo.ipynb

3. Try asking a question like:
   "What are Production Systems?"
   

Requirements

Ollama (with llama2 and nomic-embed-text models pulled)
Python 3.9+
Jupyter Notebook (optional but recommended for exploration)


Notes

The PDF is not included in the repo. You’ll need to supply your own.
Llama 2 is a completion model, so you can use model.invoke(...) directly.
Everything runs locally — no API keys required.


Tech Stack

langchain
langchain_community
langchain_core
ollama
DocArrayInMemorySearch
PyPDFLoader

