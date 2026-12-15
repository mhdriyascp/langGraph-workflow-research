# LangGraph Workflow Research

Thirteen Python notebooks explore how to decide what runs next, what each step needs to know, and what survives between steps. Start with workflow 1 to follow a value through a graph. Workflows 4–8 introduce parallel work, decisions, and loops. Workflows 9–12 cover checkpoints, human approval, and composing graphs. Workflow 13 explores guardrails for agents that use tools.

| Workflow | Notebook | Question to study |
| --- | --- | --- |
| 1 | [Temperature conversion](1_Temperature_Conversion_Workflow.ipynb) | When does a downstream node see an upstream calculation? |
| 2 | [Simple Q&A](2_Simple_QA_LLM_Workflow.ipynb) | How does a model response become graph state? |
| 3 | [Prompt chaining](3_Prompt_Chaining_Workflow.ipynb) | How does the first model call steer the second? |
| 4 | [Employee analytics](4_Employee_analytics_Workflow.ipynb) | Which calculations can run in the same step? |
| 5 | [Essay evaluation](5_Essay_workflow.ipynb) | How can three parallel writers contribute to one field? |
| 6 | [Content moderation](6_Content_Moderation_Workflow.ipynb) | How does a state value select a route? |
| 7 | [Customer review response](7_Review_workflow.ipynb) | How can a model decision drive a predictable branch? |
| 8 | [Iterative post refinement](8_Iterative_Workflows.ipynb) | What ends a feedback loop? |
| 9 | [Persistence and recovery](9_Persistence.ipynb) | Which work survives an interrupted invocation? |
| 10 | [Human-in-the-loop chat](10_HITL.ipynb) | How does a caller return a decision to a paused node? |
| 11 | [Subgraph with separate state](11_subgraph.ipynb) | Where should two different schemas exchange values? |
| 12 | [Subgraph with shared state](12_subgraph_shared.ipynb) | When can a compiled child serve directly as a parent node? |
| 13 | [Guardrails crash course](13_guardrails_crash_course.ipynb) | Where can an agent filter input, review output, or pause a tool call for approval? |

The editable canvas covers workflows 1–12. [Open the Excalidraw learning guide](LangGraph_Research_Learning.excalidraw).

## Run the notebooks

Use Python 3.11 or newer and the repository's locked environment. From a fresh checkout, run the following commands.

```bash
git clone https://github.com/mhdriyascp/langGraph-workflow-research.git
cd langGraph-workflow-research
uv sync
cp sample.env .env
```

| Workflows | Model setup used by the examples |
| --- | --- |
| 1, 4, 6 | Python calculations and rules. No model service required. |
| 2, 5, 9, 13 | Local Ollama model selected by `QWEN_MODEL`. |
| 3 | Local Ollama model selected by `OLLAMA_MODEL`. |
| 7, 10, 11, 12 | Gemini. Set `GOOGLE_API_KEY` in the local environment and check that your account can use the model IDs in the cells. Workflow 7 also defines a local model option. |
| 8 | Ollama for generation and optimization, Gemini for evaluation. Set both local model variables and the Gemini key. |

Run `ollama list` to find installed model tags. For workflow 13, set `QWEN_MODEL` to the exact tag of a chat model that supports tool calling. To use the example tag below, pull the model with `ollama pull qwen3.5:4b` and start the service with `ollama serve` if it is not already running. Set the variables used by the notebooks in your local `.env` file.

```dotenv
QWEN_MODEL=qwen3.5:4b
OLLAMA_MODEL=qwen3.5:4b
```

In VS Code, select the project's `.venv` as the notebook kernel. To launch JupyterLab from the terminal, run `uv run --with jupyterlab jupyter lab` and use a Python kernel with the project dependencies. Run cells in order. Workflow 9 includes a deliberate manual interruption. Workflow 10 needs the additional imports listed in its section below when starting from a fresh kernel.

## How to read a graph

A **state schema** names the values nodes exchange. A `TypedDict` describes the expected keys for Python tooling. A run can start with just the input keys, provided each node's inputs exist by the time it runs. A **node** reads the current state and returns updates. In the first notebooks the functions modify and return the whole dictionary. Later examples return just the fields they produce, which makes ownership easier to see.

