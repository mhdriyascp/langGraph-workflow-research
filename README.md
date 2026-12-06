# LangGraph Workflow Research

A collection of Jupyter notebooks for learning how to build stateful, conditional, parallel, and iterative workflows with [LangGraph](https://github.com/langchain-ai/langgraph). The examples progress from deterministic Python nodes to LLM workflows powered by Ollama, Qwen, and Google Gemini.

## Included workflows

1. **Temperature conversion** — Converts Celsius to Fahrenheit and labels the resulting weather condition using two sequential nodes.
2. **Simple Q&A** — Sends a question to a local Qwen model through a single LangGraph node.
3. **Prompt chaining** — Generates a blog outline and passes it to a second node that writes the full article.
4. **Employee analytics** — Runs salary, bonus, and project evaluations in parallel before combining their results into a summary.
5. **Essay evaluation** — Evaluates language, analytical depth, and clarity in parallel using structured LLM output, then produces an overall score and feedback.
6. **Content moderation** — Formats a post, analyzes it with deterministic rules, and conditionally routes it for approval, human review, or rejection.
7. **Review workflow** — Uses Gemini structured output to classify review sentiment, respond to positive feedback, or diagnose a negative review by issue type, tone, and urgency before generating a support response.
8. **Iterative post workflow** — Uses Ollama to generate a Facebook post, Gemini to evaluate it with structured output, and Qwen to optimize rejected drafts until the post is approved or reaches the configured iteration limit. Reducers preserve post and feedback history across the loop.
9. **Persistence and fault tolerance** — Uses LangGraph's in-memory checkpointer to keep separate thread histories, inspect checkpoints, update earlier state, and resume a multi-step workflow after a simulated interruption.

## Requirements

- Python 3.11 or newer
- [uv](https://docs.astral.sh/uv/)
- Jupyter Notebook or JupyterLab
- [Ollama](https://ollama.com/) for the LLM-based notebooks
- A local Qwen model (the default configuration uses `qwen3.5:4b`)
- A Google Gemini API key for the review and iterative post workflows

## Setup

Clone the repository:

```bash
git clone https://github.com/mhdriyascp/langGraph-workflow-research.git
cd langGraph-workflow-research
```

Install the locked project dependencies with uv:

```bash
uv sync
```

Install and prepare the local model:

```bash
ollama pull qwen3.5:4b
ollama serve
```

If Ollama is already running as a background service, you do not need to run `ollama serve` again.

## Environment configuration

Copy the example environment file:

```bash
cp sample.env .env
```

The notebooks use `QWEN_MODEL` or `OLLAMA_MODEL`, depending on the example. Set both to the local model you want to use. The sample also provides a base URL for code that explicitly configures a remote or non-default Ollama server:

```dotenv
QWEN_MODEL=qwen3.5:4b
OLLAMA_MODEL=qwen3.5:4b
OLLAMA_BASE_URL=http://127.0.0.1:11434
```

Set `GOOGLE_API_KEY` to run the Gemini-backed review and evaluation steps. The review notebook currently selects Gemini by default. The iterative workflow also requires both local model variables: `OLLAMA_MODEL` for post generation and `QWEN_MODEL` for post optimization.

The `.env` file is intentionally ignored by Git. Never commit API keys or other credentials.

## Running the notebooks

Start Jupyter:

```bash
uv run jupyter lab
```

If Jupyter is not installed in the project environment, install it first:

```bash
uv add --dev jupyterlab
```

Open the notebooks in numerical order to move from basic graph concepts through conditional routing, structured LLM output, bounded feedback loops, checkpointed state, and fault-tolerant resume behavior.

Each notebook begins with a self-contained learning reference covering its objective, graph flow, state lifecycle, node logic, design trade-offs, production considerations, and review questions. The notes are designed to make the notebooks useful for later revision without requiring the code to be rerun.

The persistence notebook uses `InMemorySaver`, so its checkpoints last only for the current Python process. Use a durable LangGraph checkpointer when state must survive a kernel or application restart.

## Visual learning guide

Open [`LangGraph_Research_Learning.excalidraw`](LangGraph_Research_Learning.excalidraw) in [Excalidraw](https://excalidraw.com/) for an editable visual study guide covering the theory, data flow, diagrams, trade-offs, and production considerations behind all nine workflows.

## Performance notes

Local response time depends on the model size, available memory, prompt length, and requested output length. Prompt chaining performs multiple model calls sequentially, while essay evaluation starts three model branches in parallel. The iterative post workflow can make several sequential generation, evaluation, and optimization calls before it stops. Use `num_predict` to limit output length and `keep_alive` to control how long Ollama keeps the model in memory.

## Project structure

```text
.
├── 1.Temperature_Conversion_Workflow.ipynb
├── 2_Simple_QA_LLM_Workflow.ipynb
├── 3_Prompt_Chaining_Workflow.ipynb
├── 4_Employee_analytics_Workflow.ipynb
├── 5_Essay_workflow.ipynb
├── 6_Content_Moderation_Workflow.ipynb
├── 7_Review_workflow.ipynb
├── 8_Iterative_Workflows.ipynb
├── 9_Persistence.ipynb
├── LangGraph_Research_Learning.excalidraw
├── pyproject.toml
├── sample.env
└── uv.lock
```

## License

This project is available under the terms in [LICENSE](LICENSE).
