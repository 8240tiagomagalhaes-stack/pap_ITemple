# Base Flask

## Requisitos

- Python 3.10 ou superior

## Preparar e executar no Windows

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python run.py
```

Depois, abra `http://127.0.0.1:5000` no navegador. A base de dados SQLite
`app.db` é criada automaticamente na primeira execução. O modelo de exemplo
está em `app/models.py`.
