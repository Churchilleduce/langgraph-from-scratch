# LangGraph From Scratch

A hands-on collection of Jupyter notebooks that walk through [LangGraph](https://langchain-ai.github.io/langgraph/) step by step, from a one-node chatbot to a tool-using agent loop with memory and human approval.

Each notebook is small and self-contained, and focuses on one idea. They are ordered below from simplest to most advanced. All of them call an LLM (`openai/gpt-4o-mini`) through [OpenRouter](https://openrouter.ai/).

## What's inside

| # | Notebook | What it teaches |
|---|----------|-----------------|
| 1 | `langraph_test.ipynb` | The basics: state, a single node, edges, `compile()` and `invoke()`. A chatbot wired as `START → chatbot → END`. |
| 2 | `ToolLangraph.ipynb` | Giving the model a tool. `@tool`, `bind_tools`, `ToolNode` and `tools_condition`, using a calculator. |
| 3 | `toolsexec.ipynb` | Routing. A keyword `categorize` node and conditional edges that send a message down a math, search or chat road. Handlers are placeholders here. |
| 4 | `exercise.ipynb` | The router from #3 made real: each road calls the LLM, with a calculator tool and a web search tool (DuckDuckGo, with Bing fallback). |
| 5 | `checkpointing.ipynb` | Short-term memory with `InMemorySaver` and `thread_id`, so the bot remembers earlier messages in a conversation. |
| 6 | `resistent_checkpointing.ipynb` | Persistent memory with `SqliteSaver`. Conversations survive a kernel restart (saved to `checkpoints.db`). |
| 7 | `human_in_the_loop.ipynb` | Pausing a graph before a step with `interrupt_before`, then resuming with `invoke(None, config)`. Nodes are placeholders. |
| 8 | `Exercise2.ipynb` | The approval flow made real: the LLM drafts an email, the graph pauses, and a human types y/n before "sending". |
| 9 | `interrupt_function.ipynb` | The newer `interrupt()` function inside a node, resumed with `Command(resume=...)`. |
| 10 | `Editing_state_before_resume.ipynb` | Time travel for humans: pause, inspect with `get_state`, edit the draft with `update_state`, then resume. Includes a conditional edge that only sends if approved. |
| 11 | `complex_agentic_loop.ipynb` | A full agent loop: an `agent` node, a custom tool executor, three tools (weather, safe calculator, live news), and a `step_count` safety limit so it can't loop forever. |

## Key concepts covered

- **State** with `TypedDict` and the `add_messages` reducer
- **Nodes and edges**, including conditional edges and routing functions
- **Tool calling**: `@tool`, `bind_tools`, `ToolNode`, and writing a custom tool executor
- **Agent loops** with a maximum step count
- **Checkpointers**: `InMemorySaver` and `SqliteSaver`
- **Human-in-the-loop**: `interrupt_before`, `interrupt()`, `Command(resume=...)`, and `update_state`

## Setup

You'll need Python 3.13+ and [uv](https://docs.astral.sh/uv/).

1. **Clone the repo and install dependencies**

   ```bash
   git clone https://github.com/Churchilleduce/langgraph-from-scratch.git
   cd langgraph-from-scratch
   uv sync
   ```

2. **Add your OpenRouter key.** Create a `.env` file in the project root:

   ```
   API_KEY=your-openrouter-api-key
   ```

   The `.env` file is listed in `.gitignore`, so your key stays private.

3. **Open a notebook** in VS Code (or Jupyter) and select the `.venv` interpreter as the kernel. If it asks to install `ipykernel`, accept, or run `uv add --dev ipykernel`.

4. **Run the cells from top to bottom.** If you edit a cell that builds the graph, re-run the whole graph-building section (or restart the kernel), because an already-compiled `graph` keeps using the old code.

## Tech stack

Python 3.13, LangGraph, LangChain, OpenRouter (`openai/gpt-4o-mini`), `ddgs` for web search, Open-Meteo for weather, Google News RSS for headlines, SQLite for persistent checkpoints. Packages are managed with `uv`.

## Notes

- A few notebooks (`toolsexec.ipynb`, `human_in_the_loop.ipynb`, and the draft/send steps in `interrupt_function.ipynb`) deliberately use placeholder nodes to show the graph structure first. Their "real" versions are `exercise.ipynb`, `Exercise2.ipynb` and `Editing_state_before_resume.ipynb`.
- The "send email" step is simulated. It prints a confirmation and does not deliver anything.
- `ToolLangraph.ipynb` uses `eval()` in its calculator, which is fine for learning but unsafe for real use. `complex_agentic_loop.ipynb` has a safer version based on `ast`.
- Free-tier or small models can handle tool calling badly. If an agent stops calling its tools, try a model with solid tool support.

## Author

Churchill Educe
