## lesson-l3-multi-agent

Starter repo for the **multi‑agent / query router** lesson with LangChain and OpenAI.

It includes:

- **HR Agent**: simple RAG over HR benefits and policy documents.
- **Tech Agent**: simple RAG over internal IT support documents.
- **Orchestrator**: an agent that uses tools / function calling to route each question to the right domain agent.

### Project structure

- `src/`
  - `orchestrator.py`: builds the orchestrator agent.
  - `run_demo.py`: example script to test questions from the console.
  - `agents/hr_agent.py`: RAG agent for HR.
  - `agents/tech_agent.py`: RAG agent for Tech.
- `data/`
  - `hr/`: HR documents (`benefits.md`, `vacation_policy.md`, `parental_leave.md`).
  - `tech/`: Tech documents (`vpn_troubleshooting.md`, `email_reset.md`, `laptop_replacement.md`).
- `vectorstores/`
  - `faiss_hr_index/` (optional, can be generated to disk).
  - `faiss_tech_index/` (optional).
- `notebooks/`
  - `01_architecture_overview.ipynb` (conceptual overview).
  - `02_multi_agent_query_router.ipynb` (step‑by‑step execution of the agents).

### Requirements

Python 3.10+ recommended.

Set your OpenAI API key:

```bash
export OPENAI_API_KEY="your_api_key_here"
```

On Windows (PowerShell):

```powershell
$Env:OPENAI_API_KEY="your_api_key_here"
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Run the quick demo

From the project root:

```bash
python -m src.run_demo
```

Try questions like:

- "How many vacation days do I have per year?"
- "My VPN does not connect when I work from home."



