# Smart Document AI

Fine-tuning di DistilBERT per l'analisi del sentiment e una chat RAG per interrogare documenti in locale.

## Contesto

Progetto per il corso di Large Language Models, diviso in due parti.

## Cosa è stato fatto

**Fine-tuning**

- Addestramento di `distilbert-base-uncased` per classificare come positive o negative le recensioni del dataset IMDb.
- Confronto tra due learning rate, 2 epoche ciascuno.
- DistilBERT è stato scelto perché leggero e adatto a un portatile.

**Pipeline RAG**

- Chat su documenti PDF, TXT e Markdown, con caricamento e selezione dall'interfaccia.
- Divisione in parti, embedding, indice FAISS e risposta generata da un modello eseguito con Ollama.
- Retrieval ibrido: similarità semantica e corrispondenza di parole chiave.
- Prompt zero-shot e few-shot, con il contesto recuperato visibile.

## Tecnologie

Python, Transformers, Ollama, FAISS, SentenceTransformers, PyMuPDF4LLM, Streamlit.

## Risultati

| Learning rate | Accuracy | F1 | Loss di valutazione |
|---|---|---|---|
| 2e-5 | 0,833 | 0,841 | 0,376 |
| 5e-5 | 0,837 | 0,846 | 0,486 |

Con 5e-5 accuracy e F1 sono leggermente più alte. Con 2e-5 la loss di valutazione è più bassa e l'addestramento è risultato più stabile.

## Limiti

- Dataset ridotto per i limiti dell'hardware: 1000 recensioni di addestramento e 300 di test.
- Divisione dei documenti semplice e nessun reranking avanzato.
- L'indice FAISS non viene salvato su disco.

---

Il codice è privato. Scheda del progetto: https://niccolorivera.github.io/progetti/smart-document-ai
