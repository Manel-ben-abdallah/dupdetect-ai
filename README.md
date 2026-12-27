# DupDetect AI — duplicate Jira bug detection

![Python](https://img.shields.io/badge/-Python-3b5bdb?style=flat) ![NLP](https://img.shields.io/badge/-NLP-3b5bdb?style=flat) ![Sentence-Transformers](https://img.shields.io/badge/-Sentence_Transformers-3b5bdb?style=flat) ![FAISS](https://img.shields.io/badge/-FAISS-3b5bdb?style=flat) ![TF-IDF](https://img.shields.io/badge/-TF_IDF-3b5bdb?style=flat) ![EasyOCR](https://img.shields.io/badge/-EasyOCR-3b5bdb?style=flat)

🇬🇧 English · [🇫🇷 Version française](#-version-française)

**Context** — Final-year project at Ampere Software Technology (Renault Group), Android Automotive OS

An NLP engine that flags duplicate bug reports from their text, logs and screenshots, running fully locally.

> **Confidentiality note** — this project was carried out for a company. The source code, data and internal screenshots belong to the company and are not published. This repository documents the problem, the architecture, my contribution and the results.

### Problem
How can duplicate bugs be identified in an embedded Android environment, when the same bug is described in different words, when logs change from one occurrence to the next (timestamps, memory addresses, process IDs), and when the useful information is spread across the ticket text, log files and screenshots? Native Jira search only matches keywords, attachments are never analysed, and a base of several thousand tickets cannot be checked by hand before each new report.

### Architecture
![architecture](docs/architecture.svg?v=1492fdc5)

`Jira REST API` → `SQLite` → `Parsing: text, logs, OCR` → `TF-IDF + fuzzy pre-selection` → `Fine-tuned MiniLM + FAISS` → `Hybrid score` → `Flask API + web UI`

### My contribution
- Sole developer of the engine: design, data pipeline, fine-tuning, API and UI
- Fine-tuned a Sentence-Transformer (MiniLM) for semantic similarity — no manual labelling
- Hybrid search: TF-IDF and fuzzy pre-selection, then FAISS scoring
- Screenshot understanding with OCR (EasyOCR, OpenCV)
- Jira REST API, SQLite, Flask API and web UI; runs 100 % locally on CPU (data confidentiality)
- Defect and traceability analysis in an Agile/Scrum team with development and validation

### Results
- **0.9986 similarity on a real log duplicate**
- **0.92 on a screenshot duplicate**
- **Fully local and confidential**

### Tech stack
`Python` · `NLP` · `Sentence-Transformers` · `FAISS` · `TF-IDF` · `EasyOCR` · `OpenCV` · `Flask` · `SQLite` · `Jira REST API`

---

## 🇫🇷 Version française

### DupDetect AI — détection des bugs Jira en double

**Contexte** — Projet de fin d'études chez Ampere Software Technology (Renault Group), Android Automotive OS

Un moteur NLP qui repère les rapports de bugs en double à partir du texte, des logs et des captures d'écran, en local.

> **Confidentialité** — projet réalisé en entreprise. Le code source, les données et les captures internes appartiennent à l'entreprise et ne sont pas publiés. Ce dépôt présente le problème, l'architecture, ma contribution et les résultats.

### Problème
Comment identifier les bugs en double dans un environnement Android embarqué, quand un même bug est décrit avec des mots différents, que les logs changent d'une occurrence à l'autre (timestamps, adresses mémoire, identifiants de processus) et que l'information utile est répartie entre le texte du ticket, les fichiers de logs et les captures d'écran ? La recherche native de Jira ne compare que des mots-clés, les pièces jointes ne sont jamais analysées, et une base de plusieurs milliers de tickets ne peut pas être vérifiée à la main avant chaque nouvelle déclaration.

### Architecture
![architecture](docs/architecture.svg?v=1492fdc5)

`Jira REST API` → `SQLite` → `Parsing: text, logs, OCR` → `TF-IDF + fuzzy pre-selection` → `Fine-tuned MiniLM + FAISS` → `Hybrid score` → `Flask API + web UI`

### Ma contribution
- Seule développeuse du moteur : conception, pipeline de données, fine-tuning, API et interface
- Fine-tuning d'un Sentence-Transformer (MiniLM) pour la similarité sémantique, sans annotation manuelle
- Recherche hybride : présélection TF-IDF et correspondance approximative, puis scoring FAISS
- Compréhension des captures d'écran par OCR (EasyOCR, OpenCV)
- API REST Jira, SQLite, API Flask et interface web ; exécution 100 % locale sur CPU (confidentialité des données)
- Analyse des anomalies et de la traçabilité en équipe Agile/Scrum avec le développement et la validation

### Résultats
- **Similarité de 0,9986 sur un vrai doublon de logs**
- **0,92 sur un doublon de capture d'écran**
- **Entièrement local et confidentiel**

### Technologies
`Python` · `NLP` · `Sentence-Transformers` · `FAISS` · `TF-IDF` · `EasyOCR` · `OpenCV` · `Flask` · `SQLite` · `Jira REST API`

---

**Manel BEN ABDALLAH** · [LinkedIn](https://www.linkedin.com/in/manel-ben-abdallah) · manelbenabdallah.pro@gmail.com
