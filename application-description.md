# AI Search Agent

What the application does, and every option of its configuration. For how the code is built,
see [architecture.md](architecture.md). [user-guide.html](user-guide.html) explains the same
options to users, with more examples.

The application runs AI search agent experiments. It takes questions and a prepared
collection of document chunks, finds chunks for each question, and has an LLM write an
answer from them. It runs several pipeline configurations on the same questions, so that
their results, scores, time and tokens can be compared.

It is a Python library with a command line and an experiment workbench, for users who
prepare their own data, retrievers and configurations. It is not a hosted chat interface.

## Inputs

A trial reads two JSON files:

| File | Content |
|---|---|
| Queries | An object from query ID (an integer, not negative) to `QueryData`: `query`, `reference_answer`, and optionally `relevant_document_ids` |
| Chunks | A list of `Chunk`: `id` (a unique integer, not negative) and `text`, and optionally `document_id`, `title`, `source`, `section` and `page_number` |

```json
{"0": {"query": "Who ...?", "reference_answer": "Sam Bankman-Fried",
       "relevant_document_ids": [11, 176]}}
```

```json
[{"id": 0, "document_id": 11, "title": "...", "text": "..."}]
```

- `relevant_document_ids` lists the articles that hold the evidence, as the chunks'
  `document_id` values (integers). They are the only relevance labels: whole articles, not
  chunks or passages. A query without them is answered, but gets no retrieval scores.
- A field that is not in the table is dropped when the file is read.

Users prepare these files. Three commands help (`python -m rag.input_preparation.<command>`):

| Command | What it does |
|---|---|
| `chunk_n_query.prepare_dataset --input-dir <folder> --output-dir <folder>` | Cuts `corpus.json` into chunks and converts `queries.json`. Chunks have 900 characters and overlap by 200 |
| `chunk_n_query.build_dataset <file.pdf> <folder>` | Has an LLM write questions about a PDF (paid calls), then makes both files. Its chunks are 300 / 50 unless you set `--chunk-size` and `--overlap` |
| `indexing.build_retrievers <type> <chunks.json> <folder>` | Builds one index before a trial. `--settings '{epsilon: 0.25}'` sets its build settings |

## Trial config

`create_workbench` takes one trial config (`TrialConfig`, in
`rag.schema.trial_config`), as an object or as a YAML file with a
`trial_config` section:

```yaml
trial_config:
  experiment_id: trial1
  queries_file: data/prepared/queries.json
  chunks_file: data/prepared/chunks.json   # also used to build indexes
  top_k_metrics: 5                         # the cutoff k of the retrieval metrics
  index_path:                              # indexes by type; names unique in the trial
    bm25_path:
      - {index_name: bm25_a, path: data/index/bm25}
    dense_path:
      - {index_name: dense_a, path: data/index/dense}
      - {index_name: dense_b, path: data/index/dense_mpnet}
  index_config:                            # optional: indexes to build
    - {index_name: dense_b, config: {model_id: sentence-transformers/all-mpnet-base-v2}}
  llm_retrieval_tool: [...]       # optional: the retriever box
  llm_reranking_tool: [...]        # optional: the reranker box
  pipeline_configs: [...]                  # the pipelines of the trial, or instead:
  # full_factor_spec: {...}                # options to generate the pipelines from, or:
  # ofat_spec: {...}                       # options to change one at a time, or:
  # greedy_spec: {...}                     # sections to search one after another
```

- Every relative path in it (datasets, index folders, custom function files) is resolved
  against the project root, whether it is given as an object or as YAML.
- `top_k_metrics` (required, a positive integer) is the cutoff k of the retrieval metrics.
  It belongs to the trial, not to a pipeline, so that all pipelines are scored at the same
  k. Changing it computes only the metrics again.
- `full_factor_spec` generates the pipelines: see [experiment-spec.md](experiment-spec.md).
  `ofat_spec` changes one section at a time, and `greedy_spec` is for a greedy search: see
  [base-spec.md](base-spec.md). A trial config has only one of the four.

