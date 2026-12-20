# OCP Document Chatbot

A Python prototype for answering questions about OCP Group documents. It combines Darija translation, PDF text extraction, spaCy vectors, and experiments with Pinecone retrieval.

## What works in the current code

[main.py](main.py) passes a question to `translat_from_darija` and returns the translated text. The lines that retrieve matching passages and generate an answer are commented out. A translation therefore does not demonstrate that the system has consulted the PDFs.

## Document pipeline

1. [extractTextFromPdf.py](extractTextFromPdf.py) reads PDF pages with PyPDF2. The [docs](docs/) folder contains source documents and extracted text.
2. `start1` and `start2` in `main.py` prepare text for indexing. The vector code loads spaCy's `en_core_web_lg` model.
3. [PineCone.py](PineCone.py) handles vector writes and queries. [chatgpt.py](chatgpt.py) contains the translation and response functions.

## Running and testing

Review [requirments.txt](requirments.txt) and the local `config.yaml` lookups before setting up an isolated environment. Supply your own service credentials outside version control.

[app.py](app.py) defines `POST /chatbot` with a query parameter `q` and a JSON object body. The intended response has a `response` field. The imported `main.py` starts an interactive input loop at module level, which can block API startup. Move that loop behind a Python main guard before serving the API.

To test retrieval separately, choose a sentence from an extracted document and check the returned passage IDs against the original text.

## Evaluate the retrieval path

Use one short passage and ask the same question in two languages. Save the translated question, the retrieved passage ID and the proposed reply separately. This makes a translation mistake distinguishable from a retrieval error when the full pipeline is enabled.

---

**Topics** · [python](https://github.com/topics/python) · [fastapi](https://github.com/topics/fastapi) · [nlp](https://github.com/topics/nlp) · [darija](https://github.com/topics/darija) · [pinecone](https://github.com/topics/pinecone) · [pdf](https://github.com/topics/pdf)
