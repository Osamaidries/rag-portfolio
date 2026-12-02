# McDonald’s Annual Report RAG Prototype

A beginner portfolio project that explores Retrieval-Augmented Generation (RAG) using McDonald’s 2025 Annual Report.

## What it does

The notebook extracts text from a PDF, divides it into overlapping chunks, finds chunks relevant to a question, and asks a language model to answer using that context.

## How it works

1. Extract PDF text with PyPDF2.
2. Split the text into overlapping chunks.
3. Create text embeddings with Sentence Transformers.
4. Search for relevant chunks using FAISS.
5. Generate an answer with FLAN-T5.

## Tools

- Python in Kaggle Notebooks
- PyPDF2
- Sentence Transformers: `all-MiniLM-L6-v2`
- FAISS
- FLAN-T5: `google/flan-t5-base`

## Data source

[McDonald’s 2025 Annual Report](https://corporate.mcdonalds.com/content/dam/sites/corp/nfl/pdf/MCD%202025%20Annual%20Report.pdf)

The PDF is attached as a Kaggle input; it is not stored in this repository.

## Current status and limitations

This is an educational prototype, not a verified company information system. The current retrieval setup can miss facts in financial tables, and generated answers may be incomplete or incorrect. Check answers against the annual report.

## Run the notebook

Open the notebook in Kaggle, attach the McDonald’s Annual Report PDF as an input dataset, and run the cells in order.