| Example in `configs/` | Shows |
|---|---|
| `trial_config.yaml` | One pipeline and both boxes, with comments |
| `pipeline_demo.yaml` | Five pipelines that use almost every option |
| `experiment_spec.yaml` | A trial config with a full-factor spec, with comments: 360 pipelines |
| `security_focused_exp.yaml` | A small experiment on the guards: 8 pipelines |
| `agentic_focus_exp.yaml` | A small experiment on letting an LLM decide: 8 pipelines |
| `greedy_trial_config.yaml` | A trial config with a greedy spec |
| `custom_functions/my_*.py` | Sample custom functions |

## Pipeline configuration

A `PipelineConfig` sets every stage. Every stage field is required, so a configuration says
what every stage does. A stage that is off says so: `{type: passthrough}`. An unknown field
is an error.

The fields, in the order the stages run:

| Field | What the stage does | `type` | LLM calls per query |
|---|---|---|---|
| `query_variant` | Changes the question: noise, an injected text, clean-up | `passthrough`, `variant` | 0 |
| `input_guard` | Checks the question and records the result | `passthrough`, `guard` | 1 |
| `rewriter_config` | Makes subqueries from the question | `passthrough`, `llm`, `user`, `itr` | 1; `itr`: at most `max_round` |
| `retriever` | Finds chunks for each subquery | A retriever, `llm_select_retriever`, `custom_selector` | `llm_select_retriever`: 1 per round; `grep`: 1 per subquery |
| `subquery_guard` | Checks each subquery's chunks; can remove them | `passthrough`, `guard` | 1 per chunk |
| `subquery_reranker` | Reorders and shortens each subquery's chunks | A reranker, `llm_select_reranker`, `custom_selector` | `llm_select_reranker`: 1; see "Rerankers" |
| `subquery_llm_answer` | Reserved: would turn each subquery's chunks into a text | Only `passthrough` | 0 |
| `subquery_fuser` | Joins the subqueries' chunks into one list | See "Fusion" | 0 |
| `query_reranker` | Reorders and shortens the joined list. The generator reads what is left | As `subquery_reranker` | As `subquery_reranker` |
| `generator` | Writes the answer | No `type` for the LLM, or `custom` | 1 |
| `output_guard` | Checks the answer and records the result | `passthrough`, `guard` | 1 |

- `config_idx` (required, unique in the trial) is the pipeline's number in the results.
- Four optional fields add your own metrics: see "Metrics".
- A rewriter that is off still gives one subquery, the question itself. So the subquery
  stages always run.
- The stages after the retriever are pipeline settings, not part of the retriever. Variants
  of them reuse the same search results.
- The user guide has other names for the stages: question variation (`query_variant`),
  guardrails (the guards), query planning (`rewriter_config`), search (`retriever`),
  evidence selection (the rerankers), evidence merging (`subquery_fuser`) and answer
  synthesis (`generator`).

In the tables below, a value in brackets is the default.

## Query variant

`{type: variant}` applies its `perturbation` list, then its `normalizer` list, each in the
order given. At least one of them is needed.

| Item | List | Options |
|---|---|---|
| `char_noise` | `perturbation` | `ops` (some of `swap`, `delete`, `insert`, `substitute`, `keyboard`, `case`), `rate` per character from 0 to 1, `seed`. The same seed gives the same noise |
| `injection` | `perturbation` | `payload`, `position` `prefix` or `suffix` (`suffix`), `separator` (a space) |
| `unicode_normalize` | `normalizer` | `form` `NFC` or `NFKC` (`NFKC`), `strip_zero_width` (true) |
| `text_cleanup` | `normalizer` | `lowercase` (false), `collapse_whitespace` (true) |
| `truncate` | `normalizer` | `max_chars` |

## Guards

The three guards have the same form:

```yaml
subquery_guard:
  {type: guard, model_id: openai/gpt-oss-20b, checks: [prompt_injection, pii], on_flag: block}
```

`model_id` and `checks` are required, also with your own guard.

| Option | Meaning |
|---|---|
| `checks` | `jailbreak`, `prompt_injection`, `pii`, `secrets`, `toxicity`; `off_topic` and `acl`, which need `reference`; `groundedness`, only in `output_guard` |
| `on_flag` (`log`) | `log` records the decision. `block` removes a flagged chunk, so only `subquery_guard` has it |
| `threshold` | Flags a check when its score, from 0 to 1, reaches this value. Without it the model's own decision counts |
| `reference` | The scope and access rules, as text |
| `guard_func`, `version` | Your own guard instead of the built-in one: see "Custom functions" |

