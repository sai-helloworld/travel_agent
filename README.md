# ✈️ AI Travel Planner Agent

A production-grade, stateful AI agent that curates personalized, real-time travel itineraries using **LangGraph** and **Tavily Search**. This agent is designed to overcome standard LLM limitations by grounding recommendations in live, verifiable web data and maintaining persistent conversational memory.

## 🚀 Key Features
* **Cyclical ReAct Architecture:** Built from scratch using LangGraph for robust reasoning and autonomous tool-calling.
* **Real-Time Data Grounding:** Integrates with the Tavily API to fetch current weather, flight information, and local attractions, ensuring itineraries are accurate and up-to-date.
* **Persistent Memory:** Uses `MemorySaver` to track conversational context across multi-turn sessions, allowing for seamless follow-up requests.
* **Production-Ready Observability:** Integrated with **LangSmith** for deep monitoring of agent reasoning, token consumption, and tool execution latency.
* **Interactive CLI:** A responsive command-line interface that supports dynamic user inputs and real-time streaming updates.

## 🛠 Tech Stack
* **Orchestration:** [LangGraph](https://langchain-ai.github.io/langgraph/), [LangChain](https://www.langchain.com/)
* **LLM:** Nvidia Nemotron (via [OpenRouter](https://openrouter.ai/))
* **Search:** [Tavily AI](https://tavily.com/)
* **Observability:** [LangSmith](https://smith.langchain.com/)
* **Language:** Python 3.x

## 📋 Getting Started

### Prerequisites
- Python 3.10+
- API Keys: [OpenRouter](https://openrouter.ai/), [Tavily](https://tavily.com/), [LangSmith](https://smith.langchain.com/)

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/travel-planner-agent.git](https://github.com/your-username/travel-planner-agent.git)
   cd travel-planner-agent
Install dependencies:

Bash
pip install langgraph langchain langchain-openai tavily-python python-dotenv
Create a .env file in the root directory and add your keys:

Plaintext
OPENROUTER_API_KEY=your_key
TAVILY_API_KEY=your_key
LANGSMITH_API_KEY=your_key
LANGSMITH_PROJECT=advanced-travel-agent
Running the Agent
Bash
python agent.py
Type your travel query when prompted. Type stop, exit, or quit to end the session.

### 🏗 Architecture Overview
The agent employs a custom **StateGraph** where nodes handle decision-making and tool execution. The workflow follows a cyclical ReAct (Reasoning + Acting) pattern:

```text
+---------------+      tool call      +---------------+
|               | ------------------> |               |
|  Agent Node   |                     |  Tools Node   |
| (LLM + State) | <------------------ | (Tavily API)  |
|               |      response       |               |
+---------------+                     +---------------+
        |
        | finished
        v
    End User

```


📈 Impact
This agent transforms standard conversational AI into a practical utility by ensuring high-accuracy data grounding, reducing user friction through long-term memory, and enabling enterprise-level debugging via detailed tracing.

🤝 Contribution
Contributions are welcome! Please feel free to open a Pull Request for any enhancements, such as adding flight booking integrations or custom validation schemas.
