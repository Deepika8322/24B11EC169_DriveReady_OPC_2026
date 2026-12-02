# 📄 Bonus A — PDF RAG with FAISS & OCR

**Files:** [`RAG-2.ipynb`](RAG-2.ipynb) · [`RAG_Working.html`](RAG_Working.html) (six-step visual walkthrough)

## Pipeline
1. **Load:** upload a PDF; extract text with **PyMuPDF**. Pages with no text layer are rendered to an image and read with **Tesseract OCR**.
2. **Chunk:** `split_text(text, chunk_size=500, overlap=100)`, so ideas cut at a boundary still appear whole in a neighbouring chunk.
3. **Embed:** `all-MiniLM-L6-v2` (normalised vectors).
4. **Index and search:** store vectors in a **FAISS** index and fetch the `top_k=3` closest chunks for a question.
5. **Generate:** send the chunks plus the question to Groq (`openai/gpt-oss-20b`, `temperature=0`) with the rule *answer only from the PDF context, otherwise say the answer is not available*.
6. **Deliver:** an interactive loop asks for questions until you type `exit`.

## Extras
- Compared `all-MiniLM-L6-v2` and `all-mpnet-base-v2` by printing the shape of the vectors each produces.
- The system prompt tells the model to treat PDF content as data, not instructions, which reduces prompt-injection risk from uploaded files.
