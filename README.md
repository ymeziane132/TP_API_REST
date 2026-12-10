# TP API REST – EFREI

**Meziane Yacine – Mastère Data Engineering & IA**

## Présentation

Création et consommation d'une API REST de gestion des étudiants
avec FastAPI, Django ORM, SQLite, Postman et pandas.

## Installation

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
```

## Lancement de l'API

```powershell
python -m uvicorn backend.main:app --reload
```

Swagger UI : http://127.0.0.1:8000/docs

## Livrables

- TP2 : compte rendu et tests Postman.
- TP3 : notebook Python, fichiers CSV, Excel et captures.
