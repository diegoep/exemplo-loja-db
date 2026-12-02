# exemplo-loja-db

Loja virtual em Flask com Flask-Login e Flask-SQLAlchemy (SQLite), exemplo da disciplina Programação Web I (IFPB, 2026.2).

## Rodar localmente

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python run.py
```

Acesse http://127.0.0.1:5000. Admin padrão: `admin@loja.com` / `admin` (em produção, defina `ADMIN_SENHA`).

## Variáveis de ambiente

| Variável | Uso |
|---|---|
| `SECRET_KEY` | chave da sessão (obrigatória em produção) |
| `ADMIN_SENHA` | senha do administrador criado na primeira execução |
| `DATABASE_URL` | opcional; padrão `sqlite:///loja.db` (SQLite) |

## Deploy

- Start: `gunicorn run:app`
- PythonAnywhere e Render: ver o passo a passo da disciplina.
