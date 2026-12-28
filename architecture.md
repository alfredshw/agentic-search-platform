# Architecture

How the code is built and why it has this shape. Read it before changing code. It does not
repeat the details kept elsewhere:

| For | See |
|---|---|
| Every option, and the form of each custom function | [application-description.md](application-description.md) |
| Each stage, marker and cache key | [pipeline-and-keystore.md](pipeline-and-keystore.md) |
| Workbench files and commands, and the rules for using them | [workbench.md](workbench.md) |
| The reason behind a single decision, working rules, open issues | [design-and-handoff.md](design-and-handoff.md) |
| Code style | [coding-style.md](coding-style.md) |

The application is called "AI Search Agent". The code folder and the Python package are
still called `rag`.

## Purpose

The system compares many pipeline configurations on the same questions and chunks. Two
needs follow, and they explain most of the design:

- **Comparable results.** The data of a trial is fixed, every setting is written out,
  and the result of every stage is kept for inspection.
- **Low cost.** LLM calls cost money. A result is stored once and reused by every
  configuration that reaches the same point with the same settings.

## Overview

```mermaid
flowchart LR
    SPEC[Experiment spec] -->|generate_experiments| TC
    TC[Trial config] -->|create_workbench| WB
    DATA[Queries and chunks] -->|create_workbench| WB
    WB[(Workbench:<br/>fixed inputs, results)] -->|run_pipeline| PIPE
    IDX[(Indexes)] -->|search| PIPE
    PIPE[Pipeline:<br/>stages per query] <-->|stage results| CACHE[(SQLite cache)]
    PIPE -->|write_workbench| WB
    WB -->|inspect_run, query_lib, CSV files| USER[Inspection]
    WB <-->|save and load| CP[(Checkpoint:<br/>workbench and cache)]
```

1. The user writes a **trial config**, or generates one from an experiment spec.
2. `create_workbench` validates it, checks or builds the indexes, copies all inputs into
   the workbench and empties the cache.
3. `run_pipeline` runs each pipeline configuration on the selected queries. Each stage
   reads its parent's record from the cache and stores its own.
4. At the end of a run the results are copied from the cache to the workbench, where
   people and agents read them.

## Terms

| Term | Meaning |
|---|---|
| Trial | The pipelines run together on one set of queries, chunks, indexes and boxes. Results are compared within a trial, not between trials |
| Pipeline configuration | One `PipelineConfig`: the setting of every stage. `config_idx` is its number in the trial |
| Subquery | One of the search questions the rewriter makes from a query. Without a rewriter, the query itself is the only one |
| Stage | One step with its own stored record, such as fusion or generation |
| Node | The record a stage stores: a Pydantic model from `main_schema.py` |
| Selection | How a retriever or reranker is chosen: fixed (its own config), `llm_select_retriever`, `llm_select_reranker` or `custom_selector` |
| Box | Named retrievers or rerankers with descriptions, for the last two selections to choose from |
| Marker | An empty cache record: "this group of stages is complete for this query" |
| Scope | Where a record belongs: its query index and subquery index |

Names in the code that do not explain themselves:

| Name | Meaning |
|---|---|
| `S`, `Stage` | The list of stages in `code/config.py`. `S.QUERY_RERANK.id` is a stage's number, `.node` its record class |
| `keybag` | The `KeyStore` of one configuration. Stage modules get only its `keys`: stage ID to cache key |
| `p_key`, `p_node` | The key and the record of the parent, the stage before |
| `q_idx`, `subq_idx`, `retriever_idx` | A query's ID in the query file; a subquery's position, counted on through the `itr` rounds; a single retriever's position in a hybrid |
| `itr` | The iterative rewriter: search, judge the evidence, search again |
| `MACRO_...` | The stage IDs of the markers |
| `SUBQUERY_RAW_RESULT`, `QUERY_RAW_RESULT` | The fused chunks of one subquery (the retriever's output); the fused chunks of the whole query |
| `QUERY_RESULT` | The context text given to the generator |
| "rewritten query" | In comments and docs: the query level, after the subqueries are joined into one list |
| `chunk_store` | Every chunk of the trial by chunk ID. A `ChunkResult` holds an ID, score and rank, never the text |
| `averge_input_tokens`, `answer_Generation` | Misspelled, but part of the stored records and CSV headers. Do not correct them in passing |

## Code structure

```mermaid
flowchart TD
    ENTRY["Entry points<br/>workbench.py, pipeline.py, inspect_run.py,<br/>generate_experiments.py, greedy_search.py"]
    STAGE["Stage modules<br/>src/rag/code: one per stage"]
    INFRA["Infrastructure<br/>keystore.py, cache.py, config.py, trial_image.py"]
    IMPL["Implementations<br/>rewriter, retriever, fusion, reranker,<br/>security, generation, evaluation"]
    LOW["Services<br/>input_preparation, indexing, injection, llm, local_work"]
    SCHEMA["Schema<br/>configurations and nodes"]

    ENTRY --> STAGE
    ENTRY --> INFRA
    ENTRY --> LOW
    STAGE --> INFRA
    STAGE --> IMPL
    IMPL --> LOW
    IMPL --> SCHEMA
    LOW --> SCHEMA
    INFRA --> SCHEMA
```

| Part of `src/rag/` | Responsibility |
|---|---|
| `schema/` | Configuration classes, their IDs and validation, and the nodes (`main_schema.py`). Runs no stage |
| `code/` | The run itself: stages, keys, cache, workbench. See the next table |
| `rewriter/`, `retriever/`, `fusion/`, `reranker/`, `security/` (guards), `generation/`, `evaluation/` | What the stages do, without cache keys |
| `indexing/` | Loads and searches BM25, dense and SPLADE indexes. Never builds one |
| `injection/` | Loads and checks queries and chunks, computes the source key, cuts documents into chunks |
| `input_preparation/` | Work before a run: makes query and chunk files (`chunk_n_query/`), checks and builds indexes (`indexing/`, called by `create_workbench`) |
| `llm/` | `LLMClient`, which every LLM call goes through: retries, errors, token counts |
| `local_work.py` | The lock for searches and local models |
| `paths.py` | The only place that decides where project data is |

| File in `src/rag/code/` | Responsibility |
|---|---|
| `pipeline.py` | The run: order of the stages, parallel queries, failures, top N |
| `iterative_rewrite.py` | The rounds of `itr`, which replace the rewrite and search steps |
| `keystore.py` | Which cache key each stage uses |
| `cache.py` | Reads, writes and cleans up SQLite records |
| `config.py` | The stage IDs, the node type of each stage, and the tags used in keys |
| `workbench.py` | Creates, updates, saves and restores the workbench |
| `trial_image.py`, `trial_results.py` | Copy the results of a run to the workbench: as nodes, and as CSV files |
| `lib/query_lib.py`, `inspect_run.py` | Read those results, in Python and in the terminal |
| `production/pipeline_production.py` | Shadow evaluation: run sampled production questions through several pipelines and judge the answers; only reads the workbench |
| `generate_experiments.py`, `greedy_search.py` | Make the pipelines of a spec; search a spec section by section, with one `run_pipeline` call per round |
| The other modules | One stage each: load the parent record, call the implementation, store the result |

### One run through the code

```text
run_pipeline                load the workbench, check the selections, find the indexes
  run_configurations        for one configuration after another:
    run_queries             run its queries in parallel threads
      run_query             run every stage of one query, in this order:
        query_dataset, query_variant, query_guard
        rewritten_query, retrievermap                      | with itr, iterative_rewrite.py
        per subquery: subquery, retrieval_run              | runs these three lines
          retrieval_result, retriever_fuse                 | in rounds           [310]
        per subquery: subquery_guard                                             [320]
        rerankermap; per subquery: subquery_rerank                               [330]
        per subquery: subquery_llm; then subquery_result                         [340]
        subquery_fuse, query_metrics_fuse
        rerankermap, query_rerank, query_metrics_rerank
        query_result, generate_result, output_guard, query_metrics_generation
    dataset_evaluation      average its queries: retrieval, generation, time and tokens
  write_workbench           copy the results to the workbench
```

`[310]` to `[340]` are the markers: when one is stored, a repeated run skips those stages.
The choices of `retrievermap` and `rerankermap` are always loaded, because later keys need
them.

### Where to look

Paths are under `src/rag/`, tests under `src/test/`.

| To change or debug | Start in | Tests |
|---|---|---|
| An option or its validation | `schema/<part>_config.py`. Rules across stages: `schema/pipeline_config.py` | `schema/` |
| Stage order, parallel queries, failures | `code/pipeline.py` | `pipeline/test_pipeline`, `test_query_based_pipeline` |
| Generation for the top N only | `code/pipeline.py` | `pipeline/test_selective_generation` |
| A result that is stale, or computed again | `code/keystore.py`, then `code/cache.py` | `pipeline/test_key_store`, `test_nested_retriever_keys`, `test_query_cache` |
| Rewriting | `rewriter/`, `code/rewritten_query.py`, `code/iterative_rewrite.py` | `rewriter/`, `pipeline/test_iterative_pipeline` |
| Choice of retriever or reranker | `code/retrievermap.py`, `code/rerankermap.py` | `pipeline/test_create_retrievermap`, `test_custom_retriever_selector`, `test_custom_reranker_selector` |
| Search | `retriever/retrieval.py`, `retriever/grep.py`, `indexing/retrievers/` | `pipeline/test_retrieval_dispatch`, `test_grep_retriever` |
| Fusion | `fusion/fuse_methods.py` | `pipeline/test_fusion_and_variants`, `schema/test_custom_fusion` |
| Reranking | `reranker/reranker.py` | `reranker/` |
| Guards | `security/<input, retrieval or output>_guard.py`, `security/common/classifier.py` | `security/` |
| Generation | `generation/generator.py` | `generation/test_final_stages`, `test_custom_generator` |
| LLM errors, retries, token counts | `llm/llm_api.py` | `generation/test_llm_hardening` |
| Metrics | `code/query_metrics_*.py`, `evaluation/`, `code/dataset_evaluation.py` | `generation/test_retrieval_evaluation`, `test_query_evaluation` |
| Trial config, indexes | `schema/trial_config.py`, `input_preparation/indexing/build_retrievers.py` | `injection/` |
| Workbench, checkpoints | `code/workbench.py` | `pipeline/test_workbench*` |
| Specs, greedy search | `schema/experiment_spec.py`, `code/generate_experiments.py`, `code/greedy_search.py` | `schema/test_experiment_spec`, `pipeline/test_generate_experiments`, `test_greedy_search` |
| Query and chunk files | `input_preparation/chunk_n_query/`, `injection/pipeline_inputs.py` | `injection/`, `test_data_source_workflow.py` |

### What a stage looks like

A stage module has a `build_nodes` function with these steps:

1. Look up its own key. If the record exists, return.
2. Load the parent record. If it is missing, raise an error.
3. Call the implementation.
4. Store the node under its own key.

So a stage can run again at any time without cost, and a run that stopped continues by
running everything again. `src/rag/code/retrieval_run.py` is the model for new stages.

Two cases differ. The iterative rewriter passes `rebuild=True`, which skips step 1: each
round adds to the query's rewrite record. The dataset evaluations have no step 1: they are
computed on every run.

### Rules to keep

- **Imports point downward** in the diagram. Implementations do not import stages, and
  `schema/` imports only `paths.py`. One leftover breaks the rule:
  `rewriter/generate_sub_queries.py` imports `rag.code.config` and `rag.code.cache`, and
  uses neither.
- **Only the key store builds keys.** Stages look their key up by stage ID.
- **Everything a result depends on is in its key.** A setting missing from the key gives
  wrong results without an error.
- **Only `pipeline.py` and `iterative_rewrite.py` decide the order of stages.** A stage
  never calls the next one; it reads its parent's stored record.
- **`local_work_lock` is never held during an LLM call.** It would make the parallel
  queries wait for each other.
- **Queries run in parallel threads,** so stages and implementations do not change shared
  data.
- **Raise `ValueError` only for a problem of one query,** such as an unusable reply. It
  fails that query and the run goes on (see "Errors").

## Main design ideas

### 1. Configurations are data with an identity

Every setting that affects a stage is a Pydantic model with an `id`: a hash of its
fields (`HashId`). Equal settings have equal IDs, whatever pipeline they are in. All
stage fields of a `PipelineConfig` are required, and "off" is written as
`{type: passthrough}`, so a saved configuration always says what ran.

The ID covers every field, also one left at its default. So a new field in a configuration
class changes the ID of every configuration of that class, and their old cache records are
not found again. This is accepted: do not add special cases to keep an old cache.

### 2. A cache key is the path that led to a result

A stage's key is its parent's key plus the IDs of its own settings. The first key is a
hash of all queries in the trial's query file and all its chunks.

```text
source data → variant → input guard → rewrite → retrieval → ... → generation → metrics
```

- Changing a setting changes the key of its stage and of every stage after it. The
  earlier stages keep their keys and are not run again.
- Two pipelines share results up to the first stage where they differ. `config_idx` is in
  no key.
- The queries selected for a run are in no key either, so a run on more queries computes
  only the new ones. Editing the query or chunk file changes every key.
- Keys follow settings, not content. Two different settings that happen to give the same
  output do not share later stages. This is accepted: comparing content was judged error
  prone.
- Some keys end in a tag from `code/config.py`. A tag marks a change in what a stage
  stores that no setting shows.

What a key cannot see is the user's responsibility: the code of a custom function (its
`version`), the LLM provider (`llm_cache_id`), and the files of an index that keeps its
name.