An **edge** schedules work. An ordinary edge fixes the next destination. A conditional edge calls a routing function to choose a destination from state. Several edges leaving the same node can schedule multiple branches in the same execution step. Each branch reads the state available at the beginning of that step. Its updates become available to downstream nodes when the step completes. A **reducer** defines how multiple updates to one field combine.

`compile()` turns a graph definition into a runnable workflow. `invoke(...)` supplies inputs and runs it. In the diagrams, START and END mark execution boundaries. Arrows show execution unless labeled as state mappings or caller actions. A named state field travels through the graph even when only one node updates it.

### Choose a pattern by the dependency

| When you need to… | Concept to study | Notebook |
| --- | --- | --- |
| Pass one result into the next calculation or prompt | Sequential edges and intermediate state | 1–3 |
| Compute independent results and combine them | Fan-out, joins, and reducers for shared fields | 4–5 |
| Choose one path from several | Conditional edges driven by rules or a model label | 6–7 |
| Improve a result over several attempts | Evaluation, feedback history, and a bounded loop | 8 |
| Continue from saved progress or wait for a person | Checkpoints, threads, interrupts, and resume commands | 9–10 |
| Reuse a workflow inside another workflow | Explicit schema mapping or shared state keys | 11–12 |
| Inspect messages or require approval for an action | Agent middleware and tool-call interrupts | 13 |

## 1. Temperature conversion

```mermaid
flowchart LR
    S([START]) --> C[convert_temp]
    C -->|temp_farenheit| W[label_weather]
    W --> E([END])
```

**State and sequence.** Think of state as the worksheet shared by both functions. Celsius is the input, Fahrenheit is an intermediate result, and the label is the final interpretation. A conditional inside a node can change a value while the execution path stays fixed.

**Sequential state updates.** The caller supplies `temp_celsius`. The first node applies `C × 9/5 + 32`, rounds to two decimal places, and writes `temp_farenheit` (the spelling used in the notebook). The second node reads that rounded value and writes `weather_status`. Both nodes run for every input. The temperature checks change the value stored by the second node, while the graph follows the same two edges.

**Trace a boundary.** The sample input of 25.5 °C yields 77.9 °F and `Hot`. At exactly 77 °F the hot range already applies. Below 50 °F the result is `Cold`, from 50 to below 77 it is `Miled`, and at 95 or above it is `Extream Heat`. These literals match the notebook and can be used to check outputs by hand.

## 2. Simple Q&A

```mermaid
flowchart LR
    S([START]) --> Q["llm_qa · question → prompt → model response"]
    Q -->|answer| E([END])
```

**The model boundary.** The graph accepts a dictionary, while the chat model accepts a prompt and returns a message. The Q&A node translates between those interfaces. The edge guarantees that the call runs once along this path. The model can still produce different wording across runs.

**A model call inside a node.** `LLMState` has a caller-supplied `question` and a generated `answer`. The node interpolates the question into a prompt, invokes the Ollama chat model, and stores the returned message's `.content`. A caller can read `final_state["answer"]` without knowing how to construct a model prompt or handle a chat message object.

**Execution and quality are separate checks.** The graph schedules one call and stores the result. A prompt such as the notebook's question about the creator of Tesla still leaves the model to interpret “creator.” Inspect both the state update and the factual answer when studying the example. The graph contains no retrieval or fact-checking step.

## 3. Prompt chaining

```mermaid
flowchart LR
    S([START]) --> O[create_outline]
    O -->|"title + outline"| B[create_blog]
    B -->|content| E([END])
```

**Decomposition and error propagation.** An outline makes planning a separate task from writing. It also creates a dependency. If the outline omits a section, the writer receives an incomplete plan. Change only the outline prompt, then compare both the intermediate outline and the final article.

**A dependency between two calls.** Starting with `title`, the first Ollama call produces `outline`. The second prompt includes both the original title and the generated outline, then writes the article to `content`. The edge ensures that the outline is available when the writer builds its prompt. Both calls contribute to the time the caller waits.

**Study the intermediate result.** For “Rise of AI in India,” compare the outline headings with the final article. If the article omits a topic, inspecting `outline` tells you whether the planner omitted it or the writer ignored it. Keeping the intermediate text in state makes that distinction visible after one run.

## 4. Employee analytics

