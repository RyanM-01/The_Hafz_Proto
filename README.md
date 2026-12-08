# TheHafz — Multilingual Qur'an RAG QA PROJECT - PROTOTYPE

A Retrieval-Augmented Generation (RAG) prototype for answering questions about the Qur'an in 3 languages : Arabic, Indonesian, and English utilizingn a small model Qwen3-4B.

The system retrieves relevant Qur'anic verses, reranks and consolidates the results, then generates grounded answers using Qwen3-4B. Every answer must include verse citations ([surah:ayah]) and pass citation validation before being returned.

**Pipeline Goes like this:** 
Question
   ↓
BGE-M3 Embedding
   ↓
Qdrant Dense Search
   ↓
Lexical Re-scoring
   ↓
Verse Graph Expansion
   ↓
BGE Cross-Encoder Reranking
   ↓
Verse Consolidation
   ↓
Grounded Context
   ↓
Qwen3-4B Generation
   ↓
Citation Validation
   ↓
Answer

## ENVIRONMENT :
This project utilizes Google Colab Free Tier
GPU: Tesla T4
CUDA: 13.0
PyTorch: 2.14.1+cu130
Python: 3.13.16
GPU VRAM: 14.56 GB


## Instructions

1. Open the notebook in Google Colab and select a GPU runtime.
2. Run Section 1 → Section 2. When *Dependencies ready* appears, restart the runtime and run again from Section 1.
3. Upload `alquran_master.jsonl` (and `eval_questions.csv` for the benchmark) when prompted. **The data is not part of this repository.**
4. The first run downloads the models (about 6–9 GB) and stores them in `MyDrive/thehafz_cache`. Later sessions restore them from Drive in the background, with no re-download.
5. Free the space with the *CLEAN CACHE* cell (dry run by default), then empty Drive's Trash.

## Notebook features
- Persistent Drive cache for models, data files and the Qdrant index (pinned model revisions, integrity markers, safe zip extraction).
- Step-by-step trace of one question (`trace_question`) and an optional no-RAG vs RAG comparison (`compare_rag_vs_no_rag`).
- Benchmark with retrieval metrics (Hit@k, MRR, Recall@k, Precision@k), embedding-based answer metrics, citation metrics and NLI faithfulness.
- Optional Gradio GUI for a quick demo, as a heads up GRADIO_SHARE is set to True.

## Data

`alquran_master.jsonl` combines the Qur'an text, translations and tafsir/asbab sources. 
`Copyright notice`: Individual translations and tafsir materials retain their respective copyrights. The data are used for **research purposes**. Please ensure you have the necessary permissions before redistributing any source material beyond permitted research use.
`results/` and the vector index are generated and git-ignored.

## Limitations

**THIS IS A RESEARCH PROTOTYPE**. 
Generated answers may be incorrect, incomplete, or lack important context. They should not be treated as religious rulings (fatwas).

Always verify answers against the Qur'an, authoritative hadith collections, recognized tafsir works, and qualified Islamic scholars.

## OVERVIEW
<img width="1920" height="933" alt="Gradio" src="https://github.com/user-attachments/assets/22fea391-017e-4b74-9740-ca2b1f0067fa" />


## License
This project is licensed under the Apache License 2.0.

## SOURCES & ACKNOWLEDGEMENTS
Special thanks to the following data providers and resources:
- https://www.kaggle.com/datasets/ronnieaban/alquran
- https://www.kaggle.com/datasets/zusmani/the-holy-quran/data
- https://qul.tarteel.ai/resources/tafsir/tafsir-jalalayn-arabic
- https://qul.tarteel.ai/resources/tafsir/tafsir-ibn-kathir-english
- https://qul.tarteel.ai/resources/tafsir/english-tafsir-al-jalalayn
- https://ia903105.us.archive.org/19/items/asbabunnuzul/Asbabun%20Nuzul.pdf 