### 3. The cache is working storage; the workbench is the record

| | Cache (`workspace/cache/pipeline.db`) | Workbench (`workspace/workbench/`) |
|---|---|---|
| Holds | Records of every run since `create_workbench` | Fixed inputs, and the results of the latest completed run |
| Written | During a run, stage by stage | By `create_workbench`, and at the end of a run |
| Found by | Key and scope | Configuration, query and stage |
| After a stopped run | Keeps the finished stages | Unchanged |

The workbench is internal. Users keep their inputs outside it and never edit its files. A
**checkpoint** is a copy of the workbench with the cache records its trial needs.

### 4. A retriever is a black box

A retriever, single or hybrid, takes a subquery and returns ranked chunks. A hybrid's
fusion is inside the box; a retriever has no reranker of its own. The pipeline's guard and
reranker come after it, so changing them does not search again. The search itself is stored
per single retriever, so a hybrid and its component alone share search results.

### 5. Choosing is a stage of its own

When an LLM or the user's function chooses a retriever or reranker, the choice is stored
as a node. A later run uses the stored choice instead of asking again. The stored node
holds the chosen configuration itself, not its name, so later stages do not need the box.

### 6. Markers skip groups of stages

A query has many records per subquery. Four markers record that a whole group is
complete, so a repeated run does not check every record. The choices and the branch keys
are still loaded, because later stages need them.