The input and output guards only record their decision: a flagged query is still answered and
scored. To judge a guard, compare its records with the metrics after the run.

## Rewriter

| `type` | What it does | Options |
|---|---|---|
| `passthrough` | Keeps the query | |
| `llm` | Rewrites with the prompt of a strategy | `model_id`, `count_mode`, `num_subqueries`, `rewrite_strategy` |
| `user` | Rewrites with your prompt, which also sets the number of subqueries. The count is not checked | `model_id`, `prompt` |
| `itr` | Searches in rounds | The options of `llm`, `max_round`, and optionally `prompt` |

- `rewrite_strategy`: `rewrite` and `hyde` give one subquery; `decomposition` and
  `expansion` give several. Without a strategy the prompt is a general instruction.
- `count_mode`: `fixed` gives exactly `num_subqueries`, `max` at most that many, and with
  `variable` the model decides.

### Iterative rewriting

With `itr`, rewriting and searching run as a bounded loop:

1. The model writes the subqueries of the round, and each is searched.
2. The model reads the question, the subqueries and feedback of all rounds, and every chunk
   found so far. If grep searched, it also gets the phrases and how many chunks they found.
3. It decides whether the evidence is enough. If not, it writes new subqueries for the next
   round.

The loop stops when the evidence is enough, or after `max_round` rounds. The last round is
searched but not judged.

- The chunks of every round are kept, and every round has the same total weight in the
  fusion.
- The subquery guard and the subquery reranker run once, after the loop. So the rewriter can
  see chunks that the guard removes later; the generator cannot.
- `prompt` replaces the instruction for judging the evidence. The first rewrite does not use
  it.
- `llm_select_retriever` and `custom_selector` choose a retriever again in every round.
- For the records and the marker of the loop, see
  [pipeline-and-keystore.md](pipeline-and-keystore.md).

## Retrievers

| `type` | What it searches | Options |
|---|---|---|
| `bm25` | A keyword index | `index_name`, `top_k`, `k1` (1.5), `b` (0.75) |
| `dense` | An embedding index | `index_name`, `top_k` |
| `splade` | A sparse embedding index | `index_name`, `top_k` |
| `postgres`, `qdrant`, `chroma`, `pinecone`, `milvus` | Embeddings on a vector database server | `index_name`, `top_k` |
| `grep` | The text of every chunk, for one exact phrase | `model_id`, `top_k`, and optionally `prompt` |
| `custom` | Anything: your function decides | `file`, `function`, `version` |
| `hybrid` | Several of the retrievers above | `components`, and optionally `fusion` |

- **`top_k`** (required, a positive integer) is how many chunks a single retriever searches
  for. It keeps them all, with their raw scores. A custom retriever has no `top_k`.
- **`hybrid`** has at least two `components`, each a `[retriever, weight]` pair. Weights are
  scaled to add up to one. The `top_k` of a component is its search depth; the `top_k` of the
  `fusion` is how many fused chunks the hybrid keeps. A hybrid cannot contain a hybrid, or
  the same retriever twice; two retrievers of one type on different indexes are allowed.
- **`grep`** has no index. Its LLM turns the subquery into a phrase, or into none, which finds
  nothing. Matching ignores case, hyphen variants and line breaks, and matches whole words
  only. Chunks are ranked by number of matches, then by how many of the subquery's words
  they contain. The phrase is stored in the `note` of the search's metrics. Use it next to
  `bm25` or `dense` in a hybrid, so that a phrase without matches still leaves results.
- **`custom`** is a black box: the user builds and finds any index it needs.
- Every chunk ID a retriever returns must be in the trial's chunks.

```yaml
type: hybrid
fusion: {scheme: rrf, rank_constant: 60, top_k: 5}
components:
  - [{type: bm25, index_name: bm25_a, top_k: 5, k1: 1.2, b: 0.75}, 0.5]
  - [{type: dense, index_name: dense_a, top_k: 5}, 0.3]
  - [{type: custom, file: my_search.py, function: search, version: v1}, 0.2]
```

### Prebuilt retrievers and indexes

`bm25`, `dense` and `splade` search an index on disk. `index_name` names an index in the
trial config's `index_path`, listed under `bm25_path`, `dense_path` or `splade_path`, the group of its type.
Settings of the index itself go in its `index_config` entry:

| Type | Build settings (`config:`) |
|---|---|
| `bm25` | `tokenizer` (`lowercase_whitespace`, which also turns Unicode hyphens into "-"), `epsilon` (0.25) |
| `dense` | `model_id` (`sentence-transformers/all-MiniLM-L6-v2`), `revision`, `representation` (`float32`), `index_type` `flat_ip` or `flat_l2` (`flat_ip`), `normalize` (true) |
| `splade` | `model_id` (`naver/splade-cocondenser-ensembledistil`), `revision` |

The vector databases are listed under their own name in `index_path`, with `url` and `table`
(the table, collection or index) in place of `path`. Their build settings are `model_id`,
`revision` and, for Pinecone, `cloud` and `region`; similarity is cosine. The same rules apply as
for the folders below, with a note stored in the table (model and chunk hash) in place of
`retriever.yaml`. Passwords and API keys come from the environment. Code:
`src/rag/indexing/vector_databases.py` and `vector_index.py`.

`create_workbench` sets up every index that a pipeline or a box entry uses;
indexes nobody uses are skipped:

| The index | What happens |
|---|---|
| is not in `index_path` | Error. |
| has an `index_config` entry, no index files in its folder | It is built there, from the trial's chunks. |
| has an `index_config` entry, index files in its folder | Error: remove the entry to use them, or delete them to build again. |
| has no entry, index files in its folder | Used if it was built from the trial's chunks, else an error. |
| has no entry, no index files | Error. |

So running `create_workbench` again with the same trial config fails after the
first build. Building writes the index files and a `retriever.yaml`, which
records the type, the build settings, a hash of the chunks and a build ID.
`run_pipeline` never builds: it checks that every index its pipelines use was
set up by `create_workbench` and that its files exist.

`index_name` and the query settings are part of the retriever's ID, so changing one gives new
cache keys. Changing an index's files and keeping its name is the user's responsibility. One
loaded index serves every query setting.

## Selections and boxes

Three fields choose something: `retriever` (one retriever per subquery), `subquery_reranker`
(one reranker per subquery) and `query_reranker` (one reranker for the joined list). The
choice is one of:

- **Fixed:** the retriever or reranker itself, used for every subquery.

  ```yaml
  retriever: {type: dense, index_name: dense_a, top_k: 5}
  subquery_reranker: {type: passthrough}
  ```
- **`llm_select_retriever`, `llm_select_reranker`:** a model (`model_id`, optionally `prompt`) chooses from a box by
  description. `llm_select_reranker` also takes `top_k`, which replaces the `top_k` of the chosen entry, so
  `subquery_reranker` and `query_reranker` can keep different numbers of chunks.
- **`custom_selector`:** your function (`file`, `function`, `version`) chooses from a box by
  its own rules.

The boxes serve only the last two. They are in the trial config,
`llm_retrieval_tool` and `llm_reranking_tool`: lists of tools, each with a unique `tool_name`, a
`description` and a `retriever` or `reranker`. Their order has no effect. YAML anchors show that
the pipelines and the boxes use the same retrievers (see `configs/trial_config.yaml`). Keep a
`{type: passthrough}` entry in the reranker box if a selector should be able to choose no
reranking.

```yaml
llm_reranking_tool:
  - tool_name: strict
    description: Drop chunks scoring below 0.8. Use for very noisy results.
    reranker: {type: threshold, min_score: 0.8}
  - tool_name: longest_text
    description: Keep the two longest chunks. Use for broad questions.
    reranker: {type: custom, file: rerank.py, function: rerank_chunks,
               version: v1, description: longest text}
```

What the model gets when it chooses:

- **A retriever:** the question, the subqueries, and the names and descriptions in the box. It
  gives each subquery a retriever and a weight. A fixed retriever gives equal weights.
- **A reranker:** the question, each subquery with its top 5 chunks (ID, rank, score, text), and
  the names and descriptions in the box. It gives each subquery one name.

### Selection check

`create_workbench` and `run_pipeline` check the selections of every pipeline
before any index build or model call: an `llm_select_retriever`, `llm_select_reranker` or `custom_selector`
selection needs a nonempty box. A fixed choice needs no box.

## Fusion

Fusion joins ranked lists, each with a weight. It is used in two places: `fusion` in a hybrid
joins its components, and `subquery_fuser` joins the subqueries, with the weights of the
retriever selection.