```mermaid
flowchart LR
    S([START]) --> Y[calculate_yearly_salary]
    S --> B[calculate_bonus]
    S --> P[project_evaluation]
    Y -->|yearly_salary| M[summary]
    B -->|bonus_amount| M
    P -->|project_status| M
    M --> E([END])
```

**Parallel work and synchronization.** The graph can schedule branches together when each has everything it needs in the incoming state. The summary is a synchronization point because it consumes all three results. To add another independent calculation, give it its own output field and make its result available before the summary runs.

**Fan-out and fan-in.** Yearly salary and bonus both read monthly salary. Project evaluation reads the number of completed projects. None needs another branch's output, so all three can run in one step. They return distinct keys. After their updates merge, `summary` builds one sentence using all three results and the employee's name.

**Trace the join.** With a monthly salary of 50,000 and four projects, the branches return 600,000, 100,000, and `Average`. Raising the project count to five changes the status to `Excellent`. The two financial outputs stay the same. The input also includes `working_days`, which none of the calculations reads.

## 5. Essay evaluation

```mermaid
flowchart LR
    S([START]) --> L[evaluate_language]
    S --> A[evaluate_analysis]
    S --> T[evaluate_thought]
    L -->|"language feedback + score"| F[final_evaluation]
    A -->|"analysis feedback + score"| F
    T -->|"clarity feedback + score"| F
    F -->|"overall_feedback + avg_score"| E([END])
```

**Validation and reduction.** The evaluation schema constrains each model response to fields Python can read. The reducer answers a different question about how to merge several valid scores written in the same step. List concatenation keeps every score. The final node can then average the collection without depending on which evaluator finishes first.

**Structured output and concurrent writes.** Each evaluator reads the same essay and requests an `EvaluationSchema` with feedback and an integer score from 0 to 10. That schema gives Python a score it can use in arithmetic. Each branch writes feedback to its own key, but all three contribute to `individual_scores`. Its annotation, `Annotated[list[int], operator.add]`, concatenates the one-item lists into a single list when the updates merge.

**Two ways to aggregate.** The final node sends the three named feedback fields to the model for a written synthesis. Python computes the arithmetic mean from the merged scores. For example, hypothetical scores of 6, 8, and 10 yield 8 regardless of their order. The named feedback fields preserve which criterion each comment addresses. A bare score in the combined list carries no criterion label.

## 6. Content moderation

```mermaid
flowchart LR
    S([START]) --> F[format_post] --> A[analyze_content]
    A -->|approved| P[approve_post]
    A -->|review| H[flag_for_review]
    A -->|rejected| R[reject_post]
    P --> E([END])
    H --> E
    R --> E
```

**Classification and routing.** The analyzer records a business decision in state. The router translates that recorded value into a node name. You can test them independently by giving the analyzer a post at a rule boundary, then giving the router each possible flag and checking the destination.

**Compute a decision, then route on it.** The formatter creates `formatted_post` for display. The analyzer checks the original lowercased `post_content` for “spam” or “buy now.” Either match sets `content_flag` to `rejected`. Otherwise a `new_user` gets `review`, and other users get `approved`. The conditional edge calls `check_condition` to translate that flag into exactly one destination node.

**Rule order matters.** For a new user posting “BUY NOW,” the content rule wins before reputation is checked. Each terminal node writes a result string. Even the review route finishes immediately after writing its queue message. Workflow 10 shows the additional mechanism needed to actually wait for a person.

## 7. Customer review response

```mermaid
flowchart LR
    S([START]) --> F[find_sentiment]
    F -->|positive| P[positive_response]
    F -->|negative| D[run_diagnosis]
    D -->|diagnosis| N[negative_response]
    P --> E([END])
    N --> E
```

**Semantic decisions with fixed destinations.** A sentiment label compresses a nuanced review into one routing value. The schema limits the available labels, yet the model still chooses which label fits. When investigating a poor reply, inspect sentiment first, the diagnosis on the negative branch second, and the generated wording last.

**Model classification with explicit routes.** The first prompt asks for a `SentimentSchema` whose allowed values are `positive` and `negative`. The router reads the resulting field. A positive review goes directly to a thank-you response. A negative review triggers a second structured call that extracts `issue_type`, `tone`, and `urgency`. The final node uses those three values to draft a support reply.

