# MLOps TD-TP — Pipeline de ventes

Pipeline MLOps structuré pour l'ingestion, la validation et la transformation de données de ventes.

## Stack technique

- **Orchestration** : Dagster
- **Transformation** : dbt + DuckDB
- **CI** : GitHub Actions
- **Versionnement** : Git

## Structure du projet

```
├── data/
│   └── ventes.csv          # Données sources
├── pipeline/
│   ├── ingest.py           # Chargement CSV → DuckDB
│   ├── validate.py         # Contrôle qualité des données
│   └── orchestrate.py      # Définition du job Dagster
├── dbt_pipeline/
│   ├── models/
│   │   ├── ventes_clean.sql
│   │   └── ventes_resume.sql
│   └── schema.yml          # Tests dbt
├── .github/workflows/
│   └── ci.yml              # Pipeline CI
└── requirements.txt
```

## Lancer le pipeline

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
dagster dev -f pipeline/orchestrate.py
```

## Auteur

AFYF Badreddine
