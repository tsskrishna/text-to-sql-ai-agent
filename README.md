📊 Text-to-SQL AI Agent: Natural Language Database Interface
Developed by tsskrishna. This repository implements a high-performance Text-to-SQL Agent powered by LangChain and LangGraph. It allows users to query complex databases using plain English, automatically translating natural language into optimized SQL queries.
🏗️ Technical Architecture
This project utilizes an Agentic Workflow with a built-in Self-Correction loop to ensure query accuracy and database safety.
🔄 The Reasoning Workflow:
Schema Discovery: The agent automatically identifies relevant tables and column metadata.
Query Synthesis: LLM generates a SQL statement based on the database dialect (SQLite, PostgreSQL, etc.).
Execution & Validation: The agent runs the query in a secure environment and inspects the result set.
Self-Healing: If a syntax error or logic failure occurs, the agent analyzes the traceback and automatically regenerates a corrected query without user intervention.
🚀 Key Features
Natural Language Interface: Transform plain English questions into complex SQL JOINs and aggregations.
Self-Healing Logic: Automatic error detection and query rewriting for 100% reliability.
Dialect Agnostic: Fully compatible with SQLite, MySQL, and PostgreSQL via SQLAlchemy.
Traceability: Integrated with LangSmith for deep inspection of agent reasoning and tool-calling chains.
Interactive Tutorial: Includes a comprehensive Jupyter notebook for testing and step-by-step walkthroughs.
🛠️ Tech Stack
Orchestration: LangChain & LangGraph
Language: Python 3.11+
LLM Connectivity: Anthropic (Claude 3.5 Sonnet) & OpenAI (GPT-4o)
Database Engine: SQLAlchemy
Data Visualization: Rich (Terminal UI)
📂 Project Structure
text-to-sql-agent/
├── agent.py              # Core Agent Logic (State Graph & Tools)
├── tutorial.ipynb        # Interactive Step-by-Step Walkthrough
├── chinook.db            # Sample Digital Media Store Database
├── pyproject.toml        # Dependency Management
└── README.md             # Project Documentation


📦 Installation & Setup
Clone the repository:
git clone [https://github.com/tsskrishna/text-to-sql-ai-agent.git](https://github.com/tsskrishna/text-to-sql-ai-agent.git)
cd text-to-sql-ai-agent


Environment Configuration:
Create a .env file in the root directory:
ANTHROPIC_API_KEY=your_api_key_here
# Optional: LangSmith for tracing
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langsmith_key


Install Dependencies:
pip install -e .


🧪 Usage Examples
Run the agent via the Command Line Interface:
python agent.py "What are the top 5 best-selling artists?"
python agent.py "Which employee generated the most revenue in 2024?"


📜 License
This project is licensed under the MIT License.
Developed with 💡 by tsskrishna | 2026

