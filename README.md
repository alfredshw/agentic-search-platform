# Enterprise Agentic Search Hub

**Build many versions of a RAG pipeline, run them on the same questions, and see which one is really better, and why.**

Retrieval-augmented generation (RAG) has many moving parts: how to search, whether to rewrite the question,
how to rerank, how much text the LLM should read. This project makes each of them a setting. You describe the
pipelines in YAML or Python, and it runs them, scores them and shows where each one lost the right document.
Every step is cached, so a new idea costs only the LLM calls it changes.

- **[See a full experiment](notebooks/notebook_walkthrough.ipynb)**: a notebook with its results, readable here on GitHub
- **[Run it from the terminal](docs/cli-walkthrough.md)**: the same experiment, step by step

## What a result looks like

Does it help to let an LLM rewrite the question before searching? Three pipelines, 50 questions from
[MultiHopRAG](https://huggingface.co/datasets/yixuantt/MultiHopRAG), whose questions need facts from several
news articles:

| Pipeline | Articles found (recall@10) | Exact match | Tokens per question | Seconds per question |
|---|---|---|---|---|
| No rewriting | 0.69 | 0.66 | 3,284 | 8.5 |
| Split into subqueries | 0.63 | 0.60 | 3,500 | 11.0 |
| Search in rounds | 0.71 | 0.62 | 21,018 | 26.1 |

**The simplest pipeline is the one to use.** The differences in exact match can be chance (sign test, every p
above 0.5), and searching in rounds uses 6 times the tokens.

The trace shows why rewriting did not pay off. It does find more: 5 of the right articles were never found,
against 18 without it. But the results of the subqueries then compete for the same 10 places, and splitting
the question loses 39 articles there, against 14. The part to improve is how the results are combined.

A [second test](experiments/multihoprag_rewriter_test_50/protocol.md), with its rules written before the run,
could not tell the three apart either.

## How it works

```mermaid
flowchart LR
    Q[Question] --> V[Variation<br/>and input guard]
    V --> W[Rewriting]
    W --> R[Search]
    R --> S[Guard and rerank<br/>each subquery]
    S --> F[Merge<br/>and rerank]
    F --> G[Answer and<br/>output guard]
    G --> E[Scores]
    S -. "search in rounds" .-> W
```

| Stage | Options |
|---|---|
| Question variation | Typing errors, injected text, clean-up: tests how robust a pipeline is |
| Rewriting | Off, split or expand with an LLM, your own prompt, or search in rounds until the evidence is enough |
| Search | BM25, dense vectors, SPLADE, or a hybrid of them; exact phrases (grep); Postgres (pgvector), Qdrant, Chroma, Pinecone and Milvus; an LLM can choose the search tool for each subquery |
| Reranking | Cross-encoder, embeddings, MMR, LLM (one chunk at a time or a list), metadata, or several combined |
| Merging | Reciprocal rank fusion, CombSUM, interleaving |
| Guards | Prompt injection, personal data, secrets, off-topic, groundedness and more |
| Scores | Recall, precision, MRR and nDCG for the search; exact match and token F1 for the answer; time and tokens |

Every stage can be switched off, and search, reranking, merging, answering and scoring also accept your own
Python function.

## What it is good at

- **Paying once.** Each stage's result is stored under a key made from the settings of every stage before it.
  Pipelines that start the same way share results. Repeating the 150 answers above took 6 seconds and no LLM
  call.
- **Continuing after a failure.** A failed LLM call costs one question, not the run. Running again retries only
  what is missing.
- **Trying many pipelines.** List the options of each stage, and it builds every combination, a random sample
  of them, or one change at a time. A greedy search picks the best option stage by stage.
- **Explaining a score.** For any question, compare the pipelines side by side, or follow the right documents to
  the stage that lost them.
- **Catching mistakes before they cost money.** Configs are checked by Pydantic, and an index built from other
  chunks is refused, before the first LLM call.
- **Testing on live questions.** Shadow evaluation runs sampled production questions through other pipelines and
  has a judge model score the answers. Users never see them.

## Get started

You need Python 3.12 or later and a key for an LLM provider with an OpenAI-compatible API.

```bash
git clone https://github.com/alfredshw/rag-agent.git
cd rag-agent
pip install -e ".[dev]"
echo "DEEPINFRA_API_KEY=your-key" > .env
```

Then choose one:

- **Notebook:** `jupyter notebook notebooks/notebook_walkthrough.ipynb`. It downloads the dataset, builds the
  indexes and runs the experiment above.
- **Terminal:** follow the [command-line walkthrough](docs/cli-walkthrough.md).

Once the data and indexes exist, a trial is two commands:

```bash
set -a; source .env; set +a    # the commands do not read .env themselves

python -m rag.code.workbench create --trial-config configs/pipeline_demo.yaml    # checks everything, calls no LLM
python -m rag.code.pipeline --samples 1                                          # try one question first
```

`create` replaces the current trial and empties its cache. Save a trial you want to keep first, with
`python -m rag.code.workbench save FOLDER`.

### Example configs

| File | Shows |
|---|---|
| [pipeline_demo.yaml](configs/pipeline_demo.yaml) | Five pipelines that use almost every feature |
| [trial_config.yaml](configs/trial_config.yaml) | Every field of a trial, explained |
| [experiment_spec.yaml](configs/experiment_spec.yaml) | Options per stage that become 360 pipelines |
| [greedy_trial_config.yaml](configs/greedy_trial_config.yaml) | A greedy search, stage by stage |
| [custom_functions/](configs/custom_functions/) | Your own search, reranking, merging, answers and metrics |

## LLM provider

With only `DEEPINFRA_API_KEY` set, every LLM stage uses DeepInfra. For another provider, set a key and a URL
for each group of stages in `.env` (ignored by git):

```bash
REWRITER_API_KEY=your-key
REWRITER_BASE_URL=https://api.example.com/v1
GUARD_API_KEY=your-key
GUARD_BASE_URL=https://api.example.com/v1
GENERATOR_API_KEY=your-key
GENERATOR_BASE_URL=https://api.example.com/v1
```

| Group | Stages |
|---|---|
| `REWRITER` | Rewriting, LLM choice of search tool and reranker, LLM reranking, the grep retriever |
| `GUARD` | All guards |
| `GENERATOR` | The answer |

- Set the key and the URL of a group together, or one provider gets the other's key.
- The cache does not record the provider. After changing it, add `--llm-cache-id NEW_NAME` to the run, or old
  answers are reused.
- Eight questions run at a time. For a provider with a low rate limit, use `--max-parallel-queries 1`.

## Project layout

| Path | Contents |
|---|---|
| `src/rag/code/` | The pipeline, cache, workbench and experiment generators |
| `src/rag/schema/` | Pydantic models of the configs and results |
| `src/rag/` (other folders) | The stages: rewriting, search, reranking, merging, guards, answers and scores |
| `src/test/` | The tests |
| `configs/` | Example configs and custom functions |
| `experiments/` | Protocols and results of past experiments |
| `notebooks/`, `docs/` | The walkthroughs and the documentation |

## Tests

```bash
pytest
```

More than 700 tests cover the configs, every stage, the cache keys and recovery after a failure. They use
stand-in data and LLM clients, so they need no API key.

## Current limits

- The built-in answer scores compare words, not meaning: "ChatGPT, Yes" is not an exact match for "ChatGPT".
- The input and output guards record what they find but do not stop an answer. The guard on search results can
  remove a chunk.
- Pinecone has been tested only against its local emulator. Postgres, Qdrant, Chroma and Milvus were tested on
  running servers.
- It runs on one machine and stores results in SQLite. It is a tool for experiments, not a hosted chat service.

## Documentation

| Topic | Document |
|---|---|
| Every setting, with examples | [user-guide.html](docs/user-guide.html) (download it and open it in a browser) |
| How the code is built, and why | [architecture.md](docs/architecture.md) |
| Stages and cache keys in detail | [pipeline-and-keystore.md](docs/pipeline-and-keystore.md) |
| Generating many pipelines | [experiment-spec.md](docs/experiment-spec.md), [greedy search](docs/base-spec.md) |
| Saving, loading and inspecting trials | [workbench.md](docs/workbench.md) |
| Search in rounds | [retrieval-agent.md](docs/retrieval-agent.md) |
