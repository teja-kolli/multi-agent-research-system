# Multi-Agent Research System

An open-source AI research assistant that searches the web, extracts detailed content from relevant pages, drafts a structured report, and asks a critic agent to review it. The project includes both a Streamlit web interface and a command-line pipeline.

## Features

- Web research for a topic using Tavily
- Search, reader, writer, and critic stages
- Clean article extraction with multiple fallback strategies
- Structured reports with findings and source URLs
- Interactive Streamlit dashboard with pipeline progress
- Runs against a local Ollama model

## Technology Stack

- **Python 3.10+**
- **Streamlit** for the web UI
- **LangChain** for agents, prompts, tools, and output parsing
- **LangChain Ollama** for the local `qwen2.5:3b` language model
- **Tavily** for web search
- **Requests**, **Trafilatura**, **Readability**, and **BeautifulSoup** for web scraping
- **python-dotenv** for environment configuration

## Architecture

```text
Research topic
      |
      v
+------------------+     +-------------------+
| Search Agent     | --> | Tavily Web Search |
+------------------+     +-------------------+
      |
      v
+------------------+     +-------------------+
| Reader Agent     | --> | Web URL Scraper   |
+------------------+     +-------------------+
      |
      v
+------------------+     +-------------------+
| Writer Chain     | --> | Structured Report |
+------------------+     +-------------------+
      |
      v
+------------------+     +-------------------+
| Critic Chain     | --> | Score and Feedback|
+------------------+     +-------------------+
```

The Streamlit application in `app.py` orchestrates the stages and displays their results. `src/pipelines/pipeline.py` provides the same flow as a reusable CLI function, while `src/agents/agents.py` defines the LLM agents and chains.

## Prerequisites

- Python 3.10 or newer
- [Ollama](https://ollama.com/) installed and running
- A [Tavily API key](https://tavily.com/)

## Installation

1. Clone the repository and enter the project directory:

```bash
git clone https://github.com/teja-kolli/multi-agent-research-system.git
cd multi-agent-research-system
```

2. Create and activate a virtual environment:

**Windows (PowerShell):**

```powershell
python -m venv env
.\env\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv env
source env/bin/activate
```

3. Install the Python dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

4. Start Ollama and download the configured model:

```bash
ollama serve
ollama pull qwen2.5:3b
```

Keep `ollama serve` running in a separate terminal.

5. Create a `.env` file in the project root:

```env
TAVILY_API_KEY=your_tavily_api_key
```

The `.env` file is ignored by Git. Do not commit API keys or other secrets.

## Running the Application

Start the Streamlit interface:

```bash
streamlit run app.py
```

Open the local URL shown in the terminal, usually `http://localhost:8501`.

To run the pipeline once from the command line:

```bash
python main.py
```

`main.py` currently uses a fixed example topic. Edit the `topic` variable in `main.py` to change it.

## Project Structure

```text
app.py                         Streamlit web interface
main.py                        Command-line entry point
requirements.txt               Python dependencies
src/
  agents/
    agents.py                  Ollama model and LangChain agents/chains
  pipelines/
    pipeline.py                Four-stage research pipeline
  tools/
    tools.py                   Tavily search and web scraping tools
```

## Customization

The language model is configured in `src/agents/agents.py`. To use another Ollama model already available locally, update:

```python
llm = ChatOllama(
    model="qwen2.5:3b",
    temperature=0
)
```

Then run `ollama pull <model-name>` if it is not installed locally.

## License

Add an open-source license file to define the terms under which this project may be used and contributed to.