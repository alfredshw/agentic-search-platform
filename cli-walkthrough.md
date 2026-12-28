# Command-line walkthrough

This guide runs a full experiment from the terminal, step by step. It is the same experiment as
[notebooks/walkthrough.ipynb](../notebooks/walkthrough.ipynb): 50 questions of the
[MultiHopRAG](https://huggingface.co/datasets/yixuantt/MultiHopRAG) dataset, through three pipelines
that differ only in how they search.

| Pipeline | What it does with the question |
|---|---|
| 0. No rewriting | Searches with the question as it is |
| 1. Decomposition | An LLM splits it into up to 3 subqueries, which are searched together |
| 2. Iterative | An LLM searches, reads what it found and searches again, for up to 3 rounds |

**Choose where to start:**

- **You ran the notebook:** do step 1, then [load its saved trial](#start-from-the-notebooks-results).
  Its results are reused, so nothing is paid for twice.
- **You start from nothing:** follow every step. The run in step 7 makes several hundred LLM calls and
  takes about 7 to 10 minutes.

## 1. Set up the terminal

You need Python 3.12 or later and a `DEEPINFRA_API_KEY` in `.env` (the [README](../README.md#llm-provider)
explains other providers). Install once, from the project root:

```bash
pip install -e ".[dev]"
```

Then, in every new terminal:

```bash
set -a; source .env; set +a                       # the commands do not read .env themselves
export RAG_WORKSPACE_DIR=workspace/walkthrough    # keep this experiment apart from your others
```

The workspace folder holds the current trial (`workbench/`) and the stored results (`cache/`). Without the
second line, the commands use `workspace/`, and step 5 would replace the trial you have there.

### Start from the notebook's results

The last step of the notebook saved its trial. This brings back its pipelines, results and cache:

```bash
python -m rag.code.workbench load workspace/walkthrough/saved_trial
```

```text
Restored workbench and database; configurations: 0, 1, 2
```

Continue with [step 7](#7-run-50-questions). Do not run step 5: `create` empties the cache.

## 2. Prepare the data

Download the dataset and turn it into one list of articles and one of questions:

```bash
python data/MultiHopRAG/raw/download_data.py
python -m data.MultiHopRAG.prepared_data.prepare_from_raw
```

Cut the articles into chunks of 900 characters that overlap by 200. The output folder must not exist yet:

```bash
python -m rag.input_preparation.chunk_n_query.prepare_dataset \
  --output-dir data/MultiHopRAG/chunks_900_200
```

This writes `chunks.json` (9,379 chunks) and `queries.json` (2,556 questions).

## 3. Build the indexes

One index for keywords (BM25) and one for meaning (dense vectors). The dense one runs an embedding model on
your computer, so it takes a while.

```bash
python -m rag.input_preparation.indexing.build_retrievers bm25 \
  data/MultiHopRAG/chunks_900_200/chunks.json data/MultiHopRAG/chunks_900_200/index/bm25

python -m rag.input_preparation.indexing.build_retrievers dense \
  data/MultiHopRAG/chunks_900_200/chunks.json data/MultiHopRAG/chunks_900_200/index/dense
```

## 4. Write the trial config

The config names the data, the indexes and the pipelines. A pipeline sets every stage, and a stage that is
off says `passthrough`. Pipelines 1 and 2 copy pipeline 0 (`<<: *shared`) and change only the rewriter.

Create the folder with `mkdir -p workspace/walkthrough`, and save this as
`workspace/walkthrough/trial_config.yaml`:

```yaml
trial_config:
  experiment_id: walkthrough
  queries_file: data/MultiHopRAG/chunks_900_200/queries.json
  chunks_file: data/MultiHopRAG/chunks_900_200/chunks.json
  top_k_metrics: 10   # the retrieval scores look at the 10 chunks the LLM reads

  index_path:
    bm25_path:
      - {index_name: keywords, path: data/MultiHopRAG/chunks_900_200/index/bm25}
    dense_path:
      - {index_name: meaning, path: data/MultiHopRAG/chunks_900_200/index/dense}

  pipeline_configs:
    - &shared
      config_idx: 0
      rewriter_config: {type: passthrough}
      query_variant: {type: passthrough}
      input_guard: {type: passthrough}
      retriever:
        type: hybrid
        components:
          - [{type: bm25, index_name: keywords, top_k: 20}, 0.5]
          - [{type: dense, index_name: meaning, top_k: 20}, 0.5]
        fusion: {scheme: rrf, top_k: 20}
      subquery_guard: {type: passthrough}
      subquery_reranker: {type: passthrough}
      subquery_llm_answer: {type: passthrough}
      subquery_fuser: {scheme: rrf, top_k: 10}
      query_reranker: {type: passthrough}
      generator:
        model_id: openai/gpt-oss-20b
        prompt: >-
          Answer using only the supplied context. Reply with the answer alone: a name, Yes or No.
          If the evidence is insufficient, reply: Insufficient information.
        params: {temperature: 0.0, max_completion_tokens: 4096}
      output_guard: {type: passthrough}

    - <<: *shared
      config_idx: 1
      rewriter_config:
        type: llm
        model_id: openai/gpt-oss-20b
        count_mode: max
        rewrite_strategy: decomposition
        num_subqueries: 3

    - <<: *shared
      config_idx: 2
      rewriter_config:
        type: itr
        model_id: openai/gpt-oss-20b
        count_mode: max
        num_subqueries: 3
        max_round: 3
```

## 5. Create the workbench

```bash
python -m rag.code.workbench create --trial-config workspace/walkthrough/trial_config.yaml
```

This checks the config, and that the indexes were built from these chunks. It calls no LLM, so a mistake
here costs nothing.

> **`create` replaces the current trial and empties its cache.** Save a trial you want to keep first
> ([step 10](#10-save-the-trial-and-load-it-again)).

## 6. Try one question

```bash
python -m rag.code.pipeline --query-ids 236
```

One question through all three pipelines shows whether the API key and the models work.

## 7. Run 50 questions

```bash
python -m rag.code.pipeline --samples 50
```

`--samples 50` picks 50 random questions, always the same ones. The terminal shows one line per finished
question, and ends with a summary:

```text
run finished in 0:06:49; results in workspace/walkthrough/workbench
  configuration 0: 50 of 50 queries worked; article_recall_at_k 0.688, token_f1 0.741, 8.5s per query, 2527 tokens in and 757 out per query
  configuration 1: 50 of 50 queries worked; article_recall_at_k 0.633, token_f1 0.688, 11.0s per query, 2582 tokens in and 918 out per query
  configuration 2: 50 of 50 queries worked; article_recall_at_k 0.710, token_f1 0.734, 26.1s per query, 18149 tokens in and 2869 out per query
```

**Run the same command again and it takes under a minute**, because every result comes from the cache. The seconds
and tokens in the summary are still those of the original LLM calls. If you loaded the notebook's trial, this
already happens the first time.

If a question fails, the others go on. List the failed ones with the command below, then repeat the run: only
those are tried again.

```bash
python -m rag.code.inspect_run failed
```

## 8. Compare the pipelines

The scores are CSV files in `workspace/walkthrough/workbench/evaluation_results/`:

| File | Contents |
|---|---|
| `retrieval_evaluation.csv` | How well each pipeline found the right articles |
| `generation_evaluation.csv` | How well its answers match the reference answers |
| `dataset_execution.csv` | Time and tokens |
| `answers.csv` | Every question, reference answer and answer |

Open them in a spreadsheet, or show one in the terminal:

```bash
column -s, -t < workspace/walkthrough/workbench/evaluation_results/generation_evaluation.csv
```

```text
config_idx  exact_match  token_precision     token_recall        token_f1
0           0.66         0.735               0.7533333333333333  0.7407619047619047
1           0.6          0.6783333333333332  0.7133333333333333  0.6884761904761905
2           0.62         0.71                0.7933333333333333  0.7336190476190477
```

Differences this small can be chance with 50 questions. The notebook tests that in its section 8, and finds no
pipeline that is clearly better. The iterative one uses about 6 times the tokens, so the simplest pipeline is
the one to use here.

## 9. Find out why

**One question in every pipeline:** its subqueries, the chunks found (✓ marks a chunk of an article that holds
the answer), the answers and their scores.

```bash
python -m rag.code.inspect_run compare 236
```

Part of the output:

```text
reranked, chunks
  config 0: 1703✓ 2771 632✓ 1702✓ 1421 4565 2776 9046 627✓ 521
  config 1: 2776 4565 632✓ 1703✓ 1700✓ 9046 660 146 2771 627✓
  config 2: 1700✓ 629✓ 1696✓ 1703✓ 641 1702✓ 648 680 657 658

answer, answer
  config 0: ChatGPT, Yes
  config 1: ChatGPT
  config 2: ChatGPT, Yes
```

**Where the right articles were lost:** `trace 236` follows one question. Without a number, `trace` counts
over all of them.

```bash
python -m rag.code.inspect_run trace
```

The output for two pipelines, with the lists of question IDs shortened:

```text
config 0: every reference document reached the generator in 17 of 42 questions; 0 failed
    75 documents kept
    18 documents never found: queries 777, 1672, ...
    14 documents cut by subquery fusion: queries 768, 1036, ...
     8 documents cut by hybrid fusion: queries 2452, 1453, ...
config 1: every reference document reached the generator in 17 of 42 questions; 0 failed
    67 documents kept
    39 documents cut by subquery fusion: queries 768, 1036, ...
     5 documents never found: queries 777, 1672, ...
     4 documents cut by hybrid fusion: queries 1672, 672, ...
```

Decomposition misses fewer articles (5 against 18), but loses more when the results of its subqueries are
combined (39 against 14). The other 8 of the 50 questions have no reference articles.

## 10. Save the trial, and load it again

```bash
python -m rag.code.workbench save workspace/walkthrough/saved_trial --overwrite
```

This copies the results and the cache. `--overwrite` replaces an earlier copy, such as the notebook's;
without it, `save` stops if the folder exists. To go back to the saved trial at any time:

```bash
python -m rag.code.workbench load workspace/walkthrough/saved_trial
```

## 11. Change something and reuse the cache

`create` would start with an empty cache. To try a change and pay only for what it affects, run a changed copy
of the pipelines on the same workbench. This one gives the LLM 5 chunks instead of 10:

```bash
sed 's/top_k: 10$/top_k: 5/' workspace/walkthrough/workbench/_yaml_configs/pipeline.yaml \
  > workspace/walkthrough/five_chunks.yaml

python -m rag.code.pipeline --pipeline-config workspace/walkthrough/five_chunks.yaml --query-ids 236
```

It makes 3 LLM calls, one answer per pipeline. The rewriting and the searches come from the cache. The log
shows every call that was really made:

```bash
grep -c "llm ok" workspace/walkthrough/cache/pipeline.log
```

This run replaces the pipelines and results in the workbench. `load` the saved trial to get the earlier ones
back.

## The commands at a glance

| Command | What it does | Cache |
|---|---|---|
| `python -m rag.code.workbench create --trial-config FILE` | Starts a new trial | **Emptied** |
| `python -m rag.code.pipeline --samples N` | Runs N random questions | Used and added to |
| `python -m rag.code.pipeline --query-ids 5,10:20` | Runs chosen questions (10:20 is 10 to 19) | Used and added to |
| `python -m rag.code.pipeline --pipeline-config FILE ...` | Runs other pipelines on this trial's data | Used and added to |
| `python -m rag.code.inspect_run failed` | Lists the failed questions | Not used |
| `python -m rag.code.inspect_run compare ID` | Shows one question in every pipeline | Not used |
| `python -m rag.code.inspect_run trace [ID]` | Shows where the right articles were lost | Not used |
| `python -m rag.code.workbench save FOLDER` | Copies the trial | Copied too |
| `python -m rag.code.workbench load FOLDER` | Brings a saved trial back | **Replaced** by the saved one |
| `python -m rag.code.workbench status` | Shows what the current trial is | Not used |

Every setting is explained in [user-guide.html](user-guide.html). For your own data, start with its quick start.
