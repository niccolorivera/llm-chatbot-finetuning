# 📄 Smart Document AI

Autore: Niccolò Rivera

Smart Document AI è un progetto sviluppato per il corso di Large Language Models.

Il progetto è diviso in due parti:

- **Parte 1:** fine-tuning di DistilBERT per sentiment classification
- **Parte 2:** pipeline RAG con Ollama per interrogare documenti PDF tramite una chat interattiva

---

# 📚 Struttura del progetto

```text
smart-document-ai/
├── README.md
├── app.py
├── requirements.txt
├── fine_tuning/
└── ollama_pipeline/
```

---

# 🧠 Parte 1 — Fine-tuning

## Modello scelto

Per il fine-tuning è stato utilizzato:

- `distilbert-base-uncased`

DistilBERT è una versione più leggera di BERT, scelta perché:

- più veloce da addestrare
- meno pesante computazionalmente
- adatta all'esecuzione su laptop

---

## Dataset scelto

È stato utilizzato il dataset:

- IMDb sentiment classification

Il dataset contiene recensioni cinematografiche classificate come:

- positive
- negative

È stato scelto perché rappresenta un benchmark standard per i task di sentiment classification.

---

## Esperimenti effettuati

Sono stati confrontati due learning rate differenti:

| Esperimento | Learning Rate | Epochs |
|---|---|---|
| lr_2e-5 | 2e-5 | 2 |
| lr_5e-5 | 5e-5 | 2 |

---

## Risultati ottenuti

| Experiment | Accuracy | F1 Score | Eval Loss |
|---|---|---|---|
| lr_2e-5 | 0.833 | 0.841 | 0.376 |
| lr_5e-5 | 0.837 | 0.846 | 0.486 |

### Considerazioni

- Il learning rate più alto ha prodotto metriche leggermente migliori.
- Il learning rate più basso ha generato una loss inferiore e un training più stabile.

---

## Difficoltà incontrate

Durante il fine-tuning sono stati riscontrati:

- problemi di compatibilità tra versioni della libreria `transformers`
- gestione delle dipendenze nel virtual environment
- necessità di ridurre il dataset per limitazioni hardware

---

# 🤖 Parte 2 — Pipeline Ollama

## Task scelto

È stata sviluppata una pipeline RAG (Retrieval-Augmented Generation) per interrogare documenti locali tramite un'interfaccia conversazionale.

L'obiettivo era ridurre le hallucination degli LLM utilizzando informazioni recuperate direttamente dai documenti.

---

## Funzionamento della pipeline

La pipeline segue questi passaggi:

```text
Documenti → Chunking → Embedding → FAISS → Retrieval → LLM → Risposta
```

---

## Tecnologie utilizzate

- Ollama
- Streamlit
- FAISS
- SentenceTransformers
- PyMuPDF4LLM

---

## Funzionalità implementate

- supporto PDF, TXT e Markdown
- upload documenti dalla UI
- selezione dei documenti da interrogare
- retrieval semantico
- retrieval lessicale
- hybrid retrieval
- chat interattiva
- visualizzazione del contesto recuperato

---

## Strategie di prompting utilizzate

Sono state implementate:

- Zero-shot prompting
- Few-shot prompting

### Zero-shot

Il modello riceve solamente istruzioni.

### Few-shot

Il modello riceve esempi di input/output per guidare la generazione della risposta.

---

## Esempio di input/output

### Input

```text
Cos'è il diritto al ritiro dell'opera dal commercio?
```

### Output

```text
Il diritto al ritiro dell'opera dal commercio consente all'autore di ritirare l'opera qualora sussistano gravi ragioni morali.
```

---

## Confronto tra LLM normale e RAG

### Senza RAG

- risposte generiche
- possibile presenza di hallucination

### Con RAG

- risposte basate sui documenti
- maggiore accuratezza
- riduzione delle hallucination

---

## Miglioramento implementato

Per migliorare il retrieval è stato implementato un approccio ibrido che combina:

- similarità semantica tramite embedding
- matching lessicale tramite parole chiave

Questo approccio migliora il recupero di informazioni specifiche presenti nei documenti.

---

## Limiti del sistema

- chunking semplice
- assenza di reranking avanzato
- nessuna persistenza dell'indice FAISS

---

## Possibili miglioramenti futuri

- reranking avanzato
- fine-tuning di modelli specializzati
- miglioramento del chunking
- persistenza dell'indice FAISS
- supporto multi-turn avanzato

---

# ▶️ Avvio del progetto

## Installazione

```bash
pip install -r requirements.txt
```

## Avvio Ollama

```bash
ollama run llama3.2
```

## Avvio applicazione

```bash
streamlit run app.py
```

---

# 🎯 Obiettivo del progetto

Dimostrare come una pipeline RAG possa migliorare l'affidabilità degli LLM nell'interrogazione di documenti reali.