## How a run executes

- **Configurations run one after another**, so each one finds the results of those before
  it.
- **The queries of one configuration run in parallel** threads, because most time is spent
  waiting for LLM replies. Each query has its own SQLite connection and writes only its own
  records.
- **Local work runs one at a time.** Searches, embedding models and the local
  cross-encoder share one lock (`local_work_lock`).
- **Indexes are loaded on the first search** and shared, then released at the end of the
  run.
- **Dataset averages are computed on every run**, after all queries of a configuration,
  because a query that failed before can have results now.
- **With `top_n` below the number of configurations, the trial runs twice:** first every
  configuration without generation, to rank them by their retrieval scores, then again with
  generation for the best N. `top_n=0` is one run without generation. See "Generating only
  the top N configurations" in [pipeline-and-keystore.md](pipeline-and-keystore.md).
- **Every LLM call goes through `LLMClient.call_llm`:** a 60-second timeout, 3 retries, and
  one more try with twice the token limit when a reply is cut off. Three functions give the
  client with the API key and URL of their group:

| Function | Used by |
|---|---|
| `get_client` in `rewriter/client.py` | Rewriters, the `llm_select_retriever` and `llm_select_reranker` selections, LLM rerankers, grep |
| `_client` in `security/common/classifier.py` | The guards |
| `get_client` in `generation/generator.py` | The generator, LLM fusion |

