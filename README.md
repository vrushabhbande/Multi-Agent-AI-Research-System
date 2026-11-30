# Multi-Agent-AI-Research-System

We build a **Multi-Agent Research Assistant** a fully autonomous AI system that thinks, searches, reads and writes on its own. Instead of a single AI answering your question from memory, we are deploying a team of specialized intelligent agents that collaborate together to produce a professional research report on any topic you give them. The Search Agent goes out on the live internet and finds the most relevant and recent sources. The Reader Agent then dives deep into those sources, scraping and extracting meaningful content. The Writer Agent takes all that gathered intelligence and crafts a well-structured, detailed report. And finally the Critic Agent reviews the entire report, scores it and gives feedback just like a senior researcher reviewing a junior's work. Every single agent is powered by a Large Language Model(LLM), connected through LangChain's modern LCEL pipeline, and orchestrated through a shared memory system that makes them work as one unified brain. This is not a chatbot. This is not a simple Q&A tool. This is a production-level agentic AI system the kind of architecture that top AI companies are actively building right now.

## System Architecture & Workflow

```text
[Research Topic]
       │
       ▼
┌───────────────────────────────────────────┐
│ 1. Search Agent (LangGraph / Agent)       │ ──► Tool 1: Tavily API (web_search)
└───────────────────────────────────────────┘
       │  saves state["search_result"]
       ▼
┌───────────────────────────────────────────┐
│ 2. Reader Agent (LangGraph / Agent)       │ ──► Tool 2: BeautifulSoup (scrape_url)
└───────────────────────────────────────────┘
       │  saves state["scraped_content"]
       ▼
┌───────────────────────────────────────────┐
│ 3. Writer Chain (LCEL)                    │ ──► prompt | llm | StrOutputParser()
└───────────────────────────────────────────┘
       │  produces structured report
       ▼
┌───────────────────────────────────────────┐
│ 4. Critic Chain (LCEL)                    │ ──► prompt | llm | StrOutputParser()
└───────────────────────────────────────────┘
       │  scores & reviews report
       ▼
[Final Research Report + Critic Feedback]
```

## How the 4 Agents Work

1. **Search Agent (`agents.py`):** Uses `create_agent()` from `langchain.agents` with the `web_search` tool (powered by the Tavily API) to query the live internet and collect relevant, up-to-date URLs and search snippets into `state["search_result"]`.
2. **Reader Agent (`agents.py`):** Uses `create_agent()` with the `scrape_url` tool (powered by BeautifulSoup) to visit discovered links, strip boilerplate HTML, extract clean readable article text, and save it to `state["scraped_content"]`.
3. **Writer Chain (`agents.py`):** Built using LangChain Expression Language (`prompt | llm | StrOutputParser()`), synthesizing the gathered research into a detailed, well-structured report.
4. **Critic Chain (`agents.py`):** Built using LCEL (`prompt | llm | StrOutputParser()`), evaluating the drafted report like a senior researcher—assigning a quality score and actionable feedback.

## Tech Stack

- **Orchestration & Chains:** Python, LangChain (`langchain.agents`, LCEL `StrOutputParser`)
- **LLMs:** OpenAI API
- **Live Web Search:** Tavily API (`@tool` `web_search`)
- **Web Scraping & Parsing:** BeautifulSoup (`@tool` `scrape_url`)
- **Configuration:** `python-dotenv` (`.env`)

## Project Structure

```text
├── tools.py            # Custom @tool definitions: web_search (Tavily) and scrape_url (BeautifulSoup)
├── agents.py           # Search Agent, Reader Agent, Writer Chain (LCEL), and Critic Chain (LCEL)
├── pipeline.py         # Supervisor running run_research_pipeline() with shared state dictionary
├── requirements.txt    # Project dependencies
└── .env.example        # Template for OPENAI_API_KEY and TAVILY_API_KEY
```

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/vrushabhbande/](https://github.com/vrushabhbande/)<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   Create a `.env` file in the root directory and add your API keys:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

## Usage

Run the research pipeline from your terminal:

```bash
python pipeline.py
```
