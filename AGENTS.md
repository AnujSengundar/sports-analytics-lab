# AGENTS.md

## Project Mission

This repository is my Sports Analytics Lab.

I am building a portfolio to transition from Software Development / Data Engineering / AI-ML into Sports Analytics, starting with both Football and Cricket.

The first goal is not to build a huge product. The first goal is to build small, clean, public portfolio projects.

Primary sports:

- Football analytics, inspired by Liverpool-style recruitment and performance analysis.
- Cricket analytics, inspired by CSK/IPL-style T20 analysis and auction strategy.

## My Background

I am Anuj Sengundar, currently working as an SDE with experience in:

- Python
- SQL
- FastAPI / Django
- Pandas / NumPy / Scikit-learn
- Power BI / Tableau
- LangChain / LangGraph / RAG
- Chroma DB / FAISS
- OpenCV
- Kafka / PySpark / Airflow
- AWS / Azure
- Docker / Kubernetes

Do not teach me basic Python unless needed. Help me build sports analytics projects step by step.

## Current Phase

I am in the beginner phase of sports analytics.

For now, do NOT build:

- Full web apps
- Complex ML systems
- RAG systems
- Large dashboards
- Over-engineered architecture

For the first 14 days, focus only on:

1. Football shot map using StatsBomb Open Data
2. Cricket phase analysis using Cricsheet data

## Coding Rules

Use:

- Python
- Pandas
- NumPy
- Matplotlib
- mplsoccer for football visuals
- Jupyter notebooks for exploration

Keep code simple and readable.

Every notebook should have:

1. Problem statement
2. Data source
3. Data loading
4. Cleaning/transformation
5. Visual/table output
6. Short sports insight
7. Next improvement

## Folder Rules

Football work goes here:

- football/notebooks/
- football/src/
- football/outputs/

Cricket work goes here:

- cricket/notebooks/
- cricket/src/
- cricket/outputs/

Raw data should go here:

- data/raw/

Processed data should go here:

- data/processed/

Do not commit large raw datasets unless they are tiny sample files.

## Output Rules

Every task should produce one small useful output:

- A notebook
- A chart
- A table
- A README update
- A reusable Python function

Do not make unnecessary files.

## Git Rules

Before finishing:

- Summarize changed files.
- Mention how to run the notebook or script.
- Mention what still needs manual review.
- Keep commits small and task-specific.

## Style

Explain sports analytics clearly.
Write insights like an analyst, not only like a programmer.

Good insight:
"Player X looked dangerous because most shots came from central areas inside the box."

Bad insight:
"The dataframe was grouped by player and sorted descending."