**Inspect a mixed review.** A customer can praise the product and dislike the support. The schema still requires one sentiment. Inspect that first decision before evaluating the reply, because a positive classification bypasses diagnosis entirely. On the negative path, inspect the diagnosis as well. The reply prompt receives those fields, so errors there affect what the customer would read.

## 8. Iterative post refinement

```mermaid
flowchart LR
    S([START]) --> G[generate] --> V[evaluate]
    V -->|"approved or iteration reaches max_iteration"| E([END])
    V -->|"needs_improvement and below limit"| O[optimize]
    O -->|"revised post, iteration + 1"| V
```

**Feedback and termination.** A revision loop needs a candidate, a criterion for judging it, and a stopping rule. Feedback tells the optimizer what to change on the next pass. The iteration budget bounds the cost when the evaluator keeps requesting changes. Read the last evaluation alongside the final draft to distinguish approval from budget exhaustion.

**Feedback becomes the next input.** An Ollama model writes the first post. Gemini returns an evaluation and feedback using the `PostEvaluation` schema. If revision is needed and budget remains, the optimizer reads the topic, current post, and feedback, replaces `post`, and increments `iteration`. List reducers append each draft to `post_history` and each critique to `feedback_history`, so you can compare what changed between attempts.

**Trace the stopping condition.** The example starts at iteration 1 and sets `max_iteration` to 5. Five consecutive unfavorable evaluations therefore produce one initial draft, four revisions, and five critiques. The router uses its exit edge when the budget is exhausted, even if the stored `evaluation` still says `needs_improvement`. Read that field to learn whether the final draft passed.

## 9. Persistence and recovery

```mermaid
flowchart TB
    subgraph J["Joke workflow · InMemorySaver"]
        S([START]) --> G[generate_joke] --> X[generate_explanation] --> E([END])
    end
    subgraph C["Recovery exercise · separate InMemorySaver"]
        A([START]) --> B[step_1] --> D["step_2 · interrupt during sleep"] --> F[step_3] --> Z([END])
        R["Caller invokes with None and the same thread_id"] -. resumes pending work .-> D
    end
```

**Checkpoint identity and replay.** A thread ID groups snapshots for one conversation or run. A checkpoint ID selects a particular moment within that thread. Resuming can repeat work inside the interrupted node. If a node performs an external action before interruption, repeating it must be safe or the action must be tracked separately.

**A thread identifies a history.** The first graph saves snapshots as it generates a joke and explanation. Football and cricket use different thread IDs, so each has its own latest state. `get_state(config)` reads the current snapshot, and `get_state_history(config)` exposes earlier ones. To repeat the notebook's historical lookup or `update_state` exercise, select a checkpoint ID from your own run. Updating an earlier checkpoint creates a new snapshot branching from that point and preserves the earlier history.

**Resume at a step boundary.** The second graph uses a separate saver. Interrupt the cell while `step_2` sleeps, keep the kernel alive, then invoke the graph with `None` and the original thread ID. The completed first step is available from its checkpoint. The pending second step starts again, including its sleep, before the third step runs. This illustrates why a retried node must handle any external action it may already have performed. Restarting the kernel clears this in-memory saver.

## 10. Human-in-the-loop chat

```mermaid
flowchart TD
    A["Caller sends a message with a thread ID"] --> B["Chat pauses for approval"]
    B --> C["Caller resumes the same thread with a decision"]
    C --> D{"Is the input exactly lowercase no?"}
    D -->|Yes| R["Append the rejection message"]
    D -->|No| M["Send the message history to Gemini"]
    M --> G["Append the model reply"]
    R --> E([END])
    G --> E
```

**Pause and resume.** The approval question crosses a boundary between the graph and its caller. The checkpointer retains progress while a person decides. The caller sends the answer back on the same thread, and the resumed node uses it as the return value of the interrupt. The accepted decision values are part of this interface.

**An interrupt crosses the caller boundary.** The graph topology is START → chat → END. Inside `chat`, `interrupt(...)` suspends execution before the model call. The caller reads the question from `result["__interrupt__"][0].value`, collects a decision, and passes it back with `Command(resume={"approved": user_input})` and the same thread configuration. The node re-enters, and the interrupt delivers the supplied decision. The `add_messages` reducer merges the returned AI message into the conversation.

