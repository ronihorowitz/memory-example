# Course guidelines

This repository contains a long-term memory example for an agents course: the Brightloop Electronics support chatbot from `ronihorowitz/rag-example`, extended with memory that belongs to a customer and survives across conversations. The goal is to show students the difference between short-term memory (the checkpointer, one conversation) and long-term memory (LangGraph's Store, one user, across conversations), and two ways of writing long-term memory: in the hot path (a tool the model calls) and in the background (a reflection step after the conversation). Students open the notebook in Google Colab straight from this GitHub repository.

- Keep the example simple, clear, and focused on the mechanism being taught: namespace, put, search, delete, recall into the prompt, and reflection.
- There is one notebook, `memory-chatbot.ipynb`. Always generate code as a Google Colab-compatible Jupyter notebook, with all code inline and outputs cleared. Include any setup and dependency installation needed to run it in Colab. Do not add Python helper files or scripts.
- Two kinds of memory, and keep them distinct:
  - **Facts** (semantic): namespace `(user_id, "facts")`, value `{"text": ...}`, written by the `save_memory` and `forget_memory` tools, all read by `recall` every turn with `store.search(..., limit=100)` and no `query`, sorted by `created_at` in code. The chatbot doesn't search facts by meaning; the Store demo cell does.
  - **Episodes** (episodic): namespace `(user_id, "episodes")`, key = the conversation's `thread_id`, value `{summary, sentiment, open_issue, date}` from the structured `Episode` model, written by `reflect()` outside the graph with `index=False`, read as the newest by `created_at` (sorted in code, because stores order results differently).
- The `user_id` always comes from `Context`, passed with `context=Context(user_id=...)` and read through `runtime.context` (`Runtime` in nodes, `ToolRuntime` in tools). Never let the model pass a user id as a tool argument.
- The policy search is reused unchanged from rag-example: the `rag_example` schema, `policy_chunks`, `match_policy_chunks`, the definitions row of `policy_sections`, and `search_store_policy`. This notebook never writes to `rag_example`. rag-example's notebook 1 must have been run first.
- The Supabase project is shared by all course examples. Everything this example creates lives in its own schema, `memory_example`, never in `public`.
  - `PostgresSaver` and `PostgresStore` create their tables without a schema name, so they share a `psycopg_pool.ConnectionPool` whose connections set `search_path=memory_example,extensions` (`extensions` holds pgvector's type and operators on Supabase).
  - Use the session pooler string (`SUPABASE_DB_URI`), because Colab has no IPv6. The pool uses `autocommit=True`, `prepare_threshold=0`, `row_factory=dict_row` and `check=ConnectionPool.check_connection`.
  - Row level security is enabled on every table in `memory_example`, with no policies.
- The Store's semantic index must use the same embedding model as rag-example: `openai:text-embedding-3-small`, 1536 dimensions, embedding only the `text` field.
- Read secrets from Colab secrets: `OPENAI_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY`, `SUPABASE_DB_URI` and `LANGSMITH_API_KEY`. Never print or commit keys or the DB URI. The repository is public.
- The store, its domain (`brightloop.example`) and its customers (Susan, Dan) are invented. Keep them that way: never use a real company's or person's details.
- Trace with LangSmith through environment variables only (`LANGSMITH_TRACING=true`, `LANGSMITH_PROJECT=memory-example`). Tracing basics only: no `@traceable`, feedback, datasets or evaluation unless asked.
- Draw the graph right after building it: `display(Image(graph.get_graph().draw_mermaid_png()))`.
- The web chat is `gr.Blocks` with a customer dropdown, a "New conversation" button (reflect, then a new `thread_id`) and a panel listing the customer's stored memories. Launch with `demo.launch(share=False)`.
- Keep `prompts/memory-chatbot.txt` in step with the notebook: when the notebook changes, update the prompt.
- Always commit completed code changes and push them to the remote GitHub repository.
