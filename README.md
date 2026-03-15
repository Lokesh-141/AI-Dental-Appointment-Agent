# 🦷 AI Dental Appointment System

An intelligent, autonomous AI agent that handles dental appointment scheduling. Powered by **LangGraph** and highly efficient open-source LLMs hosted on **Groq** (LLaMA 3).

Unlike standard chatbots, this ReAct (Reasoning and Acting) agent interacts directly with a local `CSV` database as its source of truth, giving it the ability to flawlessly search for available slots, book patients, cancel reservations, and reschedule appointments via natural language.

---

## 🏗️ System Architecture

### 1. Structural Overview
The application follows a clean Tool-Node architecture where the Groq LLM drives an autonomous tool-calling loop over Python sub-functions.

```mermaid
graph TD
    User([User]) <--> CLI[CLI Interface / main.py]
    CLI <--> Agent[LangGraph ReAct Agent]
    
    subgraph "Dental Agent Core"
        Agent <--> LLM[Groq API - LLaMA 3.3 70B]
        Agent <--> ToolNode[Tool Execution Node]
    end
    
    subgraph "Tools"
        ToolNode <--> Reader[CSV Reader Tools]
        ToolNode <--> Writer[CSV Writer Tools]
    end
    
    subgraph "Data Storage"
        Reader <--> CSV[("doctor_availability.csv")]
        Writer <--> CSV
    end
```

### 2. Autonomous Agent Workflow
When a user asks a complex question, the agent iterates through tool calls until it achieves the user's ultimate goal.

```mermaid
sequenceDiagram
    actor User
    participant Main as CLI
    participant Agent as LangGraph Agent
    participant Groq as Groq Cloud (LLaMA 3)
    participant Tools as Python Tools
    participant DB as CSV File

    User->>Main: "What available slots do you have?"
    Main->>Agent: Invoke with User Message
    Agent->>Groq: Prompt + Tools Schema
    Groq-->>Agent: Action: Call Tool (get_available_slots)
    Agent->>Tools: Execute: get_available_slots()
    Tools->>DB: Read & Filter Data
    DB-->>Tools: Return Rows
    Tools-->>Agent: Tool Output (JSON/Dict data)
    Agent->>Groq: Provide Tool Output Context
    Groq-->>Agent: Generate Human-readable Answer
    Agent-->>Main: Final Response string
    Main-->>User: "Here are the slots..."
```

---

## ✨ Features

- **100% Free & Lightning Fast**: Fully migrated away from paid APIs (xAI/Grok) to Groq's high-speed API serving LLaMA 3.3 70B.
- **Natural Language Database Querying**: Ask complex constraints like *"Book patient 1000082 next Tuesday with Kevin Anderson"* and the bot handles the underlying CSV CRUD logic.
- **Cross-Platform**: Uses OS-agnostic datetime parsing formatting so it runs effortlessly on Windows, Linux, and macOS.
- **Strict Parameter Schema**: Implements `Optional[str]` typing on Pydantic tool inputs to prevent LLaMA tool-calling crashes on omitted arguments.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- A free API key from [Groq](https://console.groq.com/keys)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Lokesh-141/Dental-Appointment-System.git
   cd Dental-Appointment-System
   ```
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   pip install langchain-groq
   ```
3. Add your Groq API key:
   - Open `dental_agent/config/settings.py`
   - Set your key: `GROQ_API_KEY = "your_key_here"`

### Usage
Run the main script to start the interactive CLI agent:
```bash
python main.py
```

**Example questions you can ask the agent:**
> *"What appointments does patient 1000082 have?"*

> *"Is Emily Johnson free on May 10th at 9:00 AM?"*

> *"Cancel my 9AM appointment for patient 1000082 and book me the next available slot with Kevin instead"*

---

## 🛠️ Future Improvements Roadmap
1. **Persistent Memory State**: Integrate LangGraph's `SqliteSaver` checkpointer so the AI "remembers" the patient's context between app restarts.
2. **Web Browser UI**: Wrap the `main.py` core inside of a `Streamlit` or `Gradio` app component to deploy as a chat widget on a website.
3. **Database Migration**: Drop the CSV parsing and migrate `writer/reader` tools to an SQLAlchemy PostgreSQL backend to ensure transaction safety under high concurrent user loads.
