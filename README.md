# AI-Powered Search & Research Assistant

A lightweight AI agent application built with **LangChain**, **Streamlit**, and **Groq / OpenAI** that integrates web search, academic research, and knowledge retrieval into a conversational interface.

---

## Features

- **DuckDuckGo Web Search**: Real-time web information retrieval.
- **ArXiv Query Tool**: Fetch and summarize academic and scientific research papers.
- **Wikipedia Tool**: Quick lookup of general knowledge, history, and facts.
- **Custom RAG Retriever (Notebook)**: FAISS vector database integration over documentation using `WebBaseLoader` and `OpenAIEmbeddings`.
- **Interactive Chat Interface**: Streamlit UI with real-time thought streaming via `StreamlitCallbackHandler`.

---

## Project Structure

```text
├── app.py              # Streamlit chat application with search agent
├── tools_agent.ipynb   # Jupyter notebook prototyping tools, RAG & agents
├── requirements.txt    # Project dependencies
├── .env.example        # Environment variable template
└── .gitignore          # Excludes secrets, venvs, and cache files
```

---

## Getting Started

### 1. Clone the repository & Navigate
```bash
git clone <repository-url>
cd <project-folder>
```

### 2. Create and Activate a Virtual Environment
```bash
# Using Conda
conda create -p venv python=3.10 -y
conda activate ./venv

# OR using standard venv
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Create a `.env` file in the project root:
```env
OPENAI_API_KEY="your-openai-api-key"
GROQ_API_KEY="your-groq-api-key"
LANGSMITH_API_KEY="your-langsmith-api-key"  # Optional: for tracing
```

---

## Usage

### Run the Streamlit Web App
```bash
streamlit run app.py
```
*Enter your Groq API key in the sidebar and start asking questions.*

### Run the Jupyter Notebook
```bash
jupyter notebook tools_agent.ipynb
```
*Select your `venv` kernel and run the cells sequentially to test individual tools and RAG agents.*

---

## License
MIT License

Author- Prasad Kolte
Email- prasadkolte2006@gmail.com


