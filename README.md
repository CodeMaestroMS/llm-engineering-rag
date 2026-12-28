# Simple RAG Chatbot

A chatbot that answers questions about a fictional insurance technology company, Insurellm, using the company's own documents.

This is the first version of a learning project about **Retrieval-Augmented Generation (RAG)**. It finds information with simple keyword matching instead of a vector database, to show the basic idea of RAG and where the simple approach fails.

## How it works

```mermaid
flowchart LR
    A[Markdown files] --> B[Python dictionary]
    Q[User question] --> C[Retrieve: match words to keys]
    B --> C
    C --> D[Augment: add the text to the prompt]
    D --> E[Generate: send to the LLM]
    E --> F[Answer in Gradio chat]
```

1. **Load:** read the employee and product files into a dictionary. The key is the employee's last name or the product name.
2. **Retrieve:** split the question into words and look for matching keys.
3. **Augment:** add the matching text to the system prompt.
4. **Generate:** send the prompt, chat history and question to the model.

Each code block in [`notebooks/simple_rag_chatbot.ipynb`](notebooks/simple_rag_chatbot.ipynb) has a short explanation above it.

## Run it

You need Python 3.13 or newer, [uv](https://docs.astral.sh/uv/) and an OpenAI API key.

```bash
git clone https://github.com/CodeMaestroMS/llm-engineering-rag.git
cd llm-engineering-rag
uv sync
```

Create a file called `.env` in the project folder:

```
OPENAI_API_KEY=your-key-here
```

Then open the notebook and run the cells from top to bottom:

```bash
uv run jupyter lab notebooks/simple_rag_chatbot.ipynb
```

The last code block opens the chat in your browser. The model name is set by `MODEL` near the top of the notebook; change it if your account uses a different model.

## Example questions

| Question | What the search finds |
|---|---|
| Who is Lancaster? | Avery Lancaster's record |
| Who is Lancaster and what is Carllm? | The employee record and the product page |
| Who is Alex Lancaster? | Avery Lancaster's record, which is the wrong person |
| Who is O'Brien? | Nothing |

## Known limits

- **Exact words only:** a spelling mistake, or a question that does not use the name, finds nothing.
- **Last names only:** first names are ignored, so the wrong person can be returned.
- **Shared last names:** employees with the same last name (Chen, Thompson) overwrite each other.
- **Punctuation:** `O'Brien` is stored with an apostrophe, but the search removes it, so there is no match.
- **Follow-up questions:** only the newest message is searched, so "What is her salary?" finds nothing.
- **Partial data:** the contract and company files are not used yet.

## Next steps

- [ ] Split the documents into chunks and create embeddings
- [ ] Store them in a vector database and search by meaning
- [ ] Use the chat history to handle follow-up questions
- [ ] Measure how often the right document is found

## Project structure

```
notebooks/
  simple_rag_chatbot.ipynb   The chatbot, explained step by step
knowledge-base/              Markdown files: company, contracts, employees, products
pyproject.toml, uv.lock      Python dependencies
```

## Credits

Built while following the course *Become an LLM Engineer in 8 weeks: Build and deploy 8 LLM apps, mastering Generative AI, RAG, LoRA and AI Agents*. The Insurellm documents and the basic chatbot design come from the course. All companies and people in the documents are fictional.
