🚀 Jupiter Credit Card Funnel Bot 
This guide explains how to run the Jupiter Credit Card Funnel Bot inside Google Colab, including installation, model configuration, document upload, and launching the Gradio UI.

📌 Project Overview

This project demonstrates a Retrieval-Augmented Generation (RAG) chatbot with:

A local HuggingFace LLM (Flan-T5 family by default)

A FAISS vector store created from your funnel document

Two key features:

RAG Chat Assistant

Drop-Off Analysis Engine (reasons, explanation, recommended nudges)

A clean Gradio UI for interaction

This version of the README is designed specifically for Google Colab execution, not local machines.

📁 Required Files

Inside your Colab working directory:

/content/
    app.py                      # Your script (or paste entire code in a cell)
    /data
        funnel_document.md      # REQUIRED document for RAG


If the folder doesn’t exist:

import os
os.makedirs("data", exist_ok=True)

🔧 Step 1 — Install Dependencies (Colab)

Run this cell first:

!pip install -q transformers accelerate sentence-transformers \
langchain langchain-community langchain-core langchain-huggingface \
langchain-text-splitters faiss-cpu gradio


Enable GPU optionally:

Runtime → Change runtime type → GPU

📤 Step 2 — Upload Your Funnel Document

Upload your funnel_document.md:

from google.colab import files
uploaded = files.upload()

for name, data in uploaded.items():
    with open("data/" + name, "wb") as f:
        f.write(data)


Verify upload:

!ls data


Expected:

funnel_document.md

🤖 Step 3 — Model Configuration (Colab-Safe)

Modify your script so that you choose a model Colab can handle:

Recommended Model for Google Colab
Model	Colab Free Compatibility	Notes
google/flan-t5-base	✅ Works	Best balance
google/flan-t5-large	⚠️ Maybe	Might cause OOM
google/flan-t5-xl	❌ No	Too heavy

Set:

MODEL_ID = "google/flan-t5-base"


Use Colab-safe device settings:

import torch

device_map = "auto" if torch.cuda.is_available() else None
dtype = torch.float16 if torch.cuda.is_available() else torch.float32

▶️ Step 4 — Running the App

If your code ends with:

demo.launch(share=True)


You can simply run the entire cell and Colab will generate a public Gradio link, such as:

https://xxxx.gradio.live


This opens your complete chatbot UI in a browser tab.

🧪 Step 5 — Test the Functions Without UI (Optional)
from app import get_rag_response
print(get_rag_response("What are the VKYC requirements?"))


Or test the drop-off pipeline:

from app import full_analysis_pipeline
import json

example = {
    "user_id": "123",
    "stage_dropped": "VKYC",
    "error_code_history": ["VKYC_TIMEOUT"]
}

print(full_analysis_pipeline(json.dumps(example)))

📌 Example User State JSON

Use this in the “Drop-Off Analysis” tab:

{
  "user_id": "Alice_123",
  "stage_dropped": "VKYC",
  "timestamp": "2025-12-12T20:00:00Z",
  "error_code_history": ["VKYC_TIMEOUT"],
  "device": "Android"
}

🐞 Troubleshooting (Colab-Specific)
❌ FAISS not found

Install manually:

!pip install faiss-cpu

❌ Runtime crashes (OOM)

Use a smaller model:

MODEL_ID = "google/flan-t5-base"

❌ Gradio UI not loading

Restart runtime → reinstall dependencies → rerun script.

❌ Document not found

Verify:

!ls data