### Errors

`is_query_failure` in `pipeline.py` decides what an error does:

| Error | Effect |
|---|---|
| `LLMError`: a call that failed after its retries, or a cut-off or empty reply | Only that query stops. It is reported, and the next run tries it again |
| `ValueError`: a reply or a custom function's result that cannot be used | The same |
| A missing API key, a refused one, or no credit (`MissingAPIKeyError`; status 401, 402, 403) | The run stops |
| Any other error | Treated as a bug: the run stops |

Pydantic's `ValidationError` is a `ValueError`. So a bug that builds a node wrongly shows up
as failed queries, not as a stopped run. After a code change, look at the failed queries too.

A run that stops does not update the workbench. Finished stages stay in the cache.

## Checking a change

```bash
pytest                                        # every test, in under a minute
pytest src/test/pipeline/test_key_store.py    # one file
python -m rag.code.inspect_run trace          # the last run: where evidence was lost
```

- The tests use stand-in data and clients: no API key, no cost.
- To test a whole run, build a trial with `make_trial` and `BASE_STAGES`
  (`src/test/pipeline/experiment_helpers.py`) and a custom search function, in a temporary
  folder. `test_query_based_pipeline.py` shows how.
- A real run makes paid LLM calls, and `workbench create` replaces the user's workbench and
  empties the cache. Read "Working with the workbench" in [workbench.md](workbench.md) first.
- `chunks.json`, `trial_image.json` and `nodes_by_stage.pkl` are tens of megabytes. Do not
  read them whole: use `inspect_run`, `query_lib` or the CSV files.

## Extending the system

| To add | Change |
|---|---|
| Your own retriever, selector, fuser, reranker, generator, guard or metric | Nothing. Name the function in the configuration: see "Custom functions" in [application-description.md](application-description.md) |
| An option of an existing stage | See "A new option" |
| A built-in reranker | Its class in `schema/reranker_config.py`, listed in `LeafRerankerConfig`, and its branch in `rerank_chunks` (`reranker/reranker.py`). A local model runs under `local_work_lock` |
| A built-in fusion method | Its class in `schema/fusion_config.py`, listed in `FusionConfig`, and its branch in `fuser` (`fusion/fuse_methods.py`) |
| A rewriting strategy | `RewriteStrategy` and its prompt in `schema/rewriter_strategy.py`. If it gives one subquery, also `_SINGLE_OUTPUT` in `rewriter_config.py` |
| A guard check | `GuardCheck` in `schema/guard_config.py`, and its description in the `SYSTEM_PROMPT` of the guards that offer it |
| A built-in metric | `retrieval_metrics` in `code/query_metrics_rerank.py`, or `evaluate_answer` in `evaluation/answer_metrics.py`. Change the tag in that metric's key, so caches compute it again |
| A new type of custom function | Subclass `CustomFunctionConfig` and set `function_type`. Loading and copying the file then work |
| A prebuilt retriever type, or a stage | See below |

### A new option

1. Add the field to the stage's class in `schema/`. It is then part of the ID, and so of the
   key of this stage and of every later one.
2. Use it in the implementation; most stages pass the whole configuration on.
3. Add it to the `create_*` function in the same file, which notebooks use.
4. Describe it in [application-description.md](application-description.md).

