<div align="center">

# CellSelector Omics

**A multi-omics recommender that tells a scientist which cell lines to study a gene in. Type a gene and it ranks the candidate lines from a 2,076-line dataset by how well they suit it, with the evidence behind each score and an AI explanation that cites real data sources and PubMed papers.**

[![Live demo](https://img.shields.io/badge/Live_demo-cellselectoromics.com-0F766E?style=for-the-badge)](https://cellselectoromics.com)
![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-knowledge_graph-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![React](https://img.shields.io/badge/React_+_TypeScript-frontend-3178C6?style=for-the-badge&logo=react&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-deployment-2496ED?style=for-the-badge&logo=docker&logoColor=white)

<img src="docs/figures/top_picks.png" alt="Top three cell lines picked for EGFR, KRAS, BRCA1 and TP53" width="95%">

<sub>The live site's top three picks for four genes (not hand-picked). Each gene class is ranked on different evidence: expression for EGFR, damaging mutations for BRCA1, and wild-type controls for TP53.<br>MSc Data Science group project, University of Bristol, with AstraZeneca (June to September 2026).</sub>

</div>

## Key results

- **Ranking accuracy more than doubled:** leave-one-out MRR rose from **0.11** (one global weighting for every gene) to **0.24** in the final system, on a 44-gene validation set.
- **The knowledge graph gave the biggest single gain.** Adding a Random Walk with Restart score over the Neo4j graph lifted MRR from **0.155 to 0.231 (+50%, p = 0.0006, paired bootstrap)**.
- **A domain expert caught what the metric missed.** Tested against an AstraZeneca scientist's predictions, TP53-mutant lines were outranking the canonical wild-type control. A TP53-only correction moved the right control **from 10th to 3rd** (held-out reciprocal rank 0.100 to 0.333) and left every other gene unchanged.
- **Explanations cite their sources.** Each recommendation can be explained by an LLM, with data sources and PubMed papers retrieved from NCBI rather than written by the model.

## Contents

1. [What it does](#1-what-it-does)
2. [Example: EGFR](#2-example-egfr)
3. [Architecture](#3-architecture)
4. [How the ranking works](#4-how-the-ranking-works)
5. [Evaluation](#5-evaluation)
6. [Limitations](#6-limitations)
7. [Data](#7-data)
8. [Run it locally](#8-run-it-locally)
9. [API](#9-api)
10. [Team](#10-team)

## 1. What it does

Before a scientist can test a drug target, they need cell lines that suit the gene they are studying. Which lines suit it depends on the gene: for a receptor like EGFR you want lines that express it strongly, while for a tumour suppressor what matters is whether the gene is intact or mutated.

<a href="https://cellselectoromics.com"><img src="docs/figures/home.png" alt="CellSelector Omics landing page" width="90%"></a>

CellSelector Omics takes a gene (or several), optional disease and exclusion filters, and returns ranked cell lines with:

- a **fit score** and the evidence behind it: RNA, protein, data quality, disease context, pathway and graph (RWR) scores;
- the gene's **class and role**, so the user can see why it was scored the way it was;
- **similar alternatives** and a full **score breakdown**;
- an on-demand **AI justification**: recommendation, key reason, evidence summary, trade-offs, what the line is best for, and its data and literature citations.

## 2. Example: EGFR

The top result for EGFR is HCC827, a lung adenocarcinoma line, with near-maximal RNA, protein and graph evidence:

<img src="docs/figures/ranked_result.png" alt="Top-ranked cell line for EGFR with its evidence bars" width="90%">

Asking for the AI justification explains the pick, flags trade-offs (for example its low CRISPR dependency on EGFR) and lists its sources:

<img src="docs/figures/ai_justification.png" alt="AI justification for HCC827" width="90%">

## 3. Architecture

<div align="center">
<a href="https://gitdiagram.com/ishaan-bhalla/cellselector-omics"><img src="docs/figures/architecture_gitdiagram.png" alt="Architecture diagram of ishaan-bhalla/cellselector-omics" width="80%"></a>

<sub>Code map generated with <a href="https://gitdiagram.com/ishaan-bhalla/cellselector-omics">GitDiagram</a> (click for the interactive version).</sub>
</div>

How a request flows, and where each gene class is handled:

```mermaid
flowchart TD
    U([Scientist]) --> FE["React + TypeScript app<br/>search, filters, graph explorer"]
    FE -->|gene, filters| API["FastAPI<br/>api/main.py"]

    Data[("Public data<br/>HPA · DepMap / CCLE · CCLE proteomics<br/>NCBI GEO · Cellosaurus")]
    Data --> P["Integration pipeline<br/>pipeline/, merge/"]
    P --> T[(Integrated cell-line table<br/>2,076 lines)]
    P --> G[(Neo4j graph<br/>cell lines, genes, pathways)]

    API --> C["Classical ranker<br/>models/classical/"]
    C --> K{Gene class}
    K -->|tissue-specific| S1[expression-weighted]
    K -->|ubiquitous| S2[class weights + TP53 wild-type penalty]
    K -->|loss-of-function| S3[mutation-impact weighted]
    T --> C
    G -->|Random Walk with Restart| C
    C -->|ranked lines + evidence| API

    API --> A["LLM justification<br/>models/agentic/"]
    A --> L["Groq gpt-oss-20b"]
    A --> N["NCBI PubMed<br/>real citations"]
    A -->|explanation + sources| API
    API --> FE
```

| Layer | What it uses |
|---|---|
| Frontend | React + TypeScript (Vite), list, grid and compact views, graph explorer |
| API | FastAPI (`api/main.py`): classical and agentic recommendation, export, cell-line and graph endpoints |
| Ranking | `models/classical/`: gene-class-aware scorer, mutation, pathway, copy-number and RWR scorers |
| Graph | Neo4j 5: 1,392 cell lines, 366 genes, 36 pathways (1,794 nodes, 4,208 edges) |
| LLM layer | `models/agentic/`: Groq-hosted `gpt-oss-20b` (Llama 3 via Ollama locally), with NCBI PubMed retrieval for citations |
| Deployment | Docker Compose (API + self-hosted Neo4j), on Google Cloud |

## 4. How the ranking works

1. **Classify the gene.** Genes are tissue-specific (e.g. EGFR, ERBB2), ubiquitous (e.g. GAPDH, ACTB) or loss-of-function (e.g. BRCA1). One global weighting can't serve all three, so each class gets its own learned weights.
2. **Score each candidate line** on RNA expression (HPA, DepMap), protein abundance (CCLE proteomics), data quality and disease context, with mutation-impact scoring for loss-of-function genes and a GEO confirmation bonus.
3. **Add graph evidence.** A Random Walk with Restart over the Neo4j graph scores how closely each line connects to the gene through shared pathways and genes.
4. **Apply targeted corrections.** For TP53, damaging variants are penalised, because researchers usually want the wild-type line as a control. TP53 has 1,040 lines with a damaging variant against 6 to 40 for other ubiquitous genes, so the penalty is scoped to TP53 only.
5. **Explain on request.** The LLM layer receives the scores and retrieved citations and writes the justification; it does not invent sources.

## 5. Evaluation

Leave-one-out MRR on a 44-gene validation set (`scripts/evaluation/`):

| Stage | LOO MRR |
|---|---|
| One global weighting for all genes | 0.110 |
| Gene-class-aware weighting | 0.155 |
| + Random Walk with Restart | 0.231 (p = 0.0006, paired bootstrap) |
| + TP53 wild-type correction (production) | **0.237** |

RWR on its own scores 0.136; its value is in combination with the classical scores.

**TP53 correction (held-out cross-validation):** ubiquitous-class MRR 0.063 to 0.122; TP53's own reciprocal rank 0.100 to 0.333; PARP1, CDK4 and CCND1 unchanged.

Also in `scripts/evaluation/`: cross-validated evaluation, precision@k, a ranking-method comparison (reciprocal rank fusion vs LambdaMART) and pathway grid searches.

## 6. Limitations

- **Small validation set.** 44 genes is enough to compare methods with significance tests, but not to claim the scores generalise to every gene.
- **Graph coverage.** Only lines in the graph get an RWR score; others score zero on that term (for EGFR, 271 of 1,257 candidates).
- **Disease context** shows n/a unless a disease filter is set.
- **Speed.** A ranking takes around 30 seconds, and an AI justification can take longer.
- A metapath scorer showed a promising signal for tissue-specific genes (+0.035 MRR) but is deliberately not in production until it is fully cross-validated.

## 7. Data

Public sources: Human Protein Atlas, DepMap / CCLE (RNA, CRISPR dependency, mutations, copy number), CCLE mass-spec proteomics, NCBI GEO and Cellosaurus. The integrated dataset was prepared for the AstraZeneca project and is **not included in this repository**; `data/` holds placeholders only.

## 8. Run it locally

```bash
git clone https://github.com/ishaan-bhalla/cellselector-omics.git
cd cellselector-omics

python -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# Put the project data in data/ (not distributed), then check the setup
python config.py

# API + Neo4j
export NEO4J_PASSWORD=...   GROQ_API_KEY=...
docker compose up --build    # API on http://localhost:8001, Neo4j browser on :7474

# Frontend
cd app && npm install && npm run dev
```

## 9. API

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Health check |
| `/genes/search`, `/genes/all` | GET | Gene autocomplete and list |
| `/diseases/all` | GET | Disease filter values |
| `/recommend/classical` | POST | Ranked cell lines with evidence scores |
| `/recommend/agentic` | POST | AI justification with citations |
| `/recommend/export/{fmt}` | GET | Export results |
| `/cell-lines`, `/cell-lines/{cellosaurus_id}` | GET | Cell-line list and detail |
| `/stats` | GET | Dataset statistics |
| `/graph/explore/{gene}` and related | GET | Graph neighbourhoods and pathway links |

## 10. Team

MSc Data Science group project, University of Bristol, with AstraZeneca as the industry partner. Team: **Ishaan Bhalla**, **Aman Raj**, **Karen Coutinho** and **Dixit**. Supervisor: Dr Daniel D'Andrea. Mentor: Jens Friedel. The original team repository is [karencoutinhoxx/cellselector-omics](https://github.com/karencoutinhoxx/cellselector-omics).

- **Ishaan Bhalla:** the ranking models (gene-class-aware scoring, mutation, pathway and copy-number scoring), the evaluation framework, most of the Neo4j graph and the Random Walk with Restart scorer, the TP53 correction, the LLM justification layer with citations, the FastAPI backend, the Docker setup and the Google Cloud deployment, and a large share of the React frontend including the graph explorer.
- **Teammates:** data integration and confidence scoring, the non-gene-expression data, tests, the PubMed-similarity module, the Streamlit dashboard and other parts of the web interface.
