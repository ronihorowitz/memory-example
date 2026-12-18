# A chatbot that remembers you: long-term memory with the LangGraph Store

<a href="https://colab.research.google.com/github/ronihorowitz/memory-example/blob/main/memory-chatbot.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"/></a>

The Brightloop Electronics support chatbot from [rag-example](https://github.com/ronihorowitz/rag-example), now with **long-term memory**: memory that belongs to a customer, not to a conversation, and is kept in Supabase across conversations and Colab restarts.

| | Short-term: the checkpointer | Long-term: the Store |
|---|---|---|
| Belongs to | one conversation (`thread_id`) | one user (`user_id`) |
| Holds | every message | only what we chose to keep |
| Class | `PostgresSaver` | `PostgresStore` |

The bot keeps two kinds of long-term memory:

- **Facts** (semantic memory), such as "Susan is a Brightloop Rewards Plus member". The model saves them during the conversation with the `save_memory` tool, and corrects them with `forget_memory`. All of a customer's facts are loaded into the prompt at the start of every turn.
- **Episodes** (episodic memory): after a conversation ends, `reflect()` asks the model for a structured summary of it: what happened, the customer's **sentiment** and any **open issue**. The newest episode is read back at the start of the next conversation, so the bot can say "last time you were frustrated about the drone; did you decide?".

## The story in the notebook

1. **Conversation 1:** Susan's drone was delivered 20 days ago and its battery disappoints her. Drones have a 15-day return window, but she mentions she's a Plus member (30 days, no restocking fee). The bot saves that fact. When the conversation ends, reflection records that she was frustrated and hasn't decided yet.
2. **Conversation 2, the next day:** a new `thread_id`, so no messages from yesterday. The bot still knows she's a Plus member and picks up the open issue. Dan, another customer, asks the same thing and gets a fresh start.
3. **A fact changes:** Susan cancels Plus, and the bot replaces the old fact.
4. **Web chat:** a Gradio app with a customer selector, a "New conversation" button and a live view of what the bot remembers.

Every run is traced with **LangSmith** (project `memory-example`): you can see the model's `save_memory` call, the `recall` step's output and the reflection.

## Running it

1. Run [rag-example](https://github.com/ronihorowitz/rag-example)'s first notebook, `1-index-store-policy.ipynb`, on your Supabase project. This notebook searches the policy index it creates.
2. Add these Colab secrets (key icon in the left sidebar) and enable notebook access for each:

   | Secret | Where to find it |
   |---|---|
   | `OPENAI_API_KEY` | Your OpenAI account |
   | `SUPABASE_URL` | Dashboard → **Connect**, `https://<project-ref>.supabase.co` |
   | `SUPABASE_KEY` | **Project Settings → API Keys**, the secret key |
   | `SUPABASE_DB_URI` | Dashboard → **Connect** → **Session pooler** string, with your password filled in |
   | `LANGSMITH_API_KEY` | [smith.langchain.com](https://smith.langchain.com) → **Settings → API Keys** (free) |

   The secret key and the DB URI give full access to your database. Never print or share them.
3. Run the notebook from the top.

Everything this example creates lives in the `memory_example` schema: the checkpointer's tables and the Store's `store` and `store_vectors`. To remove it, run `drop schema memory_example cascade`.

## Files

- `memory-chatbot.ipynb`: the Colab notebook (outputs cleared).
- `prompts/memory-chatbot.txt`: the prompt that builds the notebook.
- `AGENTS.md`: guidelines for coding agents working on this repository (`CLAUDE.md` points to it).

Brightloop Electronics, its customers and the `brightloop.example` domain are invented for teaching.
