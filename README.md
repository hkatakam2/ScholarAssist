# ScholarAssist 🎓🤖

> **A Multi-Agent Research System powered by Google Gemini 1.5 Pro.**

ScholarAssist is an autonomous research tool designed to accelerate the literature review process. Unlike standard chatbots, it utilizes an **Agent2Agent (A2A)** architecture where specialized agents (Scouts, Synthesizers, and Critics) collaborate to produce high-quality, hallucination-resistant academic summaries.

![Status](https://img.shields.io/badge/Status-Prototype-green)
![Tech](https://img.shields.io/badge/AI-Google_Gemini-blue)
![Tech](https://img.shields.io/badge/Orchestration-Custom_A2A-orange)

## 🏗 Architecture: The "Agent2Agent" Protocol

The system is built on a custom **Hub-and-Spoke** architecture:

1.  **Orchestrator Agent (The Hub):** Receives the user query and breaks it down into sub-tasks (e.g., "Find papers on X," "Compare methodology of Y").
2.  **Scout Agent:** Interfaces with academic search APIs (ArXiv/Google Scholar) to retrieve raw text.
3.  **Synthesis Agent:** Uses the Gemini 1.5 Pro massive context window to read full papers and extract key claims.
4.  **Critic Agent:** Cross-references the synthesis against the raw text to verify citations before final output.

## 🛠 Tech Stack

* **Core Logic:** Python 3.11+
* **LLM:** Google Gemini 1.5 Pro (via Google AI SDK)
* **Vector Database:** Pinecone (for long-term memory/context)
* **Search Tools:** Tavily API / ArXiv API
* **Interface:** Streamlit (for rapid prototyping)

## 🚀 Getting Started

### Prerequisites
* Python 3.10+
* A Google AI Studio API Key
* A Pinecone API Key

### Installation

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/yourusername/scholar-assist.git](https://github.com/yourusername/scholar-assist.git)
    cd scholar-assist
    ```

2.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Environment Setup**
    Create a `.env` file:
    ```bash
    GOOGLE_API_KEY=your_key_here
    PINECONE_API_KEY=your_key_here
    ```

4.  **Run the System**
    ```bash
    streamlit run app.py
    ```

## 🧠 Key Features
* **Self-Correction:** If the Critic agent finds a missing citation, it triggers the Scout agent to search again.
* **Context Awareness:** Utilizes Gemini's 1M+ token window to ingest multiple PDFs simultaneously.

## 🔮 Future Roadmap
* Implement **MCP (Model Context Protocol)** to allow agents to write directly to a local Notion database.
* Add a "Debate Mode" where two agents argue different sides of a research hypothesis.