**Two details affect a fresh run.** The input prompt suggests `y/n`, but only the exact string `no` takes the rejection branch. Entering `n` calls the model. Also, the notebook references several names without importing them. Run these imports before the graph-building cells in a fresh kernel.

```python
from langchain_core.messages import AIMessage
from langgraph.checkpoint.memory import InMemorySaver as MemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt
```

## 11. Subgraph with separate state

```mermaid
flowchart LR
    S([START]) --> A["answer · write answer_eng"]
    A --> I
    subgraph W["Parent translate node · translate_answer"]
        I["Map answer_eng to input_text"] --> C["Invoke child · START → translate_text → END"]
        C --> O["Map translated_text to answer_hin"]
    end
    O --> E([END])
```

**A child graph with a private schema.** The wrapper is an adapter. It decides which parent value becomes the child's input and which child result the parent receives. That makes it possible to reuse the translator in another workflow whose state uses different field names.

**Two schemas need a mapping.** The parent owns `question`, `answer_eng`, and `answer_hin`. The translator owns `input_text` and `translated_text`. After the parent generates the English answer, its `translate` node calls the compiled child with just that answer under the child's input key. When the child finishes, the wrapper reads the translated text and returns it under the parent's Hindi answer key.

**Trace the contract.** For “What is quantum physics,” the child receives the generated explanation as its source text. Passing the original question would translate the question itself. The explicit mapping lets another parent reuse this translator with different field names, provided it supplies `input_text` and reads `translated_text`.

## 12. Subgraph with shared state

```mermaid
flowchart LR
    S([START]) --> A["answer · write answer_eng"]
    A -->|answer_eng| CS
    subgraph C["Parent translate node · compiled subgraph"]
        CS([Child START]) --> T["translate_text · write answer_hin"] --> CE([Child END])
    end
    CE -->|answer_hin| E([END])
```

**Composition through shared keys.** Registering the compiled child directly works because the child can read and write keys that the parent understands. The benefit is less mapping code. The cost is that both graphs must agree on what those keys mean. Trace the writer and reader of each key before changing the schema.

**Use a compiled graph as a node.** Both builders use `ParentState`. The parent registers the compiled translator with `add_node("translate", subgraph)`. When execution reaches it, the child reads `answer_eng` and returns an `answer_hin` update through the shared schema. The final parent state retains the original question and both answers.

**Compare the composition choices.** Workflows 11 and 12 both make an English answer and translate it into Hindi. In 11, a wrapper owns the field mapping, so the translator can keep its own vocabulary. In 12, the matching keys remove that conversion step and make their meaning a contract between parent and child. As a review exercise, imagine renaming the parent's `answer_eng` to `english_text`. In 11 the wrapper can absorb the rename. In 12 the node that writes the key and the child that reads it must agree on the new name.

## 13. Guardrails crash course

The diagram follows the final healthcare agent. The earlier sections introduce each middleware mechanism separately.

```mermaid
flowchart TD
    U[User message] --> F{Blocked topic in first message?}
    F -->|Yes| B[Return refusal]
    F -->|No| P[Redact email and mask credit card on input]
    P --> M[Healthcare agent model]
    M -->|Symptom or medication lookup| T[Run simulated lookup]
    T --> M
    M -->|Book appointment| H[Pause for human decision]
    H -->|Approve| A[Run simulated booking]
    A --> M
    H -->|Reject| R[Return rejection to model]
    R --> M
    M -->|Final reply| V[Check for medical disclaimer]
    V --> E[Return reply]
```

**Different checks protect different steps.** A keyword check is reproducible and easy to inspect. A model judge can consider context, but its verdict depends on the prompt and model. The demo labels any verdict without the substring UNSAFE as safe, so an empty or unexpected reply can pass. PII middleware handles a separate problem. Redaction replaces a detected value, masking retains a limited visible portion, and blocking stops processing on a match. Human approval governs whether a proposed tool call executes.

Compare a keyword filter with a model asked to classify the same inputs as `SAFE` or `UNSAFE`. Then follow a request through LangChain middleware. A before-agent hook can stop a request, PII middleware can redact an email address, and an after-agent hook can replace a flagged reply.

The tool approval exercise pauses a simulated email or database operation and resumes it with a decision on the same thread. The final healthcare example combines input filtering, PII redaction, and human approval for appointment booking.

## License

This project is available under the terms in [LICENSE](LICENSE).