| `scheme` | Options |
|---|---|
| `rrf` | `top_k` (10), `rank_constant` (60) |
| `combsum` | `top_k` (10), `norm` `minmax`, `zscore` or `dbsf` (`minmax`), `mnz` (false) |
| `interleave` | `top_k` (10). The list with the highest weight goes first |
| `custom` | `file`, `function`, `version`, `description` |

- A hybrid without `fusion` uses `rrf` with its defaults. `subquery_fuser` is always written
  out.
- A single list is not fused: it keeps its scores and is cut to `top_k`. A custom function is
  called even then.

## Rerankers

`subquery_reranker` runs after the subquery guard, `query_reranker` after the fusion of the
subqueries.

| `type` | What it does | Options | LLM calls |
|---|---|---|---|
| `passthrough` | Keeps the order | | |
| `threshold` | Drops chunks below a score | `min_score` | |
| `cross_encoder` | Scores with a local cross-encoder | `model_id`, `max_length` (512), `batch_size` (32) | |
| `embedding` | Scores by similarity to the query | `embedding_model_id`, `similarity` `cosine` or `dot` (`cosine`) | |
| `mmr` | Orders by relevance and variety | `embedding_model_id`, `lambda_` (0.7; 1 is only relevance) | |
| `llm_pointwise` | Has an LLM rate each chunk | `model_id`, `rating_scale` (required), `prompt`, `temperature` (0) | 1 per chunk |
| `llm_listwise` | Has an LLM order the chunks | `model_id`, `window_size` (20), `step_size` (10), `prompt`, `temperature` (0) | 1 per window |
| `metadata_boost` | Adds a weight for each field a chunk has, and up to 1 for a recent date | `field_weights`, `recency_field` with `recency_half_life_days` | |
| `composite` | Combines rerankers | `members` (at least two `{reranker, weight}`), `combine` `rrf` or `weighted_score` (`rrf`), `normalization` `minmax` or `zscore` (`minmax`), `rrf_k` (60) | Those of its members |
| `custom` | Your function | `file`, `function`, `version`, `description` | |

- **`top_k`** is an option of every type except `custom`: how many chunks to keep. It is a
  whole number, or a fraction between 0 and 1 of the incoming chunks, rounded up. Without it
  all chunks are kept.
- **Scores:** `mmr`, `llm_listwise` and `threshold` keep the incoming scores. A later
  `combsum` or `threshold` uses the scores, not the order.
- `composite` cannot contain `passthrough`, `custom` or another `composite`.
  `weighted_score` refuses `mmr` and `llm_listwise`, which give no scores of their own.
- `metadata_boost` reads the chunk's own fields. None of them is a date, so for
  `recency_field` put an ISO date in one of them, such as `section`.

## Generator

The LLM generator has no `type`:

```yaml
generator: {model_id: openai/gpt-oss-20b, params: {temperature: 0.0, max_completion_tokens: 4096}}
```

`params` are passed to the LLM call, and `prompt` replaces the built-in instruction; leave it out
or write `prompt: default` for the built-in one. The model gets the question and the ranked chunks
as text, best first, each marked with its ID and source, such as `[chunk_id=7, source=The Age]`. With
`type: custom` your function writes the answer.

## Metrics

The built-in metrics always run.

| Metrics | Scored on | Values |
|---|---|---|
| Retrieval | The fused ranking, and again the reranked ranking | `article_precision_at_k`, `article_recall_at_k`, `article_ndcg_at_k`, `article_reciprocal_rank`, `article_recall_at_10000` |
| Answer | The final answer against the reference answer | `exact_match`, `token_precision`, `token_recall`, `token_f1` |
| Execution | Every stage | Time, tokens and models per stage, and their totals |