If a stage depends on something outside its own configuration, `KeyStore` must add that to
the key. The trial's `top_k_metrics` in the retrieval metrics keys is an example.

### A new prebuilt retriever type

1. In `schema/retriever_config.py`, add a build settings class to `IndexSettings`, and a
   `PrebuiltIndexRetriever` subclass with its `type` and query settings to
   `SingleRetrieverConfig`.
2. Write an index class in `indexing/retrievers/` with `files`, `index_paths = {}`, the
   class methods `build(chunks, settings, folder)` and `load(settings, folder)`, and the
   methods `search` and `close`. `indexing/index_registry.py` describes them.
3. In `indexing/index_registry.py`, add the settings class to `SETTINGS_TYPES` and the index
   class to `get_index_class`. In `schema/trial_config.py`, add the type's group,
   `<type>_path`, to `IndexPaths`, and the type to `INDEX_SETTINGS`.
4. If the type has query settings of its own, pass them to the index's `search` in
   `retrieve_chunks` (`retriever/retrieval.py`), as for BM25.

The workbench and the stages do not change.

### A new stage

1. A node in `main_schema.py` and a stage ID in `code/config.py`.
2. A module with `build_nodes`.
3. A key in `KeyStore` that contains every setting the stage depends on, and the keys of
   the stages after it extended from it.
4. The call in `run_query`, inside the marker group it belongs to. A stage of the search
   rounds also goes into `itr`, and its records into `delete_partial_rounds`
   (`iterative_rewrite.py`).
5. For a subquery stage: its key table in `KeyStore`, filled and cleared like the others, and
   its ID in `_load_key_store` (`keystore.py`) and in `_SUBQUERY_STAGES` (`trial_image.py`).
6. If its node stores `ExecutionMetrics`: an entry in `EXECUTION_STAGES`
   (`dataset_evaluation.py`) and a field with the same name in `MetricsEvaluationResult`.
7. If it can remove chunks: an entry in `CHUNK_STAGES` (`query_lib.py`), so `trace` can name
   it.
8. If it has a setting: a field in `PipelineConfig`. The field is required, so the example
   configs, the specs and `BASE_STAGES` in the tests need it too.

Item 3 matters most, because a mistake there gives no error.

## Accepted limits

- **Markers and branch records are cleaned independently.** Above 1,000,000 rows, cleanup
  can delete a branch record and keep its marker. The records of the current run are
  protected. The user accepted this; do not add dependency tracking.
- **A skipped branch keeps its stored nodes as they were.** Do not add scans or rewrites
  for it.
- **An interrupted iterative query can mix old and new results.** See "Open design issue:
  iterative resume" in [design-and-handoff.md](design-and-handoff.md).

## Not part of the application

A search in the code also finds these. Do not use them as examples:

| Path | State |
|---|---|
| `src/rag/llm/info/`, `src/rag/data_source/`, `src/rag/schema/dataset.py` | Nothing in the application uses them |
| `experiments/` | Records of past trials. The older ones use config forms that no longer load |

Classes in `schema/` that no pipeline can use are listed under "In the code, but not
available" in [application-description.md](application-description.md).

## Planned

### Retriever display names (agreed, not built)

- Each retriever config gets a required name, stored in the retrieval nodes so they can be
  read on their own.
- The name is for display only. It must not enter any ID, change the search or cause a
  cache miss. The nested design (`RetrieverEntry`, `HybridConfig`) stays.
- A stored node keeps the name it was written with, also after the name changes. Do not
  add a refresh or an invalidation for this. Older nodes may have no name.
- `RetrievalResult.retriever` holds the retriever's `type`. `load_grep_searches`
  (`rewritten_query.py`) finds grep by it, so a name must not replace it.

### Poison tracking (direction only)

The user plans to put prompt injections, jailbreaks and personal data into the source
documents. The preferred direction is to collect the related results after a run, not to
add tracking to each stage. Metadata, matching rules and reports are not decided; do not
invent them without discussion.