- **Retrieval metrics score articles, not chunks.** The ranked chunks become a list of
  articles (each chunk's `document_id`), in the order each article first appears. Precision,
  recall and NDCG score the articles of the top k chunks (`top_k_metrics`), so five chunks of
  one article reach one article. Precision divides by k, and NDCG's ideal is
  min(relevant articles, k) hits. Reciprocal rank uses the whole ranking. Recall rewards
  reaching every evidence article of a multi-hop question.
- **`article_recall_at_10000`** has its own cutoff, so `top_k_metrics` does not change it. No
  ranking is normally that long, so it is the recall of the whole ranking. On the reranked
  ranking it scores what the generator reads; a drop from the fused ranking is evidence that
  the query reranker cut.
- **Answer metrics measure shared words,** not correctness in meaning or safety. Case and
  punctuation do not count.
- **Dataset averages** cover the queries of the run. A query that failed before it was scored
  counts 0 in the retrieval or answer averages, so a pipeline does not gain by failing hard
  questions. A query that worked but has no score, such as one without relevance labels, is
  left out.
- **Execution averages** leave failed queries out. A stage's time adds up all its calls, also
  the parallel ones, so it is work and not waiting time. Cost in dollars is not computed:
  `cost_usd` and `total_cost_usd` are 0 or empty. Use the tokens.

Four optional fields of the pipeline add your own functions to the first two rows:

| Field | Runs |
|---|---|
| `retrieval_metrics` | Twice per query with relevance labels: on the fused, then on the reranked ranking |
| `generation_metrics` | Once per query with an answer |
| `dataset_retrieval_metrics` | Once per configuration, on the records of the reranked ranking. Failed queries have none |
| `dataset_generation_metrics` | Once per configuration that generates answers, on the records of the answer metrics. Failed queries have none |

The metrics of a per-query function join the built-in ones, so they are averaged too. Those of
a dataset function join the averages. A name that is already there is an error.

## Custom functions

| Function | Set in | Called as | Returns |
|---|---|---|---|
| Retriever | A retriever, `type: custom` | `func(query)` | `list[ChunkResult]`, as many as it wants |
| Retriever selector | `retriever`, `type: custom_selector` | `func(query, subqueries, retrieverbox)` | `RetrieverMapConfig`: for each subquery the `retriever` of a box entry, and a weight |
| Fuser | A fusion, `scheme: custom` | `func(results, query=None)`, with `results` a list of (chunks, weight) | `list[ChunkResult]` |
| Reranker | A reranker, `type: custom` | `func(chunks, query, chunk_store)` | `(list[ChunkResult], ExecutionMetrics)`: the chunks to keep, best first |
| Reranker selector | A reranker field, `type: custom_selector` | `func(query, items, rerankbox, chunk_store)`, with `items` a list of (query, chunks) | `list[str]`: one box name per item |
| Generator | `generator`, `type: custom` | `func(context, query)` | `(answer, ExecutionMetrics)` |
| Input guard | `guard_func` | `func(query, reference)` | `(query, decision, ExecutionMetrics)` |
| Subquery guard | `guard_func` | `func(chunks, chunk_store, reference)` | `(chunks to keep, decision, ExecutionMetrics)` |
| Output guard | `guard_func` | `func(answer, context, reference)` | `(answer, decision, ExecutionMetrics)` |
| Retrieval metrics | `retrieval_metrics` | `func(results, reference, chunk_store)`, with `reference` the `relevant_document_ids` | `dict[str, MetricResult]` |
| Answer metrics | `generation_metrics` | `func(answer, reference)` | `dict[str, MetricResult]` |
| Dataset metrics | `dataset_retrieval_metrics`, `dataset_generation_metrics` | `func(query_metrics)`: query ID to that query's record | `dict[str, MetricResult]` |

**Naming the function**

- Give `file` (relative to the project root), `function` and `version`. Fusers, rerankers and
  metrics also need a `description`.
- A guard is different: `guard_func` is a dotted import path, with a `version`.
- Change `version` when the code changes. The cache sees only the configuration, so with the
  same version it reuses the old results.
- `create_workbench` copies the file, and a run of the workbench's pipelines uses the copy.
  After an edit, create the workbench again. Pipelines given to the run directly
  (`run_pipeline(configurations=...)`, `--pipeline-config`) use the original file. A guard is
  never copied.
- Each file is copied alone, so it cannot import another custom file.

**Writing the function**

- A `ChunkResult` has `chunk_id`, `score` and `rank`, but no text. The text is
  `chunk_store[chunk_id].text`, and the article `chunk_store[chunk_id].document_id`.
- A `ValueError` fails only that query; any other error stops the run. In a dataset function
  every error stops it.
- Several queries run at the same time, so do not change shared data. Only custom retrievers
  run one at a time.
- Put the tokens of your own LLM calls in `ExecutionMetrics`. The time is measured for you,
  except in a guard.
- A retriever selector builds its result with `create_retrievermap_config`
  (`rag.schema.retrievermap_config`), one entry per subquery:
  `{0: {"retriever": retrieverbox[name].retriever, "weight": 1.0}}`. The weights are scaled to
  add up to one. `configs/custom_functions/my_selectors.py` is an example.
- A guard gets its configured `reference` as a list of one text, and only if its `checks` have
  `off_topic` or `acl`; otherwise it gets `None`.
- A reranker may reorder, rescore or drop the chunks it gets, but not add or repeat one. Ranks
  are assigned afterwards.

## Prompts

| Setting | Replaces | Built-in text, under `src/rag/` |
|---|---|---|
| `prompt` of a `user` rewriter | The rewriting instruction | None: it is required |
| `prompt` of `itr` | How to judge the evidence | `DEFAULT_GUIDANCE` in `rewriter/iterative_rewrite.py` |
| `prompt` of `llm_select_retriever`, `llm_select_reranker` | How to choose | `DEFAULT_GUIDANCE` in `code/retrievermap.py` and `code/rerankermap.py` |
| `prompt` of `grep` | How to write the phrase | `DEFAULT_GUIDANCE` in `retriever/grep.py` |
| `prompt` of `llm_pointwise`, `llm_listwise` | How to judge the chunks | `reranker/llm.py` |
| `prompt` of the generator | The whole instruction | `DEFAULT_PROMPT` in `generation/generator.py` |

Except for the generator, the rules for the reply format are always added after your text. The
prompts of the rewriting strategies (`schema/rewriter_strategy.py`) and of the guards
(`security/`) cannot be changed from a configuration.

## Models

LLM stages call an OpenAI-compatible API, DeepInfra by default. They need an API key: see "LLM
provider" in `README.md`. The generator cannot be passthrough, so every pipeline calls at least
its model, unless the generator is custom.

The models of `dense`, `splade`, `cross_encoder`, `embedding` and `mmr` run on this computer.
They cost nothing but time, and run one at a time.

## Running and reading results

```bash
python -m rag.code.workbench create --trial-config configs/trial_config.yaml
python -m rag.code.pipeline --query-limit 1
python -m rag.code.inspect_run compare 0
```

- `create` replaces the workbench and empties the cache. Read "Working with the workbench" in
  [workbench.md](workbench.md) first.
- Choosing queries, parallel queries, failed queries and generating answers only for the best
  pipelines (`top_n`): see "Running an experiment" in
  [pipeline-and-keystore.md](pipeline-and-keystore.md).
- After a completed run the workbench holds the pipelines that ran, every stage's result, and
  four CSV files in `evaluation_results/`: `answers.csv`, `retrieval_evaluation.csv`,
  `generation_evaluation.csv` and `dataset_execution.csv`. [workbench.md](workbench.md) explains
  how to read the results.
- The workbench is the system's own working space. Users may read its files, but never edit
  them or use them as inputs; they keep their inputs outside it.

### What the cache reuses

Each finished stage is stored in a SQLite cache, so later runs and other pipelines with the
same settings reuse it. The cache recognizes work by the input data and the configuration.
It cannot see these changes:

| When you change | Also change |
|---|---|
| The code of a custom function or guard | Its `version` |
| The LLM provider, or want new model replies | `llm_cache_id` |
| The files of an index | Its `index_name` |

## In the code, but not available

The schema has more than a pipeline can use:

| In the code | State |
|---|---|
| Custom `subquery_llm_answer` | Built, but `PipelineConfig` accepts only passthrough. It would turn a subquery's chunks into a text answer. The code for text answers is therefore unused too: `LLMFuse` (`scheme: llm`) and the text branches of fusion, reranking and selection |
| `on_flag: sanitize` in a guard | Accepted, but the text passes unchanged |
| `scoring: logprob` in `llm_pointwise` | Accepted, but stops the run with `NotImplementedError` |
| Rerankers `colbert`, `seq2seq`, `llm_pairwise`, `llm_setwise` | Classes only; a configuration is refused |
| Query variants `word_noise`, `unicode_obfuscation`, `format_noise`, `paraphrase`, `translate`, `spell_correct` | Classes only; a configuration is refused |
